---
title: "Cyber Threat Intelligence Platform on the Elastic Stack"
date: 2026-12-05 05:00:00 +0100
categories: [Projects, Threat Intelligence]
tags: [threat-intelligence, elastic-stack, elasticsearch, logstash, kibana, cve, epss, cisa-kev, mitre-attack, docker]
image:
   path: https://github.com/user-attachments/assets/ea8bc7ae-4713-46fc-8e4f-2e41ea22adbe
 
---
 
> **Academic note.** This was the mini-project for my Big Data Frameworks course, built as a prototype of the *Cyber Threat Intelligence Platform* subject proposed in EY's end-of-studies book. It runs on free public sources on a single machine, and the clients in the watchlist are fictional.
 
# Summary
 
I built a threat intelligence platform on the Elastic Stack (Elasticsearch, Logstash, Kibana). It collects public data about vulnerabilities, exploits and malicious infrastructure, links all of it around CVE identifiers, ranks every CVE by risk, and raises alerts for a watchlist of clients. The results end up in two Kibana dashboards: one for a Blue Team defending those clients, one for a Red Team looking at what attackers currently have in hand.
 
In numbers: about 500,000 records from 9 sources, 33,962 CVEs scored, of which 19 came out critical and 92 high, and 111 alerts on the first run. The part I find most interesting is not the volume but what happens when you put the sources side by side, which I get to in the correlation section.



# The sources
 
Each source answers a different question about a vulnerability:
 
| Source | Question it answers | Collection |
|---|---|---|
| [NVD](https://nvd.nist.gov) | What is it, how severe (CVSS), which products? | API, every 2 h |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Is it exploited in the wild? | Every 6 h |
| [FIRST EPSS](https://www.first.org/epss/) | How likely is exploitation in the next 30 days? | Daily |
| GitHub | Is there public exploit code? | API, hourly |
| [abuse.ch](https://abuse.ch) | Which IPs, domains and URLs are malicious right now? | Hourly |
| [MITRE ATT&CK](https://attack.mitre.org) | Which groups and malware use it? | Daily |
| Security news | Is anyone talking about it? | Every 15 min |
| Telegram | Is a client's data being sold? | Public channels, text only |
 
None of them is enough alone. NVD knows everything about a CVE except whether anyone is using it. KEV knows it is exploited but not how bad it is. EPSS is a prediction, not a fact. The value is in the combination.
 
# Architecture
 
Everything runs in Docker Compose on one machine. Logstash has one pipeline per source family. Sources that are a single file (KEV, abuse.ch, news feeds) are polled by Logstash directly; sources that need paging and rate-limit handling (NVD, GitHub, EPSS, ATT&CK) go through small Python collectors that push into Logstash. Two one-shot containers install the Elasticsearch index templates and the Kibana dashboards at startup, so a fresh install gets the same platform with no manual setup.
 
 ![Starting the platform and running the analyzer](https://github.com/user-attachments/assets/c092fc2f-5028-4abb-b41e-c386ec7fb61d)
_The whole platform starts with one command, then the hourly analyzer scores every CVE and raises alerts._
 
An hourly analyzer job reads everything that was collected and writes three derived indices: one risk document per CVE, the alerts, and a health status for every source.
 
# One schema for every source
 
The first version stored each source in its own format, and that is when the real problem showed up: the same CVE identifier was called `cveID` in KEV, `id` in NVD, `cve` in EPSS, and only existed inside free text on GitHub and in news articles.
 
So every pipeline maps its source to the [Elastic Common Schema](https://www.elastic.co/guide/en/ecs/current/index.html): the identifier always goes in `vulnerability.id`, indicators in `threat.indicator.*`, the source's own time in `@timestamp` and our collection time in `event.created`. The original record is kept next to it, so a normalization bug can always be checked against the source. For GitHub, news and ATT&CK, CVE identifiers are extracted from the text with a regular expression.
 
Once that was done, one query on `vulnerability.id` followed a single Drupal vulnerability (CVE-2026-132165) through five sources:
 
| Date | Source | What it said |
|---|---|---|
| 20 Nov | GitHub | First repository mentioning it |
| 24 Nov | CISA KEV | Exploitation confirmed |
| 25 Nov | GitHub | Four more repositories in one day |
| 25-26 Nov | News | Two articles on active exploitation |
| 26 Nov | NVD | Published, not analysed yet, no CVSS score |
| 26 Nov | EPSS | 0.11, 96.6th percentile |
 
<!-- ![Following one CVE across every index](GIF_2_URL)
_One search on `vulnerability.id` returns the CVE from every source that mentions it._ -->
 
Two things stand out. NVD, the "official" database, came last: CISA confirmed exploitation two days before NVD even published the record, and NVD still had no severity score. A platform built on NVD alone would have been two days late and unable to rank it. And EPSS gave 0.11, an 11% chance of exploitation, for a bug that was already being exploited. EPSS is a statistical model and reacts slowly to brand-new CVEs. A confirmed fact (KEV) has to override a prediction.
 
# Ranking: the risk score
 
Every CVE gets a score from 0 to 100:
 
```
35 x CVSS/10  +  25 x EPSS  +  20 x KEV  +  10 x public exploit  +  10 x client match
```
 
Each component is stored next to the total, so a high score can always be explained. Two design choices came from looking at the data:
 
- **Public exploits count owners, not repositories.** One GitHub account published repositories for many different CVEs with the same description pattern. Nine repositories can mean one author.
- **It is a ranking aid, not a probability.** The EPSS authors themselves warn that severity and likelihood measure different things and should not be merged into one "true" risk number. The weights only order CVEs for an analyst.
 
At the top of the list for the e-commerce client: CVE-2018-7600, "Drupalgeddon 2", at 99.3. It is in KEV, its EPSS is 1.0, there is public code, and the client runs Drupal. That is exactly the kind of CVE that should be first in the queue, eight years after it was published.
 
<!-- ![Opening a CVE to see why it scored high](GIF_4_URL)
_Each risk document keeps the share of every signal in the score._ -->
 
# Alerts
 
Six rules run on top of the score, plus a health check:
 
| Rule | Trigger | For |
|---|---|---|
| AL-1 | New CVE on a client product with a score of 70 or more | Blue |
| AL-2 | Client CVE added to KEV, or EPSS above 0.5 | Blue |
| AL-3 | New repository with exploit code for a CVE scoring 50 or more | Both |
| AL-4 | New offensive tool gaining 50 stars in a week | Red |
| AL-5 | Leak message mentioning a client domain | Blue |
| AL-6 | New indicator from a malware family ATT&CK links to a client CVE | Blue |
| Health | A source stopped updating | Platform |
 
Each alert gets an identifier built from its rule and its subject, and is written with Elasticsearch's `create` operation, which refuses an identifier that already exists. So an alert is raised exactly once, however many times the analyzer runs.
 
<!-- ![Adding a product to the watchlist and watching the alerts appear](GIF_5_URL)
_Adding a product to a client's watchlist: the next analyzer run raises the matching alerts._ -->
 
# Leak monitoring
 
The leak pipeline reads public Telegram channels, and for the demo a generator produces messages in the style of leak channels, on reserved `.example` domains.
 
Each message goes through the same steps: extract the domains, count the credential lines, detect leak keywords, then redact logins, passwords and e-mail user names before storage. `user@client-a.example:password` is stored as `<user>@client-a.example:<password>`. The domains are what alert AL-5 matches against the client watchlist.
 
# The dashboards
 
![Blue Team dashboard, filtered to one client](https://github.com/user-attachments/assets/178993d8-994d-4c94-8aa6-a1f466893fd0)
_Clicking a client filters the whole dashboard to that client; opening a CVE shows how its risk score is built._
 
**Blue Team:** alert counts by rule and by client, the latest alerts, every client CVE ranked by risk, leak mentions, and the health of each source. 

![Red Team dashboard](https://github.com/user-attachments/assets/b206215f-f40a-40e0-aa0e-a81daf43632f)
_The CVE with the most public code (13 different authors) raises no alert, because nothing shows it is exploited and no client runs it. Popular on GitHub is not the same as urgent._

**Red Team:** the highest-risk CVEs, the CVEs with the most public exploit code, new exploit repositories, new offensive tools.
 
# What broke, and what it taught me
 
The bugs taught me more about big data than the parts that worked.
 
- **A silent half-outage.** Logstash was set to reload pipelines automatically when their files changed. After an update, five of the seven pipelines failed to rebuild, while the two unchanged ones kept running. Nothing raised an alarm: half the platform was dead and the other half looked fine. That is why the health check exists now.
- **A secret in the error log.** When a request fails, Logstash stores the request for debugging, headers included. That put my abuse.ch API key in plain text in an index. The pipeline now strips headers from failure records, and the key was rotated. Error logs are a classic place for secrets to leak.
- **A query too big for memory.** Asking "which CVEs appear in the most sources" over all 413,000 EPSS records needed 6.3 GB of memory on a 1 GB heap. Elasticsearch's circuit breaker refused it instead of crashing. Leaving EPSS out made it run, but the answer was wrong: CVEs from the year 2000 in alphabetical order. Each shard computes its own top ten before the results are merged, and since every index holds one source, every CVE tied at one source on every shard. A distributed "top N" is only right when local rankings reflect the global one.
- **A false correlation.** CVE-2026-2026 showed up in nine repositories. None were about it: one author had tagged repositories with the year written twice (`cve-2026-2026-119977`), and my regex read the first valid-looking piece. The fixed regex rejects an identifier followed by more digits. A missed link can be found again; a wrong one gets trusted.
 
# Limitations
 
- **Telegram is not active.** The collector is built, but the dedicated account could not be verified, so leak monitoring runs on synthetic data.
- **The score weights are untuned.** They are initial values. A CVE that NVD has not scored yet can reach at most 65, so it can never be critical even when exploited. The alert rules compensate (KEV triggers AL-2 regardless of score), but the score itself under-ranks it.
- **It is a prototype.** A single Elasticsearch node, security disabled, reachable only from the local machine.
 
# What I'd do next
 
- Tune the weights on history: check which past CVEs were later added to KEV, and see which signals predicted it.
- Use the vendor's CVSS score when NVD has none.
- Group AL-3 alerts by repository owner, so one mass-publisher does not flood the queue.
- Deploy on a secured multi-node cluster.
- Integrate AI where rules fall short: a language model to extract CVEs, malware names and ATT&CK techniques from news and Telegram text, flag fake proof-of-concept repositories, and write a short summary for each alert.
- Build better dashboards: a one-page view per client, a timeline that follows a CVE from disclosure to exploitation, a map of malicious infrastructure, and drill-downs from any alert to its evidence.
 
# References
 
- EY Tunisia, *Stages & PFE Book 2026-2027*, subject #Cyber 01: Cyber Threat Intelligence Platform
- [Elastic Common Schema](https://www.elastic.co/guide/en/ecs/current/index.html)
- [NVD API](https://nvd.nist.gov/developers/start-here)
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [EPSS](https://www.first.org/epss/) and ["Enhancing Vulnerability Prioritization"](https://arxiv.org/abs/2302.14172), Jacobs et al., 2023
- [MITRE ATT&CK](https://attack.mitre.org)
- [abuse.ch](https://abuse.ch)
- ["Beyond the Surface: Investigating Malicious CVE Proof of Concept Exploits on GitHub"](https://arxiv.org/abs/2210.08374), El Yadmani et al., 2022
 
*Big Data Frameworks course project, IT Business School Nabeul, supervised by Dr. Dalel Ayed Lakhal, academic year 2026–2027.*
 

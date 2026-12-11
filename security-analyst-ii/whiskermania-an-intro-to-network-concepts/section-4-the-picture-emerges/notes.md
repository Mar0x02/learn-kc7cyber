# Notes - Section 4: The Picture Emerges

## Fakta penting dari narasi
- IP eksternal mencurigakan: `185.174.137.42`
- Domain yang resolve ke IP tersebut: `update-cdn-service.xyz` (+ subdomain `www.update-cdn-service.xyz`)

## Semua query yang dipakai (urut Q1-Q32)
Detail tiap query + penjelasan ada di file `q<n>.md` masing-masing; ini cuma ringkasan daftarnya buat review cepat.

```kql
-- Q1: domain yang resolve ke IP C2
DnsEvents
| where resolved_ips has "185.174.137.42"
| distinct query_name

-- Q2: distinct client_ip yang query domain C2
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct client_ip

-- Q3: jumlah query per client_ip
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| summarize count() by client_ip
| order by count_ desc

-- Q4: network connection ke IP C2
NetworkFlow
| where dest_ip == "185.174.137.42"
| project timestamp, src_ip, dest_ip, dest_port, protocol, bytes
| take 10

-- Q6: proxy log ke domain C2
ProxyEvents
| where domain == "update-cdn-service.xyz"
| project timestamp, src_ip, url, method, status_code
| order by timestamp asc

-- Q10: email dengan sender nyamar nama sanctuary
Email
| where sender !endswith "whiskersandwonders.org"
| where sender contains "whiskersandwonders"

-- Q12: distinct recipient email phishing
Email
| where sender contains "whiskersandwonders-hr.com"
| distinct recipient

-- Q13: cek semua record email phishing (cross-check compromised)
DnsEvents
| where query_name contains "update-cdn-service.xyz"

-- Q15/Q16 (versi dasar): first query per client_ip
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| summarize first_query=min(timestamp) by client_ip
| order by first_query asc

-- Q16 (versi fix, hitung TimeDifference per recipient-email)
Email
| where sender !endswith "whiskersandwonders.org"
| where sender contains "whiskersandwonders"
| join kind=inner Employees
      on $left.recipient == $right.email_addr
| join kind=inner (
      DnsEvents
      | where query_name contains "update-cdn-service.xyz"
      | project client_ip, DnsTimestamp = timestamp
      | summarize
              timestamp1=min(DnsTimestamp)
              by client_ip
      | order by timestamp1 asc
      ) on $left.ip_addr == $right.client_ip
| extend TimeDifference = timestamp1 - timestamp
| project timestamp, timestamp1, TimeDifference, client_ip, sender, recipient
| order by recipient asc

-- Q17: total request ke domain C2
ProxyEvents
| where domain == "update-cdn-service.xyz"
| project timestamp, src_ip
| order by timestamp asc

-- Q22: nama + role compromised user
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct client_ip
| join kind=inner (Employees | project ip_addr, name, username, role) on $left.client_ip == $right.ip_addr
| project name, username, role

-- Q23: role yang sama antar compromised user
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct client_ip
| join kind=inner (Employees | project ip_addr, name, role) on $left.client_ip == $right.ip_addr
| project name, role

-- Q29 (detection rule): traffic ke IP C2
NetworkFlow
| where dest_ip == "185.174.137.42"

-- Q32: summary timeline beacon per client_ip
DnsEvents
| where query_name has "update-cdn-service.xyz"
| summarize
    first_beacon = min(timestamp),
    last_beacon = max(timestamp),
    total_queries = count()
  by client_ip
```

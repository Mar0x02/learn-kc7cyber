# KQL 101: An Introduction to Kusto Query Language

## Tentang Game Ini
Setiap log nyimpen cerita — failed login, aktivitas jaringan yang aneh, sampai ancaman yang tersembunyi, semuanya terkubur di dataset yang masif. Kusto Query Language (KQL) adalah tool yang bantu search, filter, dan analisa log itu secara efisien buat nemuin security incident sebelum makin parah.

Module ini ngajarin cara pakai KQL buat query log, identifikasi pola, dan mikir kayak investigator buat selangkah lebih maju dari cyber threat — cocok buat security analyst, threat hunter, atau yang baru mulai sekalipun.

## Topik
`kql` `kusto-query-language` `log-analysis` `threat-hunting`

## Daftar Section
- [x] [Section 1: Tables, Ladders, and Data!](./section-1-tables-ladders-and-data/README.md) — 9 question, done
- [x] [Section 2: Rows & Columns: Tag Team Champs of Data!](./section-2-rows-and-columns/README.md) — 4 question, done
- [x] [Section 3: Commands & Operators: The Finishing Moves](./section-3-commands-and-operators/README.md) — 17 question, done

## Ringkasan: Apa yang Dikerjain
Module ini murni tutorial hands-on KQL di atas database **JoJo's Hospital** (`kc7001.eastus/JoJosHospital`), gak ada narasi investigasi penuh kayak game KC7 lain — tiap soal ngajarin 1 command/operator baru:

1. **Section 1 (Tables, Ladders, and Data!)** — kenalan sama 10 table yang ada (`AuthenticationEvents`, `Email`, `Employees`, `FileCreationEvents`, `InboundNetworkEvents`, `NetworkFlow`, `OutboundNetworkEvents`, `PassiveDns`, `ProcessEvents`, `SecurityAlerts`) dan tau table mana yang relevan buat tiap jenis event (email mencurigakan, akses website, file malicious, eksekusi file, deteksi alert).
2. **Section 2 (Rows & Columns)** — struktur table (column = jenis info, row = 1 record), command `take N` (preview data) dan `where` + `count` (filter & hitung, contoh: 19 Pharmacist).
3. **Section 3 (Commands & Operators)** — command/operator inti KQL: `take`, `count`, `distinct`, `where` (`==` exact+case-sensitive, `contains` substring, `has` standalone word, `!contains` exclude), `and`/`or`/`in`, `order by`, comment `//`, multi-query dalam 1 pane, dan `let` buat nyimpen variable (dipakai buat **pivoting** antar table, misal `Employees` → IP/username → `OutboundNetworkEvents`/`AuthenticationEvents`).

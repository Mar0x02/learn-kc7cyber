# Notes - Section 1: Tables, Ladders, and Data!

## Schema tables
- `AuthenticationEvents` — timestamp, hostname, src_ip, user_agent, username, result, password_hash, description
- `Email` — timestamp, sender, reply_to, recipient, subject, verdict, link
- `Employees` — hire_date, name, user_agent, ip_addr, email_addr, company_domain, username, role, hostname
- `FileCreationEvents` — timestamp, hostname, username, sha256, path, filename, process_name
- `InboundNetworkEvents` — timestamp, method, src_ip, user_agent, url, status_code
- `NetworkFlow` — timestamp, src_ip, src_port, dest_ip, dest_port, protocol, bytes
- `OutboundNetworkEvents` — timestamp, method, src_ip, user_agent, url
- `PassiveDns` — timestamp, ip, domain
- `ProcessEvents` — timestamp, parent_process_name, parent_process_hash, process_commandline, process_name, process_hash, hostname, username
- `SecurityAlerts` — timestamp, alert_type, severity, description, indicators (dynamic)

## Fakta penting dari narasi
- KQL = Kusto Query Language, jalan di atas Azure Data Explorer (ADX).
- Dipake buat: search log cepat, filter/analisa event (cut the noise), identifikasi anomali/pola.
- Skenario latihan: security data dari **Jojo's Hospital**.
- Data disimpen dalam table (kayak spreadsheet) — row = record, column = jenis info/value (username, timestamp, IP, dll).
- Tombol **View Tables** buat liat daftar table & expand field di tiap table.

# Whiskermania: An Intro to Network Concepts

## Tentang Game Ini
Baru di-hire jadi IT Administrator di sebuah Cat Sanctuary, padahal belum ngerti apa-apa soal networking. Dengan ngikutin jejak Jamie dan nanya hal yang tepat, kita belajar gimana network sebenernya jalan: IP address, VLAN, firewall, port, protocol, dan DNS.

Ini versi fun & data-driven dari kelas networking klasik.

## Topik
`networking` `ip-addressing` `vlan` `firewall` `ports-protocols` `dns`

## Tables yang dipakai
Berlaku buat seluruh section di game ini (16 table):

- `ALittleHelp` (5 kolom) — meta table, isinya panduan: `table_name`, `description`, `use_cases`, `key_columns`, `example_query`
- `AuthenticationEvents` (8) — `timestamp`, `hostname`, `src_ip`, `user_agent`, `username`, `result`, `password_hash`, `description`
- `DeviceInfo` (7) — `name`, `ip_address`, `host_type`, `rdp_enabled` (bool), `vlan`, `domain`, `open_ports`
- `DnsEvents` (12) — `timestamp`, `client_ip`, `query_name`, `query_type`, `dns_server`, `response_code` (int), `resolved_ips` (dynamic), `answer_count` (int), `ttl` (int), `is_cached` (bool), `response_time_ms` (int), `passive_dns_record_id` (int)
- `DomainRegistrations` (25) — `registration_date`, `domain_name`, `actor_id` (int), `expiration_date`, `last_updated`, `registrar`, `registrar_iana_id`, `registrar_abuse_email`, `registrar_abuse_phone`, `registrant_name`, `registrant_organization`, `registrant_email`, `registrant_phone`, `registrant_country`, `registrant_state`, `registrant_city`, `admin_email`, `admin_phone`, `tech_email`, `tech_phone`, `name_servers` (dynamic), `domain_status` (dynamic), `dnssec` (bool), `privacy_protection` (bool), `registrant_email_type`
- `Email` (8) — `timestamp`, `sender`, `reply_to`, `recipient`, `subject`, `verdict`, `links` (dynamic), `attachments` (dynamic)
- `Employees` (10) — `hire_date`, `name`, `user_agent`, `ip_addr`, `email_addr`, `username`, `role`, `hostname`, `mfa_enabled`, `company_domain`
- `FileCreationEvents` (7) — `timestamp`, `hostname`, `username`, `sha256`, `path`, `filename`, `process_name`
- `FirewallEvents` (20) — `timestamp`, `src_ip`, `src_port` (int), `dest_ip`, `dest_port` (int), `protocol`, `firewall_name`, `action`, `rule_name`, `bytes_sent` (int), `bytes_received` (int), `packets_sent` (int), `packets_received` (int), `zone_src`, `zone_dest`, `application`, `threat_detected` (bool), `threat_name`, `threat_severity`, `session_duration` (real)
- `NetworkFlow` (7) — `timestamp`, `src_ip`, `src_port` (int), `dest_ip`, `dest_port` (int), `protocol`, `bytes` (int)
- `PassiveDns` (6) — `timestamp`, `domain`, `qtype`, `rdata`, `registrar`, `name_servers` (dynamic)
- `ProcessEvents` (8) — `timestamp`, `parent_process_name`, `parent_process_hash`, `process_commandline`, `process_name`, `process_hash`, `hostname`, `username`
- `ProxyEvents` (14) — `timestamp`, `src_ip`, `src_port` (int), `method`, `url`, `domain`, `status_code` (int), `bytes_sent` (int), `bytes_received` (int), `content_type`, `user_agent`, `action`, `block_reason`, `response_time_ms` (int)
- `SecurityAlerts` (5) — `timestamp`, `alert_type`, `severity`, `description`, `indicators` (dynamic)
- `VPNAuthEvents` (21) — `timestamp`, `username`, `src_ip`, `src_country`, `src_city`, `src_isp`, `vpn_ip`, `auth_result`, `failure_reason`, `mfa_method`, `mfa_result`, `session_start`, `session_end`, `session_duration` (int), `bytes_sent` (int), `bytes_received` (int), `disconnect_reason`, `client_version`, `client_os`, `assigned_group`, `split_tunnel` (bool)
- `WebAppFirewall` (7) — `timestamp`, `method`, `src_ip`, `user_agent`, `url`, `referrer`, `status_code`

## Daftar Section
- [ ] [Section 1: Welcome to the Chaos](./section-1-welcome-to-the-chaos/README.md) — 3 question, in-progress
- [ ] [Section 2: The Network Map](./section-2-the-network-map/README.md) — 19 question, belum mulai
- [ ] [Section 3: Following the Trail](./section-3-following-the-trail/README.md) — 26 question, belum mulai
- [ ] [Section 4: The Picture Emerges](./section-4-the-picture-emerges/README.md) — 33 question, belum mulai

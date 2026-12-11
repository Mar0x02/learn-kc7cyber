# Notes - Section 3: Following the Trail

## Fakta penting dari narasi
- Konsep koneksi network: source IP + port → destination IP + port.
- Port number: range 0–65535 (16-bit), tiap service di satu server listen di port beda (contoh: :22 SSH, :80 HTTP, :443 HTTPS).
- Well-known port yang wajib hafal: 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 3389 RDP.
- TCP (Transmission Control Protocol): reliable, ordered, ada handshake + resend kalau ada yang hilang — dipake web, email, file transfer.
- UDP (User Datagram Protocol): cepat tapi gak reliable, gak ada konfirmasi delivery — dipake DNS lookup, video streaming.
- DNS (Domain Name System): nerjemahin domain name (google.com) ke IP address lewat query-response ke DNS server — kejadian sebelum koneksi aktual, jadi langkah pertama tiap akses website.
- Table `DnsEvents` kolom: `timestamp`, `client_ip`, `query_name` (domain yang di-lookup), `resolved_ips`, `dns_server`.
- Tipe DNS record: A (domain→IPv4), AAAA (domain→IPv6), MX (mail server domain), CNAME (alias ke domain lain).
- TTL (Time To Live) di DNS: durasi (detik) client boleh cache hasil query sebelum nanya ulang ke DNS server.
- Kunci investigasi dari Jamie: DNS = "record of intent" — malware yang mau kontak server attacker harus lookup domain-nya dulu, dan itu kecatet di `DnsEvents`, meskipun koneksi aktualnya terenkripsi. "Check DNS again. The answer is in the lookups."
- Alur satu web request = 3 log terpisah berurutan: DNS lookup (`DnsEvents`) → network connection (`NetworkFlow`) → proxy process (`ProxyEvents`).
- Contoh lookup normal: `docs.google.com` → `152.52.146.99`, client_ip `10.10.16.35` (beda dari client_ip mencurigakan `10.10.16.14` di Q14).
- `ProxyEvents`: proxy di antara internal user & internet, nyatet full URL tiap web request termasuk HTTPS (shelter pakai SSL inspection). Kolom: `timestamp`, `src_ip`, `domain`, `url`, `method`, `status_code`.
- Potensi indikator mencurigakan lain: URL `http://LQ64CZXV5U.cl...` dari src_ip `10.10.16.22` — pola subdomain/host acak (random alphanumeric) khas C2 beacon, patut dicurigai lebih lanjut.
- HTTP status code: 200 (OK/success), 301/302 (redirect), 403 (forbidden), 404 (not found), 500 (server error).
- HTTP method: GET (retrieve, paling umum), POST (submit data: form/upload), PUT (update), DELETE (remove).
- Potensi indikator mencurigakan dari client_ip `10.10.16.14`: domain `api-sync-updates.top` dan `update-cdn-service.xyz` — nama generic "update/sync" + TLD .top/.xyz khas domain C2/malware, patut dicurigai lebih lanjut.
- **IP kunci buat section berikutnya: `185.174.137.42`** — dilingkarin 2x di catatan Jamie dengan "WHO IS THIS?". IP ini sama persis dengan hasil resolve `update-cdn-service.xyz` (lihat Q14) — kemungkinan ini C2 server attacker.

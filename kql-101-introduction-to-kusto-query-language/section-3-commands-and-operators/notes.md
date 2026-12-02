# Notes - Section 3: Commands & Operators: The Finishing Moves

## Schema tables
- (belum ada)

## Fakta penting dari narasi
- Struktur query KQL: nama Table dulu, baris berikutnya `| <command>` (pipe diikuti command).
- Command `take N` — ambil N row pertama buat preview data, tanpa jalanin query besar/berat.
- Command `count` — ngitung total row di table/hasil filter, berguna buat liat volume/frekuensi event (akses IP tertentu, failed login, berapa kali process jalan, dll) buat deteksi pola & aktivitas mencurigakan.
- Command `distinct <column>` — buang duplikat, cuma nampilin unique value di column itu (dipake juga buat: unique IP yang akses sistem, daftar username yang nyoba login, variasi process yang jalan). Bisa dirangkai `| count` buat ngitung jumlah unique value-nya.
- Command `where <column> == "<value>"` — filter row berdasarkan kondisi exact match. Bisa dirangkai beberapa `where` buat filter bertingkat (AND implisit antar baris).
- Operator `contains` di dalam `where` (contoh: `where name contains "richard"`) — match substring, **case-insensitive** (beda sama `==` yang case-sensitive & exact match). Dipake pas gak tau exact value-nya.
- Role "security" di JoJo's Hospital nama exactnya: **Security Officer**.
- Operator `has` — cari kata sebagai **standalone word** (beda sama `contains` yang match substring di mana aja, termasuk di dalam kata lain seperti "healthy"/"healthcare"). Lebih presisi, ngurangin false positive. Lesson nyaranin `has` buat Q7, tapi yang dijalanin tetep `contains` dan hasilnya (613) dianggap benar.
- Record count hasil query gak selalu perlu `| count` — bisa dibaca langsung dari badge "# N records" di UI hasil query (dipakai di Q9, Q11).
- Operator `!contains` — kebalikan `contains`, exclude row yang match substring itu (misal exclude sender dari domain internal).
- Command `order by <column> desc/asc` — urutin hasil berdasarkan column (misal `timestamp desc` buat liat yang paling baru di row teratas).
- Email sender eksternal mencurigakan yang kekirim ke Noemi Tep: `skirmishes.converts@yandex.com` (verdict BLOCKED, subject "[EXTERNAL] Over to in...").
- Operator `and` — gabungin beberapa kondisi di `where`, semua kondisi harus true (beda sama chaining `where` bertingkat yang hasilnya sama tapi ditulis 1 baris).
- IP `10.10.0.144` punya 59 failed login attempt di `AuthenticationEvents` — kandidat brute-force, perlu diawasin.
- Operator `or` — gabungin kondisi di `where`, hasil muncul kalau salah satu kondisi true (memperluas hasil, beda sama `and` yang mempersempit).
- IP `10.10.0.144` + `10.10.0.86` total 131 event di `AuthenticationEvents`.
- Operator `in (val1, val2, ...)` — shortcut buat banyak kondisi `or` di 1 column yang sama, lebih ringkas & efisien.
- 4 IP (`10.10.0.144`, `10.10.0.86`, `10.10.0.20`, `10.10.0.109`) total 169 failed login attempt.
- **Pivoting**: ambil value dari 1 table (misal IP di `Employees`) buat dipakai filter di table lain (misal `src_ip` di `OutboundNetworkEvents`) — cara nyambungin data antar sumber yang beda.
- Nancy Roberts: `ip_addr` = `10.10.0.30`, pernah akses 80 distinct URL di `OutboundNetworkEvents`.
- Comment di KQL pakai `//` — semua teks setelahnya diabaikan pas query jalan, berguna buat dokumentasiin temuan/catetan langsung di query pane.
- ADX bisa nyimpen banyak query dalam 1 pane (dipisah baris kosong) — highlight query yang mau dijalanin lalu klik Run, gak perlu buka tab baru.
- Statement `let <nama_var> = <query>;` — simpen hasil query (bisa berupa list value) ke variable, dipakai lagi di query berikutnya lewat `in(<nama_var>)`. Berguna buat hindari nulis `in (...)` manual yang panjang, dan bikin query lebih reusable/readable.
- Pivot field harus sesuai target table: buat `OutboundNetworkEvents` pivot pakai `ip_addr` (jadi `src_ip`), buat `AuthenticationEvents` pivot pakai `username` (table ini gak ada IP employee).
- Konfirmasi: skenario KQL 101 ini scope-nya **JoJo's Hospital** (terlihat dari database name `kc7001.eastus/JoJosHospital`).
- Operator `==` — exact match, **case-sensitive** (`"Security Analyst"` != `"security analyst"`).
- Format email address employee: `firstname_lastname@jojoshospital.org` (contoh: `noemi_tep@jojoshospital.org`).

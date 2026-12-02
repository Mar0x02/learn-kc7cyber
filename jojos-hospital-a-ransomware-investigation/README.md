# Jojo's Hospital: A Ransomware Investigation

## Tentang Game Ini
Jojo's Hospital, tulang punggung sistem kesehatan Lexington, lagi hadapin krisis kritis. Taruhannya gede: rumah sakit bisa pulih dan amankan data pasien 🏥, atau tumbang kena serangan ransomware yang melumpuhkan? 🛡️

Di tengah skenario tekanan tinggi ini, serangan ransomware terjadi. 😱 Kelompok hacking terkenal, **Lock Byte**, udah mengenkripsi file kritis rumah sakit, minta tebusan gede buat ngelepasinnya!

Di module ini, kita bakal bantu Jojo's Hospital investigasi serangan ini dan pulihin operasionalnya. Setiap keputusan, tiap bukti, dan tiap langkah strategis bisa nentuin nasib rumah sakit.

## Kenapa Module Ini Penting
Ransomware adalah jenis IR engagement #1 secara global. Module ini latihan skill kritis: nemuin patient zero, nelusurin intrusion vector, identifikasi exfiltration sebelum encryption, dan nentuin kapan harus trigger containment.

## Topik
`ransomware` `incident-response` `threat-hunting` `kql`

## Daftar Section
- [x] [Section 1: Crypto - but the bad kind](./section-1-crypto-but-the-bad-kind/README.md) — 34 question, done
- [x] [Section 2: Sharks in the hospital water](./section-2-sharks-in-the-hospital-water/README.md) — 27 question, done

## Ringkasan: Apa yang Dikerjain
**Section 1 (Crypto - but the bad kind)** — full attack chain investigation pakai KQL di database JoJo's Hospital:
1. **Ransom note** (Q1-Q5): grup **Lock Byte** kasih deadline 72 jam, slogan "we spend your money, so you don't have to", juga ancem pasien langsung (minta 10.000, ancem sebar SSN/medical history).
2. **Scope encryption** (Q6-Q7): 6420 file ter-enkripsi (`.encrypted`) di 321 host.
3. **Nemuin patient zero** (Q8-Q13): ransom note file `We_Have_Your_Data_Pay_Up.txt` cuma ketemu di 1 host (`AMFB-MACHINE`) milik **Anthony Davis**.
4. **Rekonstruksi commandline di `ProcessEvents`** (Q14-Q21): Anthony punya/jalanin `lockbyte_ransomer.exe`, nyebarin ke network share jadi `spread_ransomware.exe`, lalu nyuri 3 zip data pasien (`patient_data_exporter.exe`) dari berbagai share, upload ke `secure-health-access.com` lewat `curl`, dan hapus jejaknya.
5. **Pivot infrastruktur attacker** (Q22-Q29): domain exfil ternyata juga sumber download tool jahat; domain itu resolve ke 2 IP (`203.0.113.1`, `203.0.113.2`) yang juga punya domain lain (`emr-help.net`); IP-IP ini ngelakuin 37 request recon ke website rumah sakit (termasuk riset "bypass security" & cari "patient records").
6. **Root cause / initial access** (Q30-Q33): ternyata attacker (`203.0.113.1`) udah berhasil **login ke akun Anthony Davis sejak 2024-05-20** — ~1 bulan sebelum ransomware dieksekusi (17 Juni). Jadi bukan Anthony yang "kena duluan" pas serangan, tapi akunnya emang udah dikuasai attacker dari jauh-jauh hari (compromised credentials jadi initial access vector).

**Section 2 (Sharks in the hospital water)** — ngungkap gimana credentials Anthony Davis bisa dicuri duluan, ternyata ini serangan **2-stage dengan 2 kelompok beda**:
1. **SharkFin7** (access broker) — 1 Mei 2024, korban PERTAMA sebenernya **evbrowne (RQJQ-MACHINE)**, kejebak fake sponsored ad "Raising Cane's" → domain typo-squat `raisinkanes.com` → redirect chain (`nothing-to-see-here.net` / `totally-legit-domain.com`) → download `Raisin_Kane_Promo_Offer.docx` (macro) → drop & jalanin `cobaltstrike.exe` (C2 `93.238.22.122:50050`). SharkFin7 discovery manual (systeminfo, ipconfig, netstat, net user/localgroup/view), lateral move ke **AMFB-MACHINE (Anthony Davis)** tanggal 14 Mei (cobaltstrike C2 `93.238.22.123:50050`), scan jaringan pakai `advanced-ip-scanner.exe`, nyuri `network_diagrams.pdf` + `credentials.txt`, compress jadi `important_network_info.zip`, exfil ke `nothing-to-see-here.net`.
2. **Lock Byte** (ransomware operator) — BELI credentials Anthony Davis dari SharkFin7 di dark web, login pakai itu (20 Mei), lalu ~1 bulan kemudian (17 Juni) deploy `lockbyte_ransomer.exe`, enkripsi 6420 file, double extortion (ancem sebar data pasien + minta tebusan 10.000 ke pasien langsung).

**Benang merah besar:** access broker (SharkFin7) dan ransomware group (Lock Byte) adalah 2 entitas BEDA yang kerja sama lewat "access-as-a-service" — SharkFin7 jual akses yang udah dikuasainya, Lock Byte yang eksekusi encryption & extortion-nya.

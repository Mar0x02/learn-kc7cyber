# VirusTotal Fundamentals

## Tentang Game Ini
Specialized tools itu berguna—kalau tau cara pakainya. Analyst cybersecurity sering diharapkan bisa pakai VirusTotal, tapi training-nya jarang tersedia. Module ini full fokus di VirusTotal — beda dari training VirusTotal lainnya, module ini gak asumsi kita udah punya pengalaman sebelumnya, cukup punya akun gratis. Didesain buat semua level skill.

VirusTotal adalah salah satu tool publik yang paling umum dipakai di cybersecurity. Sekarang dimiliki Google, dan udah jadi bagian esensial dari cyber investigation.

## Tujuan Pembelajaran
- Baca header & Basic Properties file report: detection ratio, file hash (MD5/SHA-1/SHA-256), file type, dan kenapa gak bisa langsung percaya cuma dari angka detection doang
- Interpretasi tab Details: History (Creation Time, First/Last Submission, Last Analysis), Names (alias file & ganti nama gak ngubah hash), Signature Info (Signer, Counter Signer, X.509 Certificate, status revoked)
- Manfaatin Community tab (Comments, Contained in Collections/Graphs) buat dapet konteks yang gak disediain VirusTotal secara langsung (malware family, threat actor)
- **Pivoting** di tab Relations: dari file hash → domain/IP (Passive DNS Replication) → file lain yang related (Communicating Files, Execution Parents)
- Baca tab Behavior (sandbox analysis): File system actions, Registry actions (hive, persistence), Process tree (parent/child process), dan kenal teknik evasion kayak file size inflation/deflation
- Mapping temuan ke MITRE ATT&CK technique ID (Masquerading, DLL Search Order Hijacking, Malvertising)

## Topik
`virustotal` `malware-analysis` `threat-intelligence` `osint`

## Daftar Section
- [x] [Section 1: VirusTotal 101](./section-1-virustotal-101/README.md) — 15 question, done
- [x] [Section 2: VirusTotal 102](./section-2-virustotal-102/README.md) — 17 question, done
- [x] [Section 3: VirusTotal 103](./section-3-virustotal-103/README.md) — 11 question, done

## Ringkasan: Apa yang Dikerjain
Beda dari game KC7 lain yang berbentuk investigasi skenario intrusi, module ini murni **tutorial hands-on pakai tool VirusTotal** — gak ada narasi korban/attacker, tapi tetep pakai sample file/domain nyata buat latihan:

1. **Section 1 (VirusTotal 101)** — dasar baca file report: header, detection ratio, hash, file type, signature/certificate (known-distributor tag), dan 4 skenario kenapa file "trusted" tetep bisa dicurigai (salah hash, masquerading, DLL hijacking, supply chain attack kayak kasus 3CX). Ditutup dengan tab Details (History, Names, Basic Properties).
2. **Section 2 (VirusTotal 102)** — fokus ke Signature Info lebih dalam (Signer vs Counter Signer vs X.509), lalu pindah ke Community tab (comments bisa kasih info malware family & threat actor, termasuk waspada threat actor yang comment nyesatin) dan tab Relations buat **pivoting**: dari 1 file hash yang certificate signer-nya dicurigai (`M-Trans Maciej Caban`), ketemu 2 file lain dengan signer sama tapi malware family beda (Batloader, IcedID), lalu pivot ke domain C2 (`plivetrakoy.com`) → IP yang resolve ke situ → bukti domain itu "all bad" (dikontak 10 file malicious lain) → sampai nemu execution parent-nya (file ZIP).
3. **Section 3 (VirusTotal 103)** — lanjut nelusurin file dengan certificate signer yang sama, kali ini certificate-nya udah di-revoke. Pindah ke tab **Behavior** (sandbox DrWeb vxCube): belajar teknik evasion file size inflation (301 MB → gak kebaca sandbox) vs deflation (pakai tool Debloat → 2.52 MB, bisa dianalisis 5 sandbox), lalu baca File system actions (persistence via Startup folder), Registry actions (hive HKCU, key berisi PowerShell command yang pakai AES encryption), dan Process tree (parent process spawn `powershell.exe` sebagai child process).

**Benang merah across section:** satu certificate signer (`M-Trans Maciej Caban`) dipake buat sign banyak malware berbeda (Batloader, IcedID, file revoked di Section 3) — contoh nyata gimana certificate code signing bisa dicuri/disalahgunakan/dijual-beli kriminal buat ngelewatin trust yang biasanya dikasih ke file bersertifikat.

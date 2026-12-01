# Section 3: VirusTotal 103

- Tanggal mulai: 2026-12-01
- Role: Malware Analyst (self-paced tutorial, bukan roleplay investigasi)
- Status: done (11/11 question)

## Narasi
Lanjutan dari VirusTotal 102 (11 soal). Masih nelusurin file dengan certificate signer sama (`M-Trans Maciej Caban`, hash `2bf0a64fe7aea262c96fc7d52b1e28486ff607caa9513fd88583e19454f9c500`) — kali ini certificate-nya ternyata udah **explicitly revoked by its issuer** (isu: kriminal impersonate perusahaan buat dapet certificate, terus dijual ke banyak malware developer).

- Creation Time file ini jadul (1992) tapi itu **normal** buat compiler **Borland Delphi** (bukan indikator manipulasi, beda kasus sama Microsoft di Section 1).
- Teknik evasion lewat ukuran file: attacker **inflate** file jadi 301.35 MB biar gak kebaca sandbox (limit umum 100MB) → cuma 1 sandbox (DrWeb vxCube) yang sanggup analisis. Defender bisa **deflate** pake tool **Debloat** → ukuran jadi 2.52 MB → bisa dianalisis 5 sandbox sekaligus.
- Tab **Behavior** (pakai sandbox Dr.Web vxCube aja): file nulis ke folder Startup (`%APPDATA%\microsoft\windows\start menu\programs\startup\`) buat persistence, modifikasi registry hive **HKCU** (`HKEY_CURRENT_USER`) — salah satu key (`shell\open\command`) isinya PowerShell command yang manggil encryption **AES**, dan spawn child process `powershell.exe`.
- Ada juga info tambahan dari comment komunitas soal IP C2 yang gak muncul di tab Relations file ini — dicek manual di halaman IP, ketemu file DLL lain yang konek ke situ pada tanggal tertentu.

## Tables yang dipakai
Lihat [notes.md](./notes.md)

## Daftar question
- [x] [Q1](./q1.md)
- [x] [Q2](./q2.md)
- [x] [Q3](./q3.md)
- [x] [Q4](./q4.md)
- [x] [Q5](./q5.md)
- [x] [Q6](./q6.md)
- [x] [Q7](./q7.md)
- [x] [Q8](./q8.md)
- [x] [Q9](./q9.md)
- [x] [Q10](./q10.md)
- [x] [Q11](./q11.md)

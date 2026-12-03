# Notes - Section 3: VirusTotal 103

## Schema tables
- (gak pakai KQL tables — module ini full di dalam UI/tool VirusTotal)

## Fakta penting dari narasi
- Section ini fokus ke tab **Behavior** (sandbox analysis) buat file dengan certificate signer sama (`M-Trans Maciej Caban`) — certificate-nya ternyata udah di-**revoke** sama issuer-nya. Isu: kriminal bisa impersonate perusahaan buat dapet certificate, lalu jual ke banyak malware developer.
- File ini punya Creation Time "jadul" (1992) yang ternyata **normal** buat compiler **Borland Delphi** — bukan indikator manipulasi kayak kasus Microsoft di Section 1.
- Teknik evasion: attacker **inflate/pump** ukuran file (301.35 MB) biar kelewatan limit size sandbox (banyak sandbox gak bisa handle >100MB, max upload VT 650MB) → cuma 1 sandbox (DrWeb vxCube) yang bisa analisis. Defender bisa **deflate** file pake tool **Debloat** buat balikin ukuran wajar (2.52 MB) → bisa dianalisis 5 sandbox.
- **Aturan kerja di tab Behavior**: uncheck semua sandbox kecuali **Dr.Web vxCube** sebelum jawab soal (kecuali dibilang lain).
- Behavior penting file ini: nulis file ke folder Startup (`%APPDATA%\microsoft\windows\start menu\programs\startup\`) buat persistence, modifikasi registry hive **HKCU** (HKEY_CURRENT_USER), key `shell\open\command` isinya PowerShell command yang manggil **AES** encryption (`System.Security.Cryptography`), dan spawn child process **powershell.exe**.
- IP C2 yang dilaporkan komunitas (via comment, gak muncul di tab Relations) terhubung ke file DLL lain.
- Konsep penting: **registry hive** = cabang utama Windows Registry (HKCU, HKLM, HKCR, HKU, HKCC) — tiap registry key diawali salah satu hive ini.

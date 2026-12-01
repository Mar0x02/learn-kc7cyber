# Notes - Section 1: VirusTotal 101

## Schema tables
- (gak pakai KQL tables — module ini full di dalam UI/tool VirusTotal)

## Fakta penting dari narasi
- Module ini gak butuh akun berbayar, cukup free account VirusTotal.
- Gak butuh pengalaman VirusTotal sebelumnya.
- File/URL yang diupload ke VirusTotal dianggap **public** — organisasi berbayar bisa download. Jangan upload file sensitif/punya employer.
- Hash file contoh yang dipakai hampir sepanjang section: `60517f898bfac156cd298fd0a45f2e06cecee232a54667213458b99dc8d80de7` — detection ratio 0 (benign), tapi punya tag `known-distributor` (Microsoft) dan banyak nama alias (termasuk `rundll32`-related & nama random `rKpPlCbFgHgAfYwYlYjWu`).
- 3 skenario kenapa file dengan tag `known-distributor` masih perlu dicurigai: (1) salah ambil hash, (2) masquerading (rename file jadi nama benign — T1036), (3) DLL Search Order Hijacking (T1574.001).
- Skenario keempat (jarang): supplier-nya sendiri yang kompromis — contoh kasus: supply chain attack 3CX (2023).
- Field penting di tab **Details**: section **History** (Creation Time, First Submission, Last Submission, Last Analysis — First Seen in the Wild gak reliable/gak dijelasin VT), section **Names** (daftar nama file yang pernah diupload — ganti nama gak ngubah hash), section **Basic Properties** (MD5/SHA-1/hash lain + detail file type lebih lanjut).
- Microsoft sengaja set Creation Time "funky"/aneh di file-filenya biar bisa build dengan hash yang konsisten.

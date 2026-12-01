# Section 1: VirusTotal 101

- Tanggal mulai: 2026-11-30
- Role: Malware Analyst (self-paced tutorial, bukan roleplay investigasi)
- Status: done (15/15 question)

## Narasi
Section ini pelajaran dasar pakai VirusTotal (15 soal), semuanya nge-lookup 1 file hash yang sama (`60517f898bfac156cd298fd0a45f2e06cecee232a54667213458b99dc8d80de7`, alias `3CXDesktopApp.exe`/`rundll32`/dll — detection 0/benign tapi punya tag `known-distributor`):

- Apa itu VirusTotal dan aturan upload (file/URL yang diupload dianggap **public**, organisasi berbayar bisa download — jangan upload file sensitif/punya employer).
- Baca header report: detection ratio, meaningful name, file type, Last Modification/Analysis Date, tombol Reanalyze.
- 4 skenario kenapa file dengan tag `known-distributor` (misal Microsoft) tetep perlu dicurigai: (1) salah ambil hash, (2) **Masquerading** (T1036, rename file), (3) **DLL Search Order Hijacking** (T1574.001), (4) supply chain attack — contoh nyata: kasus **3CX** (2023).
- Tab Details: section **History** (Creation Time, First Submission — Microsoft sengaja set tanggal funky biar hash konsisten), section **Names** (alias file, termasuk nama random `rKpPlCbFgHgAfYwYlYjWu` — ganti nama gak ngubah hash), section **Basic Properties** (hash lain + detail compiler).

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
- [x] [Q12](./q12.md)
- [x] [Q13](./q13.md)
- [x] [Q14](./q14.md)
- [x] [Q15](./q15.md)

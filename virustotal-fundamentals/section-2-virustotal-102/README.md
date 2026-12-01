# Section 2: VirusTotal 102

- Tanggal mulai: 2026-12-01
- Role: Malware Analyst (self-paced tutorial, bukan roleplay investigasi)
- Status: done (17/17 question)

## Narasi
Lanjutan dari VirusTotal 101 (17 soal). Fokus ke **Signature Info**, **Community tab**, dan **Relations tab** (pivoting):

- Signature Info: beda Signer (developer/perusahaan yang nandatangin — bisa dipalsu/certificate dicuri, cth: file hash `47889253...` ngeklaim copyright Intel tapi first signer-nya ternyata `M-Trans Maciej Caban`) vs Counter Signer (stempel waktu) vs X.509 (format pembungkus certificate).
- Dari situ ketemu file lain dengan signer sama (`M-Trans Maciej Caban`) tapi malware family beda — lewat Community tab (Comments & Contained in Collections): file hash `a50bcbf0...` = popular threat label `trojan.stealer/msil`, dikaitin ke threat actor **JuiceLedger**. File hash `a54ca708...` = malware **Batloader** (dari comment `colinc_sophos`, distribusi via fake software website & malvertizing — MITRE **T1583.008**). File hash `0221bf1e...` (alias `IRS_form_Package...`) = malware **IcedID**.
- Pivoting di tab Relations: file IcedID kontak domain `plivetrakoy.com` → domain itu resolve ke beberapa IP (termasuk `193.149.180.175`) → domain yang sama dikontak 10 file lain, semuanya **all bad** → execution parent file IcedID ternyata file ZIP `IRS_form_Package_17-01-2023_19-25-53 (1).zip`.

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
- [x] [Q16](./q16.md)
- [x] [Q17](./q17.md)

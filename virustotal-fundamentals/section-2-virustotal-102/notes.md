# Notes - Section 2: VirusTotal 102

## Schema tables
- (gak pakai KQL tables — module ini full di dalam UI/tool VirusTotal)

## Fakta penting dari narasi
- Section ini fokus ke **Signature Info**, **Community** (comments/collections), dan **Relations** tab (pivoting).
- **Signature Info**: Signer = identitas developer yang nandatangin file (bisa dipalsu/dicuri — cth: file ngeklaim signer "Heart Craft Brewery", gak masuk akal buat rilis software). Counter Signer = pihak independen (TSA) yang nge-stempel waktu tandatangan biar signature tetep valid walau certificate udah expired. X.509 = format/pembungkus standar yang isinya semua detail certificate (signer, issuer/CA, masa berlaku, public key, signature).
- **Community tab**: section Comments & Contained in Collections berguna buat dapet konteks yang VT sendiri gak kasih (misal nama malware family, threat actor). Hati-hati: threat actor juga bisa comment buat nyesatin (klaim file "Clean"). Klik profile image user buat liat histori comment & identitas aslinya.
- **Relations tab**: tempat **pivot** antar indikator (file hash → domain → IP → file lain). Komponen penting: Passive DNS Replication (riwayat IP yang resolve ke domain), Communicating Files (file lain yang kontak domain yang sama — kalau detection-nya rata-rata tinggi semua, domain-nya kemungkinan besar malicious), Execution Parents (file "induk" yang nge-drop file ini, misal ZIP).
- Rantai pivot contoh kasus di section ini: file hash dengan signer `M-Trans Maciej Caban` (sama kayak Q3) → ketemu 2 file lain dengan signer sama tapi beda malware family (Batloader, IcedID) → salah satu file IcedID kontak domain `plivetrakoy.com` → domain itu resolve ke beberapa IP (salah satunya `193.149.180.175`, paling deket sama First Submission file) → domain itu juga dikontak 10 file lain yang semuanya bad → file IcedID asalnya dari ZIP `IRS_form_Package_17-01-2023_19-25-53 (1).zip` (SHA-1 `85d1e350486fea5945f46842685f248340fbf7dc`).
- Threat actor terkait di section ini: **JuiceLedger** (supply chain attack ke PyPI, 2022), **Batloader**, **IcedID**.
- MITRE ATT&CK technique relevan: **Malvertising** (T1583.008, sub-technique dari Acquire Infrastructure T1583).

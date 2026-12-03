# Notes - Section 2: Rows & Columns: Tag Team Champs of Data!

## Schema tables
- (belum ada)

## Fakta penting dari narasi
- Column = jenis info tertentu (nama, email, timestamp, dll).
- Row = 1 record/entry individual, berisi 1 set data lengkap.
- Operator `take N` — ambil N row pertama dari table (gak ada filter/sorting, cuma batesin jumlah row).
- Operator `where <column> == "<value>"` — filter row berdasarkan value di suatu column (contoh: `where role == "Pharmacist"`).
- Operator `count` — ngitung jumlah row hasil query (biasanya dirangkai setelah `where` buat ngitung jumlah record yang match filter).

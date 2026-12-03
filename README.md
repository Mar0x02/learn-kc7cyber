# Learn KC7 Cyber

Dokumentasi & write-up progress belajar cybersecurity (threat hunting) lewat [KC7 Cyber](https://kc7cyber.com) — platform training gratis berbasis skenario intrusi realistis, di mana kita investigasi "kasus" dengan query data (gaya Kusto/KQL) buat jawab pertanyaan per section.

## Struktur
KC7 ngelompokkin game-nya jadi beberapa "track" career path (Security Analyst I, II, dst). Tiap track punya folder sendiri di root, isinya 1+ game, dan tiap game isinya 1+ section:

```
<nama-track>/
  README.md                  # overview track: about this track, daftar game
  <nama-game>/
    README.md                # overview game: about this game, learning objectives, daftar section
    <nama-section>/
      README.md                # overview section: narasi/skenario, status, daftar question
      notes.md                 # schema table & fakta penting khusus section ini
      q1.md                    # 1 question = 1 file: pertanyaan, cara penyelesaian, jawaban
      q2.md
      ...
```

## Daftar track
- [security-analyst-i](./security-analyst-i/README.md) — 6 game, done
- [security-analyst-ii](./security-analyst-ii/README.md) — 6 lab, in-progress

# PlayTemplate

Game 3D ala Roblox yang bisa langsung dimainkan di browser. Dibangun dengan
[Three.js](https://threejs.org/) — tanpa perlu install apa pun, cukup buka
`index.html`.

## Cara main

Buka `index.html` di browser (atau aktifkan GitHub Pages untuk repo ini,
lalu buka situsnya). Kamu akan spawn di tengah map kosong.

| Kontrol | Fungsi |
| --- | --- |
| W / A / S / D atau panah | Bergerak |
| Spasi | Lompat |
| Shift | Lari |
| Drag mouse | Putar kamera |
| Scroll | Zoom kamera |
| R | Kembali ke spawn |

Di HP tersedia joystick virtual di kiri bawah dan tombol **LOMPAT** di kanan bawah.

## Fungsi dasar (sudah ada)

- **Karakter blocky ala Roblox (R6)** — kepala, badan, lengan, dan kaki dari
  balok, lengkap dengan animasi ayunan tangan/kaki saat berjalan dan pose
  lompat.
- **Gerakan & fisika** — akselerasi, gesekan, gravitasi, lompat, dan lari.
- **Kamera third-person** — orbit dengan drag mouse, zoom dengan scroll,
  mengikuti karakter.
- **Map kosong** — satu baseplate hijau 128×128 stud dengan tekstur stud khas
  Roblox, lengkap dengan batas tepi map dan titik spawn di tengah.
- **HUD** — FPS, posisi, dan kecepatan karakter.

## Struktur

- `index.html` — seluruh game (HTML + CSS + JavaScript + Three.js via CDN).

## Rencana selanjutnya

- Objek di map (rumah, pohon, obstacle)
- Sistem koin / poin
- Multiplayer
- Suara & efek

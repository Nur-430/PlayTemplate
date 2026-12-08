# PlayTemplate

Game 3D ala Roblox yang bisa langsung dimainkan di browser. Dibangun dengan
[Three.js](https://threejs.org/) — tanpa perlu install apa pun, cukup buka
`index.html`.

## Cara main

Buka `index.html` di browser (atau main langsung di
[playtemplate.vercel.app](https://playtemplate.vercel.app/)). Kamu akan
spawn di tengah map hutan.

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
- **Map Hutan (512×512 stud)** — hutan luas dari asset Roblox
  (`Assetpack_full.rbxm`): 320 pohon, 60 batu, ~160 semak/tanaman, jalan
  setapak tanah, pagar kayu, papan penunjuk, dan pad spawn abu-abu. Geometri
  pohon/batu/pagar diambil persis dari asset (ukuran, warna, rotasi tiap
  Part) lalu disebar acak dengan seed tetap. Batang pohon, batu, dan pagar
  punya tabrakan sederhana. Bayangan matahari mengikuti pemain.
- **HUD** — FPS, posisi, dan kecepatan karakter.

## Struktur

- `index.html` — seluruh game (HTML + CSS + JavaScript + Three.js via CDN).

## Rencana selanjutnya

- Bangunan dari asset (dinding, lantai, meja, PC setup di folder Buildings)
- Sistem koin / poin
- Multiplayer
- Suara & efek

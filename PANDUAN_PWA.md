# Panduan PWA — Aplikasi Bantuan Psikologi Awal (PFA)

Aplikasi ini kini ialah **Progressive Web App (PWA)**: boleh **dipasang** ke skrin utama telefon Android (dan iPhone), buka seperti app biasa tanpa bar pelayar, dan berfungsi **offline** selepas dibuka kali pertama.

---

## 1. Kandungan pakej

```
PFA-Sekolah-PWA/
├── index.html              ← aplikasi utama
├── manifest.webmanifest    ← maklumat app (nama, ikon, warna)
├── sw.js                   ← service worker (untuk offline & pemasangan)
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    └── apple-touch-icon.png
```

> **Penting:** keempat-empat jenis fail mesti berada bersama dalam folder yang sama. Pautan dalamnya menggunakan laluan relatif (`./`), jadi ia berfungsi sama ada di akar laman atau dalam subfolder.

---

## 2. Syarat WAJIB: HTTPS

PWA **hanya boleh dipasang melalui sambungan HTTPS** (atau `localhost` semasa ujian). Membuka fail terus dari telefon (`file://`) **tidak akan** membenarkan pemasangan.

| Hos | Sesuai? | Catatan |
|-----|---------|---------|
| **GitHub Pages** | ✅ Disyorkan | HTTPS automatik & percuma |
| Netlify / Firebase Hosting | ✅ | Seret-dan-lepas, HTTPS automatik |
| Cloudflare Pages | ✅ | Percuma, pantas |
| **Google Sites** | ❌ | Tidak menyokong service worker — PWA tak boleh dipasang |
| Google Apps Script web app | ⚠️ | Boleh dibuka tetapi pemasangan PWA tidak boleh dipercayai |

---

## 3. Host di GitHub Pages (cara paling mudah)

1. Log masuk ke **github.com** → **New repository** (cth. nama `pfa-sekolah`) → pilih **Public** → *Create*.
2. Klik **Add file → Upload files**. Seret masuk **kandungan** folder `PFA-Sekolah-PWA` (iaitu `index.html`, `manifest.webmanifest`, `sw.js`, dan folder `icons`). **Commit changes**.
3. Pergi ke **Settings → Pages**.
4. Di bawah *Build and deployment* → *Source*: pilih **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.
5. Tunggu 1–2 minit. Pautan app anda akan keluar, contohnya:
   `https://namaanda.github.io/pfa-sekolah/`

> Jika anda biasa dengan CLASP/Git, anda juga boleh `git push` seperti projek dashboard sebelum ini.

---

## 4. Cara pasang ke telefon Android (Chrome)

1. Buka pautan HTTPS tadi dalam **Chrome**.
2. **Cara A — butang dalam app:** tekan butang **“⬇ Pasang App”** di bahagian bawah kiri skrin (muncul automatik bila boleh dipasang).
3. **Cara B — menu Chrome:** tekan **⋮** (tiga titik) → **“Tambah ke Skrin Utama”** / *Install app* → **Pasang**.
4. Ikon **PFA** akan muncul di skrin utama. Buka — ia kini berjalan skrin penuh seperti aplikasi sebenar. 🎉

### iPhone / iPad (Safari)
iOS tidak menyokong butang pasang automatik. Sebaliknya: buka di **Safari** → tekan ikon **Kongsi** (kotak dengan anak panah) → **“Add to Home Screen”** → *Add*.

---

## 5. Offline

Selepas dibuka **sekali** dalam keadaan ada internet, app akan menyimpan dirinya. Lepas itu ia boleh dibuka **tanpa internet** — sesuai dibawa ke sekolah luar bandar atau ketika rangkaian lemah. (Fon Google turut disimpan supaya paparan kekal cantik offline.)

---

## 6. Cara kemas kini app

Apabila anda mengubah kandungan, lakukan dua perkara supaya pengguna mendapat versi terbaharu:

1. Muat naik semula fail yang berubah ke GitHub.
2. Buka **`sw.js`** dan naikkan nombor versi:
   ```js
   const CACHE = 'pfa-sekolah-v1';   →   const CACHE = 'pfa-sekolah-v2';
   ```
Service worker akan membersihkan cache lama secara automatik dan memuatkan versi baharu pada lawatan seterusnya.

---

## 7. Ujian pantas sebelum edar

- [ ] Pautan dibuka melalui **https://** (bukan `file://`)
- [ ] Butang **“⬇ Pasang App”** muncul di Chrome Android
- [ ] Selepas dipasang, ikon **PFA** ada di skrin utama
- [ ] Matikan data/Wi-Fi → app masih boleh dibuka
- [ ] Semua tiga mod (Guru / Menengah / Rendah) berfungsi

---

*Dibina oleh Cikgu Shahril · Jabatan Pendidikan Negeri Kedah*

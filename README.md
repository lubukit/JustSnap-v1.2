# JustSnap

JustSnap ialah aplikasi web responsif untuk pengurusan barang bawaan travel menggunakan aliran AI Object Detection. Versi ini dibina sebagai website statik supaya boleh terus dipaparkan oleh GitHub Pages melalui `index.html`.

Interface utama direka semula mengikut mockup JustSnap: latar hijau, paparan telefon, kad item, tab beg, alert barang tertinggal, snap kamera, manage item, history dan about.

## Cara jalankan

Untuk buka secara local, klik `index.html` atau jalankan server static:

```bash
python3 -m http.server 8080
```

## Jadikan website online

Projek ini sudah disediakan dengan GitHub Actions untuk deploy terus ke GitHub Pages. Upload projek ke repository GitHub, kemudian aktifkan:

```text
Settings > Pages > Build and deployment > GitHub Actions
```

Panduan penuh ada di `GITHUB_UPLOAD_GUIDE.md`.

## Struktur Website

- `index.html` - struktur semua skrin aplikasi.
- `styles.css` - reka bentuk responsif yang meniru mockup JustSnap.
- `app.js` - fungsi navigasi, scan AI simulasi, alert OK, add item, manage checklist dan history.
- `assets/images` - aset rasmi JustSnap daripada fail yang diberi.

## Nota AI

Fail `app.js` menyediakan simulasi pengesanan objek supaya website boleh digunakan terus tanpa model berat. Untuk produksi, bahagian `scan()` boleh diganti dengan API object detection sebenar.

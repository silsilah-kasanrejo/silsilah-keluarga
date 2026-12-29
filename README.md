# Silsilah Keluarga

## 1. Siapkan Firebase (login Google + database)
1. Buka https://console.firebase.google.com lalu buat proyek.
2. Authentication > Sign-in method > aktifkan Google.
3. Firestore Database > Create database (mode production).
4. Tab Rules: tempel isi `firestore.rules`, lalu Publish.
5. Project settings > Your apps > Web. Salin konfigurasinya ke `const config` di `index.html`.

## 2. Online di GitHub Pages
1. Buat repository baru, unggah `index.html`, `README.md`, `firestore.rules`.
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. Alamat situs: `https://USERNAME.github.io/NAMA-REPO/`
4. Di Firebase: Authentication > Settings > Authorized domains > tambahkan `USERNAME.github.io`.

## Catatan
- Setiap akun Google punya silsilah sendiri yang tidak bisa dibaca akun lain.
- `apiKey` Firebase boleh terlihat publik; pengaman datanya adalah Rules.

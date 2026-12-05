# Undangan Pernikahan Amir & Putri

Website undangan statis (HTML + CSS + JS), tanpa backend.

## Cara online-kan di GitHub Pages
1. Buat repo baru di GitHub, misalnya `undangan`.
2. Upload `index.html` dan folder `assets/` ke repo tersebut (atau `git push`).
3. Buka **Settings → Pages**. Di *Source* pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`, kemudian klik **Save**.
4. Tunggu 1–2 menit. Undangan bisa dibuka di `https://USERNAME.github.io/undangan/`.

## Link per tamu
Tambahkan `?to=` di belakang link:
- `https://USERNAME.github.io/undangan/?to=Bapak%20Budi`
- `https://USERNAME.github.io/undangan/?to=Keluarga+Ibu+Siti`

Tanpa `?to=`, sampul menampilkan "di Tempat".

## Mengubah isi
Bagian `EVENT` di atas `<script>` pada `index.html` berisi tanggal, jam, dan lokasi.
Isi `mapsUrl` dengan link Google Maps lokasi persis supaya tombol "Buka Peta" mengarah tepat ke titiknya.

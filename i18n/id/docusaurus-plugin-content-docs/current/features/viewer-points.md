---
sidebar_position: 8.3
---

# Poin Penonton

Penonton absen dan mengumpulkan poin dengan menonton stream Anda: chat, follow, berlangganan, memberi Bits, dan berdonasi. Poin bisa ditukar dengan hadiah yang Anda siapkan, atau dipakai untuk bermain mini game (judi, slot, dadu, dan plinko). Semuanya berjalan di dalam aplikasi: poin disimpan di komputer Anda, dan hasilnya tampil di OBS.

Twitch dan YouTube masing-masing punya daftar penonton dan aturan poin sendiri. Hadiah dan permainan dipakai bersama oleh kedua platform.

:::tip
Nyalakan sakelar di samping **Poin Penonton** pada menu kiri, lalu nyalakan **Twitch** dan/atau **YouTube** di tab **Pengaturan**. Poin hanya diberikan saat Anda sedang live.
:::

:::info YouTube
Aplikasi tidak pernah mengirim teks di chat YouTube. Di YouTube, semua hasil (absen, cek poin, hasil permainan) hanya tampil di overlay OBS. YouTube memerlukan [masuk sekali klik](../platforms/youtube).
:::

Halaman ini memiliki tujuh tab: **Pengaturan**, **Sumber poin**, **Perintah**, **Daftar hadiah**, **Permainan**, **Penonton**, dan **Tampilan**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URL sumber OBS
Salin URL dari **URL sumber OBS** di bagian atas halaman dan tambahkan masing-masing ke OBS sebagai Browser Source. Lihat [Cara Menambahkan Sumber di OBS](../getting-started/obs-source).

| Sumber | URL | Yang ditampilkan |
|---|---|---|
| Absen / Cek poin | `http://127.0.0.1:7272/points` | Kartu stempel saat penonton absen, dan kartu kecil berisi hasil perintah (hasil YouTube hanya tampil di sini) |
| Papan peringkat | `http://127.0.0.1:7272/points-board?n=10` | Penonton dengan poin terbanyak, Twitch dan YouTube dalam satu daftar. `n` menentukan berapa banyak yang ditampilkan |
| Permainan | `http://127.0.0.1:7272/points-games` | Semua permainan, satu per satu, ditambah pemberitahuan game di bagian atas |
| Daftar hadiah | `http://127.0.0.1:7272/points-rewards` | Semua hadiah yang aktif beserta harganya, selalu tampil |

:::warning
Kartu absen dan permainan memutar suara. Centang **Kontrol Audio via OBS** di properti browser source, jika tidak suara tidak akan terdengar di siaran.
:::

## Tab Pengaturan
- **Nama poin**: sebutan untuk poin Anda, misalnya "Kue". Dipakai di balasan chat, OBS, dan judul papan peringkat.
- **Jenis absen**: pilih salah satu.
  - **Absen per live**: sekali per siaran. Hari ketika Anda tidak live tidak memutus beruntun. Live lagi dalam 30 menit setelah selesai dihitung sebagai siaran yang sama.
  - **Absen harian**: sekali sehari, untuk streamer yang live setiap hari. Pada hari Anda tidak live, atur sebagai hari jeda (lihat **Penonton**), jika tidak penonton akan kehilangan beruntun mereka.
- **Absen otomatis saat chat**: pesan pertama penonton saat Anda live langsung mengabsen mereka, jadi tidak perlu mengetik perintah absen. Perintah juga dihitung: penonton yang pesan pertamanya `!points` akan diabsen dulu, lalu melihat total barunya.
- **Milestone absen beruntun**: poin tambahan saat beruntun absen penonton mencapai jumlah ini (default 7, 14, dan 28). Setelah milestone terakhir, setiap N kali berturut-turut berikutnya memberi poin lagi. Terlewat sekali, beruntun direset.
- **Akun yang diabaikan**: akun yang tidak pernah absen atau mendapat poin, misalnya bot chat lain. Satu per baris.

## Sumber poin
Atur berapa poin yang diberikan setiap aksi. Twitch dan YouTube punya pengaturan terpisah, dan setiap sumber bisa dimatikan.

| Sumber | Catatan |
|---|---|
| Absen per live / harian | Poin untuk setiap absen |
| Pesan chat | Poin per pesan, dengan cooldown dan batas per siaran agar spam tidak menguntungkan |
| Follow (Twitch) | Hanya sekali per orang |
| Langganan, langganan hadiah (Twitch) | Langganan hadiah memberi poin kepada pemberi, bukan penerima |
| Bits (Twitch) | Poin per 100 Bits |
| Subscribe (YouTube) | Hanya berlaku untuk orang yang langganannya publik |
| Member baru, perpanjangan keanggotaan, keanggotaan hadiah (YouTube) | Keanggotaan hadiah memberi poin kepada pemberi |
| Super Chat, Super Sticker (YouTube) | |
| Donasi (layanan pembayaran) | Donasi ECPay, O'Pay, PayPal, dan Stripe hanya berisi nama panggilan, jadi sebagian besar tidak bisa dicocokkan dengan penonton di chat. Mati secara default |

**Bonus peran** melipatgandakan poin absen dan chat untuk pelanggan, member, VIP, dan moderator. Bonus bertumpuk dengan dikalikan (100 × 120% × 150% = 180).

## Perintah
Semua perintah memakai satu prefiks yang sama (default `!`). Semua kata perintah bisa diubah. Perintah yang sudah dipakai fitur lain (Bot Obrolan, Permintaan Lagu, Giveaway) ditampilkan dengan warna merah.

| Perintah | Siapa | Fungsi |
|---|---|---|
| `!checkin` | Semua orang | Absen (tidak perlu jika absen otomatis aktif) |
| `!points` | Semua orang | Melihat poin sendiri. `!points @nama` menampilkan poin orang lain |
| `!redeem nama hadiah` | Semua orang | Menukar hadiah |
| `!shop` | Semua orang, **khusus Twitch** | Menampilkan daftar hadiah di chat Twitch. Penonton YouTube melihat overlay **Daftar hadiah** |
| `!addpoints @nama 100` | Streamer dan MOD | Menambah poin (pakai angka negatif untuk mengurangi poin) |
| `!setpoints @nama 500` | Streamer dan MOD | Mengatur poin penonton |

Kata perintah default mengikuti bahasa aplikasi (bahasa Mandarin untuk Mandarin Tradisional / Sederhana, bahasa Inggris untuk bahasa lainnya). Kata yang Anda ubah sendiri tetap dipertahankan.

**Balasan teks di Twitch**: setiap perintah bisa membalas di chat Twitch; matikan per perintah. **Tampilkan juga hasil Twitch di layar OBS** menampilkan hasil Twitch di `/points` juga.

### Perintah game
Daftar perintah game yang hanya bisa dibaca. Titiknya hijau saat permainan aktif dan abu-abu saat mati. Klik **Ubah** untuk membuka permainan itu di tab **Permainan**.

### Pin chat
Membuat satu baris berisi perintah yang bisa dipakai penonton, siap ditempel di chat lalu disematkan. Klik **Salin** di samping **Twitch** atau **YouTube**, kirim di chat, lalu sematkan pesan itu.

- Hanya perintah yang bisa dipakai penonton dan sedang aktif yang dicantumkan. Perintah staf tidak dicantumkan, perintah absen tidak dicantumkan jika absen otomatis aktif, dan `!shop` hanya ada di baris Twitch.
- Catatan merah muncul jika baris melebihi batas chat (Twitch 500, YouTube 200 karakter).

## Tab Daftar hadiah
### Hadiah
Klik **+ Tambah** lalu isi:

- **Nama hadiah** dan **Harga**
- **Setelah ditukar**:
  - **Notifikasi OBS (streamer melakukannya sendiri)**: sebuah kartu muncul di `/points` dan Anda memenuhinya sendiri
  - **Permintaan lagu (diputar berikutnya)**: penonton mengetik `!redeem nama hadiah judul lagu atau link`; lagu dimasukkan sebagai lagu berikutnya di [Permintaan Lagu](./song-request)
  - **Putar roda sekali**: memutar salah satu [Spin Wheel](./turntable) Anda
  - **Tambah waktu timer**: menambah (atau mengurangi) detik di salah satu [timer hitung mundur](./timer) Anda
- **Per penonton per live** dan **Jeda** (0 = tanpa batas)
- **Perlu persetujuan streamer**: penukaran menunggu di **Menunggu persetujuan** sampai Anda **Setujui**. **Tolak** akan mengembalikan poin
- **Hanya saat live**

Setiap hadiah punya tombol **Uji** yang menampilkan kartunya di OBS (tidak ada yang dijalankan dan tidak ada yang membayar). Seret pegangan ⠿ untuk mengubah urutan hadiah; overlay daftar hadiah mengikuti urutan yang sama.

Di bawah daftar hadiah ada **Menunggu persetujuan** dan **Riwayat penukaran**, terpisah untuk Twitch dan YouTube.

### Overlay daftar hadiah
`/points-rewards` menampilkan setiap hadiah yang aktif beserta harganya, dan cara menukar di samping judul. Hadiah permintaan lagu menampilkan perintah lengkap di bawahnya, misalnya `!redeem Lagu-berikutnya judul lagu atau link`. Tampilannya diatur di tab **Tampilan**.

## Tab Permainan
Empat permainan: **Judi**, **Slot**, **Dadu**, dan **Plinko**. Pengaturannya dipakai bersama oleh Twitch dan YouTube.

- Permainan hanya berjalan saat Anda live.
- Aplikasi yang menentukan setiap hasil; OBS hanya memutar animasinya.
- Poin diambil (dan kemenangan diberikan) saat permainan masuk antrean. Semua permainan berbagi satu antrean hingga 20; jika penuh, penonton diminta mencoba lagi nanti dan tidak ada poin yang diambil.
- Setiap permainan punya **Taruhan minimum**, **Taruhan maksimum** (0 = tanpa batas), dan **Jeda** per penonton. Penonton bisa bertaruh `all` (semua).
- Halaman pengaturan menampilkan **pengembalian jangka panjang** setiap permainan. Di atas 100% berarti penonton makin untung poin semakin sering bermain.
- Setiap permainan punya tombol **Uji** yang memutar contoh di OBS.

Di bagian atas tab:

- **Teks pemberitahuan game**: font, warna, dan ukuran pemberitahuan di atas permainan pada `/points-games`, misalnya "Bob: Antrean game penuh". Pemberitahuan selalu menyebut siapa pemilik perintahnya. Klik **Uji pemberitahuan** untuk menampilkan contoh secara bergantian.
- **Penundaan hasil di chat**: hasil judi, slot, dan dadu dikirim ke chat Twitch sekian detik setelah OBS menampilkannya, agar penonton tidak membaca hasilnya sebelum melihatnya di stream. Sesuaikan dengan delay stream Anda (biasanya 2–10 detik di Twitch).

Setiap permainan punya tab **Pengaturan** dan **Tampilan**.

### Judi
`!gamble 500`. Atur **peluang menang** dan berapa yang dibayar saat menang (taruhan × pembayaran). Sebuah koin dilempar di OBS. Tampilan: gambar menang/kalah, warna koin, dan teks.

### Slot
`!slots 500`. Tiga gulungan; tiga simbol sama membayar taruhan × pengali **Tiga sama** simbol tersebut, dan dua simbol sama membayar pengali **Dua sama** bersama (0 = tidak dibayar).

- 3 sampai 8 simbol. Masing-masing punya **Bobot** (makin tinggi makin sering muncul); peluang setiap simbol ditampilkan di sampingnya. Ganti gambar simbol langsung di tempat, atau seret ⠿ untuk mengubah urutan.
- Gunakan simbol bawaan atau unggah gambar Anda sendiri.
- **Gambar mesin**: mesin bawaan (tiga warnanya bisa diubah), atau PNG 1024 × 1024 Anda sendiri dengan lubang gulungan transparan. Klik **Unduh templat** untuk melihat letak lubang dan teks.
- Suara putaran, bunyi klik saat berhenti, dan jingle kemenangan bisa dinyalakan atau dimatikan. Pengali bisa ditampilkan di bawah setiap simbol.

### Dadu
Satu ronde dibuka otomatis setiap N menit saat Anda live (default 30), atau klik **Buka ronde sekarang**. Penonton bertaruh selama waktu taruhan (default 60 detik):

| Taruhan | Perintah | Menang jika keluar |
|---|---|---|
| Ganjil / Genap | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Besar / Kecil | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Satu angka | `!1` sampai `!6`, misalnya `!6 500` | Angka itu |

- Penonton bisa memasang beberapa taruhan dalam satu ronde, hingga **Maks. per penonton per ronde**. Atur pembayaran untuk setiap jenis taruhan.
- Selama ronde berlangsung, permainan lain dijeda dan penonton diminta mencoba lagi sebentar lagi.
- Offline, klik **Batalkan ronde (kembalikan taruhan)**, atau menutup aplikasi akan mengembalikan semua taruhan.
- Taruhan tidak dibalas di chat. Di Twitch, pembukaan ronde dan hasilnya masing-masing diumumkan sekali di chat.
- Musik tunggu (8 lagu bawaan atau tanpa musik, dengan pengatur volume) dan suara lemparan dadu.

### Plinko
`!plinko 500`. Bola jatuh melewati 8–12 baris pasak dan membayar taruhan × pengali slot tempat bola mendarat. Slot di pinggir jarang, slot di tengah sering; Anda mengatur pengali setiap slot. Penonton bisa menjatuhkan hingga 5 bola sekaligus, dan pemain berikutnya dalam antrean tidak perlu menunggu papan tertutup lalu terbuka lagi. Plinko tidak pernah membalas di chat.

## Tab Penonton
Cari penonton, ubah poin secara manual, dan lihat beruntun absen setiap penonton.

- **Hari jeda** (absen harian): tandai hari ketika tidak ada yang bisa absen (tidak live, kena ban, listrik padam). Penonton yang melewatkannya tetap mempertahankan beruntun mereka. Hingga 14 hari ke belakang.
- **Siaran yang tidak dihitung untuk beruntun** (absen per live): centang siaran khusus member atau khusus pelanggan. Penonton yang melewatkannya tetap mempertahankan beruntun mereka.

Data penonton disimpan di file tersendiri dan dicadangkan setiap kali Anda mulai live (7 cadangan terakhir disimpan). Jika file tidak bisa dibaca, cadangan terbaru dimuat dan aplikasi memberi tahu Anda.

## Tab Tampilan
Pilih **Absen / Cek poin**, **Papan peringkat**, atau **Daftar hadiah** di bagian atas. Masing-masing punya pratinjau, font, warna, dan ukuran untuk setiap jenis teks, warna latar, dan CSS kustom. **Kembalikan default** mengembalikan tampilannya.

Ketiganya bisa dibagikan sebagai [gaya tema](./themes) dan diterapkan dari Steam Workshop. Permainan punya tab **Tampilan** sendiri di dalam tab **Permainan** dan tidak termasuk dalam tema.

:::info Batasan Versi Uji Coba
- Hanya satu permainan yang bisa aktif dalam satu waktu
- Slot tidak bisa memakai gambar Anda sendiri (simbol atau gambar mesin)
- Hanya 1 hadiah
- Musik tunggu dadu: hanya lagu bawaan
- Nama poin tidak bisa diubah (hanya nama bawaan)
- Tidak ada CSS kustom, dan tema tidak bisa diterapkan
- Overlay menampilkan watermark: pada overlay absen dan permainan saat sesuatu sedang tampil, dan setiap beberapa menit pada papan peringkat dan daftar hadiah

Lihat [Perbandingan Versi Uji Coba / Versi Penuh](../getting-started/trial-comparison).
:::

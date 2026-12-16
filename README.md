# Kaunter POS

Sistem kaunter (POS) untuk kedai F&B kecil. Ia berjalan dalam pelayar pada tablet, telefon atau komputer, dan menyimpan semua data dalam Google Sheet anda sendiri.

**Alamat kaunter:** https://tashapizzakajang-hue.github.io/kaunter-pos/

## Apa yang ada

- **Jualan:** menu ikut kategori, troli, pesanan Kedai / Pickup / Apps (Grab, Shopee, Foodpanda, Misi), diskaun, caj delivery.
- **Set:** harga set (Set Solo, Duo, Family) diberi automatik bila troli ada isi set.
- **Bayaran:** Tunai (dengan baki dan pembundaran 5 sen), Kad, DuitNow QR, e-Wallet, Apps, atau **Belum bayar** untuk customer yang bayar kemudian.
- **Resit:** cetak, salin teks atau simpan sebagai fail .txt.
- **Pesanan:** sejarah ikut tarikh, senarai pesanan belum bayar, bayar kemudian, ubah item pesanan belum bayar, batal pesanan, masukkan pesanan lepas dari buku.
- **Laporan:** kutipan ikut jam atau hari, saluran jualan, kaedah bayaran, semua item terjual (qty dan RM), ringkasan tutup kedai, eksport CSV.
- **Menu dan Tetapan:** tambah dan ubah item, tanda habis stok, susun kategori dan item, tema warna.

## Di mana data disimpan

Semua data ada dalam Google Sheet **Jualan Kaunter POS**:

| Tab | Isi | Boleh diubah terus dalam sheet? |
|---|---|---|
| Jualan | Satu baris setiap pesanan. Lajur **Status**: Dibayar, Belum bayar atau Dibatalkan | Jangan. Bayar atau batal pesanan melalui kaunter. |
| Item | Satu baris setiap item yang dijual | Jangan |
| Ringkasan harian | Jumlah setiap hari (formula) | Jangan |
| Item terlaris | Kedudukan item (formula) | Jangan |
| Ikut staf | Jumlah item setiap staf ikut kategori, untuk kiraan gaji (formula) | Ya, tarikh di **B1** dan **B2** sahaja |
| Menu | Senarai menu, termasuk set (kategori **Set**) | Ya: nama, harga, kategori, pilihan, stok |
| Tetapan | Nama kedai, alamat, SST dan lain-lain | Ya, lajur **Nilai** sahaja |

Jangan tukar nama tab atau susunan lajur. Kaunter bergantung padanya.

Perubahan yang dibuat terus dalam sheet muncul di kaunter dalam masa 5 minit. Untuk melihatnya serta-merta, tekan **Tetapan → Segerak sekarang** atau muat semula kaunter.

Lajur **Pilihan** dalam tab Menu ditulis begini: `Ais, 0.30; Kurang manis; Tambah telur, 1.50`. Pilihan dipisahkan dengan `;`, dan harga tambahan (jika ada) diletak selepas koma.

## Persediaan (sekali sahaja)

### 1. Pasang skrip dalam Google Sheet

1. Buka Google Sheet **Jualan Kaunter POS**.
2. Pilih menu **Extensions → Apps Script**. Tab baharu akan terbuka.
3. Padam semua kod yang ada dalam fail `Code.gs`.
4. Buka fail [`apps-script/Code.gs`](apps-script/Code.gs) dalam repo ini, tekan butang **Copy raw file**, dan tampal ke dalam editor Apps Script.
5. Cari baris ini di bahagian atas:
   ```
   const PIN = 'TUKAR-PIN-INI';
   ```
   Tukar `TUKAR-PIN-INI` kepada PIN rahsia anda, contohnya `const PIN = '482915';`. Gunakan sekurang-kurangnya 6 digit.
6. Tekan ikon **Save** (cakera).
7. Tekan **Deploy → New deployment**.
8. Tekan ikon gear di sebelah **Select type** dan pilih **Web app**. Isi:
   - **Description:** Kaunter POS
   - **Execute as:** Me
   - **Who has access:** Anyone
9. Tekan **Deploy**. Google akan minta kebenaran:
   - Tekan **Authorize access** dan pilih akaun Google anda.
   - Jika keluar amaran "Google hasn't verified this app", tekan **Advanced**, kemudian **Go to … (unsafe)**. Skrip ini milik anda sendiri, jadi ia selamat.
   - Tekan **Allow**.
10. Salin **Web app URL**. Ia bermula dengan `https://script.google.com/macros/s/` dan berakhir dengan `/exec`.

### 2. Sambungkan kaunter

1. Buka https://tashapizzakajang-hue.github.io/kaunter-pos/
2. Pergi ke **Tetapan → Sambungan Google Sheets**.
3. Tampal **URL skrip** dan masukkan **PIN**, kemudian tekan **Sambung**.

### 3. Peranti lain (tablet atau telefon pekerja)

Pada peranti yang sudah bersambung, pergi ke **Tetapan → Sambungan Google Sheets → Salin pautan untuk peranti lain**. Hantar pautan itu ke peranti lain dan buka di sana. Peranti itu akan bersambung secara automatik.

Pautan ini mengandungi URL skrip dan PIN, jadi hantar hanya kepada pekerja kedai anda. Jika pautan terlepas ke orang lain, tukar PIN dalam skrip dan buat **New version** (lihat di bawah).

### 4. Pasang sebagai aplikasi di Android

1. Hantar pautan persediaan ke peranti Android. Buka pautan itu dalam **Chrome**, bukan dalam WhatsApp atau aplikasi lain. Jika pautan terbuka dalam WhatsApp, tekan menu ⋮ dan pilih **Open in Chrome**.
2. Pastikan status di penjuru atas kaunter menunjukkan **Disegerakkan**.
3. Dalam Chrome, tekan menu ⋮ dan pilih **Add to Home screen**, kemudian **Install**.
4. Ikon **Kaunter** akan muncul di skrin utama. Kaunter dibuka skrin penuh tanpa bar alamat.

Untuk tablet di kaunter, panjangkan masa skrin padam: **Settings → Display → Screen timeout**.

Di iPhone atau iPad, gunakan Safari: butang **Share → Add to Home Screen**.

## Pesanan belum bayar

Untuk customer yang ambil pesanan dahulu dan bayar kemudian:

1. Masukkan pesanan seperti biasa dan tekan **Bayar**.
2. Pilih **Belum bayar**, kemudian **Simpan, belum bayar**. Pesanan terus masuk ke page **Pesanan** dengan status **Belum bayar** dan nombor pesanannya sendiri. Resit boleh dicetak sebagai bil, bertanda `*** BELUM BAYAR ***`.
3. Tab **Pesanan** menunjukkan bilangan pesanan belum bayar. Di bahagian atas page Pesanan, kotak **Belum bayar** menyenaraikan semua pesanan belum bayar dari semua tarikh.
4. Bila customer bayar, tekan **Bayar** pada pesanan itu (atau ketik pesanan, kemudian **Bayar**). Pilih kaedah bayaran seperti biasa. Resit penuh dicetak dengan masa bayaran.
5. Jika customer tambah atau buang item sebelum bayar, ketik pesanan dan tekan **Ubah item**. Pesanan dibuka di troli. Selepas mengubah, tekan **Bayar**, kemudian bayar terus atau pilih **Belum bayar** untuk simpan perubahan. **Tutup tanpa simpan** membuang perubahan dan pesanan kekal seperti asal.

Jualan belum bayar tidak dikira dalam kutipan, laporan, kaedah bayaran atau kiraan gaji staf (semua formula dalam sheet mengira status **Dibayar** sahaja). Bila dibayar, ia dikira pada **tarikh pesanan dibuat**, bukan tarikh bayar. Contohnya pesanan 11 Dis yang dibayar 13 Dis masuk laporan 11 Dis. Staf pesanan kekal staf yang mengambil pesanan.

Dalam Google Sheet, pesanan belum bayar boleh dilihat dengan menapis lajur **Status** dalam tab Jualan.

## Pesanan lepas (dari buku)

Untuk pesanan yang hanya ditulis dalam buku dan belum masuk kaunter, contohnya semasa internet putus:

1. Di troli, tekan **+ Pesanan lepas**. Atau buka page **Pesanan**, pilih tarikh itu, dan tekan **+ Masukkan pesanan dari buku**.
2. Jalur kuning **Pesanan lepas** muncul di atas troli. Pilih **tarikh**, sehingga 31 hari lepas. **Masa** tidak wajib, jadi isi hanya jika buku ada catat masa.
3. Masukkan item, staf dan nama seperti biasa, kemudian tekan **Bayar** (butang menunjukkan tarikh, contohnya `Bayar · 15 Dis`). Pilih kaedah bayaran, atau **Belum bayar** jika customer belum bayar.
4. Selepas simpan, troli kekal pada tarikh yang sama untuk pesanan seterusnya dari buku. Tekan **×** pada jalur kuning untuk kembali ke pesanan hari ini.

Pesanan lepas:

- dikira pada **tarikh yang dipilih** dalam laporan, Ringkasan harian dan Ikut staf, sama seperti pesanan biasa hari itu;
- diberi nombor selepas pesanan terakhir hari itu, contohnya #015 jika hari itu sudah ada #001 hingga #014;
- dicetak dengan baris `Dimasukkan lewat:` dan masa ia dimasukkan ke kaunter;
- tanpa masa, disimpan pada **12:00** dalam lajur Masa di Google Sheet. Kaunter menunjukkan `–` sebagai masa, dan pesanan itu tidak dimasukkan dalam carta **Kutipan ikut jam**.

Dalam Google Sheet, baris pesanan lepas ditambah di bawah sekali dalam tab Jualan dan Item, bukan di tengah-tengah hari itu. Formula mengira ikut tarikh, jadi jumlahnya tetap betul.

## Set

Set ialah baris dalam tab Menu dengan kategori **Set**. Set tidak muncul sebagai butang di skrin Jualan. Staf masuk pizza dan air seperti biasa, dan kaunter memberi harga set sendiri bila troli ada semua isi set.

| Nama | Harga (RM) | Kategori | Pilihan (isi set) |
|---|---|---|---|
| Set Solo Classic | 16.00 | Set | `Classic Pizza; Minuman (Classic)` |
| Set Solo Premium | 18.00 | Set | `Premium Pizza; Minuman (Classic)` |
| Set Solo Special | 23.00 | Set | `Special Pizza; Minuman (Classic)` |
| Set Duo | 29.00 | Set | `Spicy Chicken; Cheesy` |
| Set Family | 50.00 | Set | `2 x Classic Pizza; Premium Pizza; Special Pizza` |

Setiap isi dalam lajur **Pilihan** dipisahkan dengan `;` dan boleh ditulis sebagai:

- **nama item**, contohnya `Cheesy`;
- **kategori**, contohnya `Classic Pizza` (mana-mana pizza Classic);
- **kategori dengan saiz dalam kurungan**, contohnya `Minuman (Classic)` (mana-mana air yang namanya berakhir dengan "(Classic)");
- dengan **bilangan** di depan, contohnya `2 x Classic Pizza`.

Set juga boleh ditambah atau diubah di kaunter: **Menu → + Tambah item**, kategori `Set`. Borang menunjukkan item yang sepadan dengan setiap baris isi, dan menolak ejaan yang tidak sepadan.

Cara set diberi:

- Kaunter memilih gabungan set yang paling jimat untuk customer. Contohnya 4 pizza (2 Classic, 1 Premium, 1 Special) dengan 4 air Classic menjadi 4 Set Solo (jimat RM4), bukan Set Family (jimat RM3). Jika jimat sama, kaunter pilih bilangan set yang paling sedikit.
- Tambahan seperti Cheese dan Mayo tetap dicaj di atas harga set.
- Troli menunjukkan setiap set dan jumlah jimatnya, contohnya `Set Solo Classic -1.00`.
- Set diberi untuk semua jenis pesanan, termasuk Apps.
- Untuk berhenti memberi satu set (contohnya promosi tamat), tutup suis **Aktif** set itu di page Menu, atau nyahtanda **Ada stok** dalam tab Menu.

Di resit, set dicetak dengan harga set dan isinya di bawah:

```
1 x Set Solo Classic       16.00
    Hawaii
    + Cheese                3.00
    Mocha (Classic)
```

Dalam tab **Item**, set ialah satu baris dengan harga set (kategori Set), diikuti isinya pada harga RM 0.00 (atau harga tambahan sahaja). Jadi setiap pizza dan air dalam set masih dikira dalam kuantiti item, **Jumlah pizza** dan **Item terlaris**, manakala hasil jualan set ada pada baris set. Lajur **Jumlah item** dalam tab Ikut staf tidak mengira baris set, supaya satu Set Solo dikira 2 item (pizza dan air), bukan 3.

## Staf dan kiraan gaji

1. Tambah nama staf di kaunter: **Tetapan → Staf → Tambah**.
2. Sebelum bayar, pilih staf di troli. Butang Bayar terkunci sehingga staf dipilih. Pilihan diingat pada peranti itu untuk pesanan seterusnya, jadi tukar bila staf lain mengambil alih.
3. Nama staf dicetak pada resit, dan disimpan dalam lajur **Staf** di tab Jualan dan Item.
4. Untuk gaji, buka tab **Ikut staf** dalam Google Sheet. Tukar tarikh di **B1** (dari) dan **B2** (hingga). Jadual kiri menunjukkan jumlah item (tanpa baris set), jualan dan **Jumlah pizza** setiap staf. Jumlah pizza mengira semua kategori yang namanya mengandungi "Pizza" (Classic, Premium dan Special). Jadual kanan memecahkan jumlah item ikut kategori, contohnya Special Pizza, Classic dan Premium. Hanya pesanan yang dibayar dikira.

Dalam kaunter, tab **Laporan** juga menunjukkan kad **Ikut staf** untuk tempoh yang dipilih.

## Mengemas kini skrip

Jika anda menukar PIN atau saya hantar versi baharu `Code.gs`:

1. Tampal kod baharu (atau tukar PIN) dalam Apps Script, kemudian tekan **Save**.
2. Tekan **Deploy → Manage deployments**, kemudian ikon pensel (**Edit**).
3. Pada **Version**, pilih **New version**, kemudian tekan **Deploy**.

URL kekal sama, jadi peranti tidak perlu disambung semula. Hanya jika PIN ditukar, masukkan PIN baharu di setiap peranti.

Selepas kemas kini, buka **Tetapan → Segerak sekarang** di kaunter (atau muat semula kaunter). Pilihan **Belum bayar** dikunci sehingga kaunter bersambung ke skrip versi baharu.

### Tab Tertangguh (versi lama)

Versi lama ada fungsi **Simpan dulu / Tertangguh**. Ia sudah diganti dengan **Belum bayar**. Sebelum mengemas kini skrip, selesaikan dahulu semua pesanan dalam Tertangguh. Selepas skrip baharu di-deploy, tab **Tertangguh** dalam Google Sheet tidak digunakan lagi dan boleh dipadam.

## Cetak resit

Tekan **Cetak** pada resit. Pelayar akan membuka tetingkap cetak. Untuk printer thermal, pilih saiz kertas 58 mm atau 80 mm dalam tetingkap cetak, dan tetapkan lebar yang sama di **Tetapan → Resit**.

Logo kedai dicetak di atas resit. Untuk menukarnya, ganti fail `logo.png` dalam repo ini dengan logo baharu (hitam di atas latar telus atau putih, lebar sekitar 480 piksel).

Di Android, tetingkap cetak menggunakan khidmat cetak Android. Printer thermal Bluetooth biasanya perlukan aplikasi khidmat cetak daripada jenama printer itu, atau aplikasi khidmat cetak umum seperti RawBT dari Play Store. Selepas dipasang, printer itu akan muncul dalam senarai printer di tetingkap cetak.

## Had

- Kaunter perlukan internet untuk menyimpan jualan. Jika internet terputus, jualan tidak dapat disimpan sehingga sambungan pulih.
- Setiap simpanan mengambil masa 1 hingga 3 saat kerana ia melalui Google.
- Peranti lain menerima perubahan dalam masa 30 saat.

## Fail dalam repo

- `index.html`: aplikasi kaunter.
- `manifest.webmanifest` dan ikon `*.png`: membolehkan kaunter dipasang sebagai aplikasi di telefon dan tablet.
- `apps-script/Code.gs`: skrip untuk Google Sheet.

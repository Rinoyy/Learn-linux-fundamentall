# Level 3 — Manajemen File & Folder

Selamat datang di level paling penting di seri ini! 🎉

Di level sebelumnya, lo udah bisa **lihat-lihat** isi folder. Sekarang, kita mulai **kerja beneran**:

- Bikin folder baru
- Bikin file baru
- Copy file
- Pindahin file
- Rename file
- Hapus file
- Hapus folder

Setelah selesai level ini, lo udah bisa kerja kayak admin Linux beneran. Serius.

---

## 3.1 Persiapan: Bikin "Lab" Latihan

Biar lo bisa praktik tanpa takut ngerusak file penting, ayo bikin folder khusus latihan dulu.

```bash
cd ~
mkdir latihan-linux
cd latihan-linux
```

(Tenang, perintah `mkdir` bakal kita bahas detail di bawah.)

Sekarang lo udah berada di folder `~/latihan-linux`. Semua latihan di level ini dilakukan di sini.

```bash
andi@laptop:~/latihan-linux$ pwd
/home/andi/latihan-linux
```

Mantap. Mari mulai.

---

## 3.2 `mkdir` — Bikin Folder

### Fungsi

`mkdir` singkatan dari **make directory**.

Fungsinya: **bikin folder baru**.

> 🏗️ Analogi: kayak bangun lemari baru di rumah lo.

### Cara Pakai

Format dasar:
```bash
mkdir [nama-folder]
```

### Contoh 1: Bikin Satu Folder

Sekarang lo di `~/latihan-linux`. Mari bikin folder `tugas`:

```bash
andi@laptop:~/latihan-linux$ mkdir tugas
```

Cek hasilnya:
```bash
andi@laptop:~/latihan-linux$ ls
tugas
```

Penjelasan output:
- Folder `tugas` muncul di list
- Kalau `mkdir` berhasil, dia gak ngasih output apa-apa. Diam = berhasil.

### Contoh 2: Bikin Beberapa Folder Sekaligus

Lo bisa bikin banyak folder dalam satu perintah, tinggal pisahin pakai spasi:

```bash
andi@laptop:~/latihan-linux$ mkdir foto musik video
andi@laptop:~/latihan-linux$ ls
foto  musik  tugas  video
```

Penjelasan:
- 3 folder baru (foto, musik, video) langsung dibikin
- Tampilannya alfabetis di `ls`

### Contoh 3: Bikin Folder Bertingkat dengan `-p`

Misal lo mau bikin struktur `proyek/website/css` sekaligus. Kalau pakai mkdir biasa:

```bash
andi@laptop:~/latihan-linux$ mkdir proyek/website/css
mkdir: cannot create directory 'proyek/website/css': No such file or directory
```

❌ Error. Karena folder `proyek` aja belum ada.

Solusinya: pakai flag `-p` (artinya **parents**, bikin parent folder juga kalau belum ada):

```bash
andi@laptop:~/latihan-linux$ mkdir -p proyek/website/css
andi@laptop:~/latihan-linux$ ls
foto  musik  proyek  tugas  video

andi@laptop:~/latihan-linux$ ls proyek
website

andi@laptop:~/latihan-linux$ ls proyek/website
css
```

✅ Sukses. `-p` ngebikin `proyek`, terus `website`, terus `css` sekaligus.

### Kasus Sederhana

Lo mau bikin struktur folder buat project skripsi:

```bash
andi@laptop:~/latihan-linux$ mkdir -p skripsi/bab1 skripsi/bab2 skripsi/bab3 skripsi/lampiran
andi@laptop:~/latihan-linux$ ls skripsi
bab1  bab2  bab3  lampiran
```

Sekali jalan, 4 folder langsung jadi.

---

## 3.3 `touch` — Bikin File Kosong

### Fungsi

`touch` aslinya buat update timestamp file. Tapi efek sampingnya: **kalau file-nya belum ada, dia bikin file baru kosong**.

Jadi pemula biasanya pakai `touch` buat **bikin file kosong**.

> 📄 Analogi: kayak nyiapin kertas kosong di atas meja, siap diisi tulisan.

### Cara Pakai

```bash
touch [nama-file]
```

### Contoh 1: Bikin Satu File

```bash
andi@laptop:~/latihan-linux$ touch catatan.txt
andi@laptop:~/latihan-linux$ ls
catatan.txt  foto  musik  proyek  skripsi  tugas  video
```

Penjelasan:
- File `catatan.txt` muncul di list
- Isinya kosong (0 byte)

Mau cek isinya kosong beneran? Pakai `cat`:

```bash
andi@laptop:~/latihan-linux$ cat catatan.txt
andi@laptop:~/latihan-linux$
```

Gak ada output = file kosong. Bener.

### Contoh 2: Bikin Beberapa File Sekaligus

```bash
andi@laptop:~/latihan-linux$ touch file1.txt file2.txt file3.txt
andi@laptop:~/latihan-linux$ ls
catatan.txt  file1.txt  file2.txt  file3.txt  foto  musik  proyek  skripsi  tugas  video
```

3 file langsung jadi.

### Contoh 3: Bikin File Dengan Berbagai Ekstensi

Linux gak peduli sama ekstensi file. Lo bebas mau ekstensi apapun:

```bash
touch index.html
touch style.css
touch script.js
touch data.json
touch readme.md
```

Semua bisa.

### Penting: Beda File dan Folder

Pemula sering bingung. Liat lagi `ls -l`:

```bash
andi@laptop:~/latihan-linux$ ls -l
total 24
-rw-r--r-- 1 andi andi    0 May  1 10:30 catatan.txt
drwxr-xr-x 2 andi andi 4096 May  1 10:25 foto
-rw-r--r-- 1 andi andi    0 May  1 10:32 file1.txt
drwxr-xr-x 2 andi andi 4096 May  1 10:25 musik
```

Perhatiin huruf paling kiri:
- `-` (strip) = **file**
- `d` = **directory** (folder)

`catatan.txt` itu file (diawali `-`).
`foto` itu folder (diawali `d`).

### Kasus Sederhana

Lo mau bikin file struktur project web:

```bash
andi@laptop:~/latihan-linux$ mkdir website
andi@laptop:~/latihan-linux$ cd website
andi@laptop:~/latihan-linux/website$ touch index.html style.css script.js
andi@laptop:~/latihan-linux/website$ ls
index.html  script.js  style.css
```

Project website kosongan udah siap.

```bash
andi@laptop:~/latihan-linux/website$ cd ..
```

Balik ke folder latihan-linux.

---

## 3.4 `ls` (Review Cepat)

`ls` udah dibahas di Level 2, di sini kita refresh aja sambil praktik.

```bash
andi@laptop:~/latihan-linux$ ls
catatan.txt  file1.txt  file2.txt  file3.txt  foto  musik  proyek  skripsi  tugas  video  website
```

```bash
andi@laptop:~/latihan-linux$ ls -l
total 32
-rw-r--r-- 1 andi andi    0 May  1 10:30 catatan.txt
-rw-r--r-- 1 andi andi    0 May  1 10:32 file1.txt
-rw-r--r-- 1 andi andi    0 May  1 10:32 file2.txt
-rw-r--r-- 1 andi andi    0 May  1 10:32 file3.txt
drwxr-xr-x 2 andi andi 4096 May  1 10:25 foto
drwxr-xr-x 2 andi andi 4096 May  1 10:25 musik
drwxr-xr-x 3 andi andi 4096 May  1 10:27 proyek
drwxr-xr-x 6 andi andi 4096 May  1 10:28 skripsi
drwxr-xr-x 2 andi andi 4096 May  1 10:25 tugas
drwxr-xr-x 2 andi andi 4096 May  1 10:25 video
drwxr-xr-x 2 andi andi 4096 May  1 10:35 website
```

Sekarang lo udah bisa baca tampilan `ls -l` ini:
- `-rw-r--r--` → file
- `drwxr-xr-x` → folder

---

## 3.5 `cd` (Review Cepat)

`cd` juga udah, kita refresh:

```bash
andi@laptop:~/latihan-linux$ cd skripsi
andi@laptop:~/latihan-linux/skripsi$ ls
bab1  bab2  bab3  lampiran

andi@laptop:~/latihan-linux/skripsi$ cd bab1
andi@laptop:~/latihan-linux/skripsi/bab1$ pwd
/home/andi/latihan-linux/skripsi/bab1

andi@laptop:~/latihan-linux/skripsi/bab1$ cd ../..
andi@laptop:~/latihan-linux$ pwd
/home/andi/latihan-linux
```

Mantap, lo udah lincah pindah-pindah folder.

---

## 3.6 `cp` — Copy File / Folder

### Fungsi

`cp` singkatan dari **copy**.

Fungsinya: **gandain file atau folder**.

> 🖨️ Analogi: kayak fotokopi dokumen. File aslinya tetap ada, tapi sekarang ada salinannya.

### Cara Pakai

Format dasar:
```bash
cp [sumber] [tujuan]
```

- **sumber** = file/folder yang mau di-copy
- **tujuan** = mau di-copy ke mana / dengan nama apa

### Contoh 1: Copy File ke Folder Lain

Lo punya `catatan.txt`. Mau di-copy ke folder `tugas`:

```bash
andi@laptop:~/latihan-linux$ cp catatan.txt tugas/
```

Cek hasilnya:
```bash
andi@laptop:~/latihan-linux$ ls tugas/
catatan.txt

andi@laptop:~/latihan-linux$ ls
catatan.txt  file1.txt  file2.txt  file3.txt  foto  musik  proyek  skripsi  tugas  video  website
```

Penjelasan:
- `catatan.txt` sekarang ada di 2 tempat: di `~/latihan-linux/` (asli) dan di `~/latihan-linux/tugas/` (salinan)
- File asli **tidak hilang**

### Contoh 2: Copy File dengan Ganti Nama

Lo bisa sekaligus rename pas copy:

```bash
andi@laptop:~/latihan-linux$ cp catatan.txt catatan-backup.txt
andi@laptop:~/latihan-linux$ ls
catatan-backup.txt  catatan.txt  file1.txt  file2.txt  file3.txt  ...
```

Sekarang ada 2 file: `catatan.txt` (asli) dan `catatan-backup.txt` (salinan).

### Contoh 3: Copy Beberapa File ke Satu Folder

```bash
andi@laptop:~/latihan-linux$ cp file1.txt file2.txt file3.txt tugas/
andi@laptop:~/latihan-linux$ ls tugas/
catatan.txt  file1.txt  file2.txt  file3.txt
```

Penjelasan:
- File terakhir di perintah = tujuan (yaitu `tugas/`)
- File-file sebelumnya = yang di-copy

### Contoh 4: Copy Folder (Pakai `-r`)

Pas copy folder, lo **wajib** pakai flag `-r` (artinya **recursive**, copy isi folder juga):

```bash
andi@laptop:~/latihan-linux$ cp -r skripsi skripsi-backup
andi@laptop:~/latihan-linux$ ls
catatan-backup.txt  catatan.txt  ...  skripsi  skripsi-backup  ...
```

Cek isi folder backup:
```bash
andi@laptop:~/latihan-linux$ ls skripsi-backup/
bab1  bab2  bab3  lampiran
```

✅ Persis sama kayak skripsi asli.

### Kalau Lupa `-r` Pas Copy Folder?

```bash
andi@laptop:~/latihan-linux$ cp skripsi skripsi-coba
cp: -r not specified; omitting directory 'skripsi'
```

Linux ngingetin lo: "Bro, ini folder, harus pakai -r."

### Tabel Cheat Sheet `cp`

| Perintah | Hasil |
|----------|-------|
| `cp file.txt folder/` | Copy file.txt ke dalam folder |
| `cp file.txt copy.txt` | Copy file.txt jadi copy.txt (ganti nama) |
| `cp file1 file2 folder/` | Copy 2 file ke folder |
| `cp -r folder1 folder2` | Copy folder1 jadi folder2 |
| `cp -r folder1/ tujuan/` | Copy folder1 ke dalam folder tujuan |

### Kasus Sederhana

Lo punya file `presentasi.pdf` di folder Documents, mau backup ke folder Backup:

```bash
cp ~/Documents/presentasi.pdf ~/Backup/presentasi-backup.pdf
```

Sekali jalan, file di-copy sekaligus dikasih nama yang lebih jelas.

---

## 3.7 `mv` — Pindah File / Rename

### Fungsi

`mv` singkatan dari **move**.

Punya 2 fungsi sekaligus:
1. **Pindahin** file/folder ke tempat lain
2. **Rename** (ganti nama) file/folder

> 📦 Analogi: kayak mindahin barang dari kamar ke dapur. Barangnya satu, cuma pindah tempat.

### Cara Pakai

Format dasar:
```bash
mv [sumber] [tujuan]
```

Bedanya sama `cp`: di `mv`, file asli **HILANG** dari tempat asal.

### Contoh 1: Pindahin File ke Folder Lain

Lo punya `catatan-backup.txt` di `~/latihan-linux`, mau pindahin ke folder `tugas`:

```bash
andi@laptop:~/latihan-linux$ mv catatan-backup.txt tugas/
```

Cek hasilnya:
```bash
andi@laptop:~/latihan-linux$ ls
catatan.txt  file1.txt  file2.txt  file3.txt  ...
# catatan-backup.txt udah gak ada di sini

andi@laptop:~/latihan-linux$ ls tugas/
catatan-backup.txt  catatan.txt  file1.txt  file2.txt  file3.txt
# catatan-backup.txt sekarang ada di sini
```

Penjelasan:
- File pindah dari folder atas ke folder `tugas`
- File asli di tempat awal **HILANG**. Beda banget sama `cp`.

### Contoh 2: Rename File

Untuk rename, "tujuan"-nya itu nama baru:

```bash
andi@laptop:~/latihan-linux$ mv catatan.txt notes.txt
andi@laptop:~/latihan-linux$ ls
file1.txt  file2.txt  file3.txt  ...  notes.txt
# catatan.txt jadi notes.txt
```

Sekarang `catatan.txt` udah berubah nama jadi `notes.txt`.

### Contoh 3: Rename Folder

Cara sama, gak perlu flag tambahan:

```bash
andi@laptop:~/latihan-linux$ mv tugas pekerjaan
andi@laptop:~/latihan-linux$ ls
file1.txt  file2.txt  file3.txt  foto  ...  pekerjaan  ...
# folder tugas berubah jadi pekerjaan
```

> 💡 Catatan: Beda sama `cp`, untuk pindah/rename folder pakai `mv` **gak butuh `-r`**. `mv` bawaan udah handle folder.

### Contoh 4: Pindah Sekaligus Rename

Lo bisa pindahin file ke folder lain SEKALIGUS ngubah namanya:

```bash
andi@laptop:~/latihan-linux$ mv notes.txt skripsi/notes-skripsi.txt
andi@laptop:~/latihan-linux$ ls skripsi/
bab1  bab2  bab3  lampiran  notes-skripsi.txt
```

Penjelasan:
- File `notes.txt` pindah ke folder `skripsi`
- Sekaligus berubah nama jadi `notes-skripsi.txt`

### Tabel Cheat Sheet `mv`

| Perintah | Hasil |
|----------|-------|
| `mv file.txt folder/` | Pindahin file.txt ke folder |
| `mv lama.txt baru.txt` | Rename lama.txt jadi baru.txt |
| `mv folder1 folder2` | Rename folder1 jadi folder2 (kalau folder2 belum ada) |
| `mv file.txt folder/baru.txt` | Pindahin sekaligus rename |

### Hati-hati: `mv` Itu Permanen

Bedanya sama `cp`:
- `cp` → file di 2 tempat (asli + salinan)
- `mv` → file pindah ke 1 tempat (asli hilang)

Jadi sebelum `mv`, pastiin lo bener-bener mau mindahin. Apalagi kalau folder isinya banyak.

### Kasus Sederhana

Lo download file `Document_(1).pdf` dari email. Namanya jelek, mau di-rename:

```bash
mv ~/Downloads/Document_\(1\).pdf ~/Documents/proposal-tender.pdf
```

(`\` itu buat escape karakter `(` yang aneh di nama file.)

Sekali jalan: dipindahin + di-rename.

---

## 3.8 `rm` — Hapus File

### Fungsi

`rm` singkatan dari **remove**.

Fungsinya: **hapus file**.

> 🗑️ Analogi: kayak ngerobek dokumen dan buang ke tempat sampah. Cuma di Linux, **gak ada Recycle Bin**. Sekali hapus, hilang selamanya.

> ⚠️ **PERINGATAN PENTING**: `rm` itu BERBAHAYA. File yang dihapus pakai `rm` **GAK BISA DIPULIHIN** lewat Recycle Bin/Trash. Hilang ya hilang. Selalu cek 2x sebelum eksekusi.

### Cara Pakai

```bash
rm [nama-file]
```

### Contoh 1: Hapus Satu File

Misal lo mau hapus `file1.txt`:

```bash
andi@laptop:~/latihan-linux$ ls
file1.txt  file2.txt  file3.txt  ...

andi@laptop:~/latihan-linux$ rm file1.txt

andi@laptop:~/latihan-linux$ ls
file2.txt  file3.txt  ...
# file1.txt udah hilang
```

Penjelasan:
- File `file1.txt` langsung hilang
- Gak ada konfirmasi "yakin?" — langsung eksekusi
- **Gak bisa di-undo**

### Contoh 2: Hapus Beberapa File Sekaligus

```bash
andi@laptop:~/latihan-linux$ rm file2.txt file3.txt
andi@laptop:~/latihan-linux$ ls
foto  musik  pekerjaan  ...
# file2.txt dan file3.txt hilang
```

### Contoh 3: Hapus Pakai Konfirmasi (Lebih Aman)

Pakai flag `-i` (interactive). Linux bakal nanya konfirmasi tiap mau hapus:

```bash
andi@laptop:~/latihan-linux$ touch test.txt
andi@laptop:~/latihan-linux$ rm -i test.txt
rm: remove regular file 'test.txt'? y
```

Ketik `y` (yes) buat lanjut, `n` (no) buat batal.

> 💡 Buat pemula, biasain pakai `rm -i` aja. Lebih aman.

### Contoh 4: Hapus Pakai Wildcard `*`

`*` artinya "semua". Hati-hati banget pakai ini.

Misal lo mau hapus semua file `.txt`:

```bash
andi@laptop:~/latihan-linux$ touch a.txt b.txt c.txt
andi@laptop:~/latihan-linux$ ls
a.txt  b.txt  c.txt  ...

andi@laptop:~/latihan-linux$ rm *.txt
andi@laptop:~/latihan-linux$ ls
foto  musik  pekerjaan  ...
# semua file .txt hilang
```

Penjelasan:
- `*.txt` artinya "semua file yang berakhiran .txt"
- 3 file (`a.txt`, `b.txt`, `c.txt`) dihapus sekaligus

### Kasus Sederhana

Lo iseng download banyak file iklan dari email, mau hapus semua yang ekstensi `.tmp`:

```bash
rm *.tmp
```

3 detik, beres.

---

## 3.9 `rm -r` — Hapus Folder

### Fungsi

`rm` defaultnya cuma bisa hapus file, **gak bisa hapus folder**. Buat hapus folder, perlu flag `-r` (**recursive**, hapus isi folder juga).

> 🏚️ Analogi: kayak ngerobohin lemari beserta semua isinya.

### Cara Pakai

```bash
rm -r [nama-folder]
```

### Contoh 1: Hapus Folder Kosong

```bash
andi@laptop:~/latihan-linux$ mkdir folder-kosong
andi@laptop:~/latihan-linux$ rm -r folder-kosong
andi@laptop:~/latihan-linux$ ls
# folder-kosong udah ilang
```

Untuk folder kosong, lo juga bisa pakai `rmdir` (cuma bisa hapus folder yang isinya kosong).

### Contoh 2: Hapus Folder yang Ada Isinya

```bash
andi@laptop:~/latihan-linux$ ls skripsi-backup/
bab1  bab2  bab3  lampiran

andi@laptop:~/latihan-linux$ rm -r skripsi-backup
andi@laptop:~/latihan-linux$ ls | grep skripsi
skripsi
# skripsi-backup udah ilang BESERTA SEMUA ISINYA
```

Penjelasan:
- Folder `skripsi-backup` dihapus
- Semua subfolder dan file di dalamnya juga ikut hilang
- **Gak ada Recycle Bin**

### Contoh 3: Hapus dengan Konfirmasi

Pakai `-ri` (recursive + interactive):

```bash
andi@laptop:~/latihan-linux$ rm -ri pekerjaan
rm: descend into directory 'pekerjaan'? y
rm: remove regular empty file 'pekerjaan/catatan.txt'? y
rm: remove regular empty file 'pekerjaan/file1.txt'? y
rm: remove regular empty file 'pekerjaan/file2.txt'? y
rm: remove regular empty file 'pekerjaan/file3.txt'? n
rm: remove directory 'pekerjaan'? n
```

Linux nanya konfirmasi tiap file. Aman banget, tapi ribet kalau filenya banyak.

### ⚠️ DANGER ZONE: `rm -rf /`

JANGAN PERNAH ngetik perintah ini:

```bash
rm -rf /
```

Itu artinya: **hapus semua isi sistem dari root, paksa, gak nanya-nanya**. Sistem lo bakal rusak total.

- `-r` = recursive
- `-f` = force (gak nanya konfirmasi, lanjut walau ada error)
- `/` = root (paling atas)

Banyak meme di internet soal ini. Tujuannya buat ngerusak sistem orang. Jangan pernah lo coba. Bahkan jangan iseng-iseng coba di VM.

### Best Practice Sebelum `rm -r`

Sebelum eksekusi `rm -r`, **selalu** lakukan ini:

1. Pakai `pwd` buat mastiin lo lagi di mana
2. Pakai `ls` buat mastiin folder yang mau dihapus emang yang lo maksud
3. Baru jalanin `rm -r`

Contoh aman:
```bash
andi@laptop:~/latihan-linux$ pwd
/home/andi/latihan-linux

andi@laptop:~/latihan-linux$ ls
foto  musik  proyek  skripsi  video  website

andi@laptop:~/latihan-linux$ ls foto
# (kosong)

andi@laptop:~/latihan-linux$ rm -r foto
# Aman, foto kosongan
```

### Kasus Sederhana

Lo nyoba install library Node.js di project, ternyata salah. Folder `node_modules` udah kebentuk dan isinya ribuan file. Mau hapus:

```bash
cd ~/projects/website
rm -r node_modules
```

3 detik, beres.

---

## 3.10 Latihan Komprehensif

Sekarang waktunya lo coba semua perintah yang udah dipelajari dalam satu skenario.

**Skenario**: Lo dapat tugas bikin struktur folder buat kelas pemrograman. Strukturnya:

```
kelas-pemrograman/
├── tugas-1/
│   ├── soal.txt
│   └── jawaban.txt
├── tugas-2/
│   └── soal.txt
└── catatan.md
```

### Langkah-Langkah:

```bash
# 1. Pulang ke home dulu
cd ~

# 2. Bikin folder utama
mkdir kelas-pemrograman

# 3. Masuk ke folder itu
cd kelas-pemrograman

# 4. Bikin folder tugas-1 dan tugas-2
mkdir tugas-1 tugas-2

# 5. Bikin file di tugas-1
touch tugas-1/soal.txt tugas-1/jawaban.txt

# 6. Bikin file di tugas-2
touch tugas-2/soal.txt

# 7. Bikin catatan.md di folder utama
touch catatan.md

# 8. Cek hasilnya
ls -R
```

Output `ls -R` (recursive, nampilin isi folder dan subfoldernya):

```
.:
catatan.md  tugas-1  tugas-2

./tugas-1:
jawaban.txt  soal.txt

./tugas-2:
soal.txt
```

✅ Struktur sesuai!

### Latihan Tambahan

Coba sendiri tanpa lihat panduan:

1. **Copy** file `soal.txt` dari `tugas-1` ke `tugas-2` dengan nama baru `soal-referensi.txt`
2. **Pindahin** file `catatan.md` ke dalam folder `tugas-1`
3. **Rename** folder `tugas-2` jadi `tugas-akhir`
4. **Hapus** file `jawaban.txt` di folder `tugas-1`
5. **Hapus** seluruh folder `kelas-pemrograman` (setelah selesai latihan)

Jawaban:
```bash
cp tugas-1/soal.txt tugas-2/soal-referensi.txt
mv catatan.md tugas-1/
mv tugas-2 tugas-akhir
rm tugas-1/jawaban.txt
cd ~
rm -r kelas-pemrograman
```

---

## 📌 Rangkuman Level 3

| Perintah | Fungsi | Contoh |
|----------|--------|--------|
| `mkdir nama` | Bikin folder | `mkdir tugas` |
| `mkdir -p a/b/c` | Bikin folder bertingkat | `mkdir -p proyek/src/css` |
| `touch nama` | Bikin file kosong | `touch index.html` |
| `cp a b` | Copy file | `cp file.txt copy.txt` |
| `cp -r a b` | Copy folder | `cp -r folder1 folder2` |
| `mv a b` | Pindah / rename file/folder | `mv lama.txt baru.txt` |
| `rm file` | Hapus file | `rm catatan.txt` |
| `rm -r folder` | Hapus folder beserta isinya | `rm -r project-lama` |
| `rm -i file` | Hapus dengan konfirmasi (aman) | `rm -i penting.txt` |

### Aturan Emas:

1. **Sebelum hapus, cek dulu** dengan `pwd` dan `ls`.
2. **Pakai Tab auto-complete** biar gak typo.
3. **Pakai `-i`** kalau lo ragu.
4. **JANGAN PERNAH** jalanin `rm -rf /`.
5. `cp` = file tetap ada di asal. `mv` = file pindah dari asal.

---

## ✅ Checklist Sebelum Lanjut

- [ ] Bisa bikin folder dengan `mkdir` (termasuk yang bertingkat pakai `-p`)
- [ ] Bisa bikin file dengan `touch`
- [ ] Bisa copy file dan folder dengan `cp` dan `cp -r`
- [ ] Bisa pindah & rename pakai `mv`
- [ ] Bisa hapus file dengan `rm` dan folder dengan `rm -r`
- [ ] Paham bahwa `rm` itu PERMANEN (gak ada Recycle Bin)

Kalau udah lancar semua, lanjut ke **[Level 4 — Permission Dasar](../04-permission/README.md)**.

Di level berikutnya kita bahas: kenapa kadang lo gak boleh akses file tertentu, dan gimana caranya ngatur "siapa boleh ngapain" sama file lo. 🔒
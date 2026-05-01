# Level 2 — Terminal Dasar

Oke, di level sebelumnya lo udah kenalan sama Linux dan terminal. Sekarang waktunya **praktik beneran**.

Di level ini lo bakal belajar 3 perintah paling dasar yang **wajib hafal seumur hidup**:

- `pwd` — buat tau lo lagi di mana
- `ls` — buat lihat isi folder
- `cd` — buat pindah folder

Tapi sebelum itu, kita harus paham dulu konsep **directory** (folder) di Linux. Tanpa paham ini, lo bakal bingung total.

---

## 2.1 Konsep Directory di Linux

### Apa Itu Directory?

**Directory** = folder. Udah, gitu doang.

Di Windows lo nyebutnya "folder", di Linux nyebutnya "directory". Tapi maksudnya sama: **wadah buat nyimpen file atau folder lain**.

> 🗂️ Analogi: Folder = lemari. File = dokumen yang ada di dalam lemari.

### Struktur Folder di Linux Itu Beda Sama Windows

Nah, ini penting banget dan sering bikin bingung pemula.

**Di Windows:**
```
C:\Users\Andi\Documents
D:\Game\GTA
E:\Music
```

Setiap drive (C, D, E) terpisah.

**Di Linux:**
Semua folder dimulai dari **satu titik** yaitu `/` (dibaca "root").

```
/
├── home/
│   └── andi/
│       ├── Documents/
│       └── Music/
├── etc/
├── var/
└── usr/
```

Gak ada drive C, D, E. Semuanya nyatu di bawah `/`.

> 🌳 Analoginya kayak pohon. `/` itu akar pohonnya. Semua folder lain itu cabang-cabangnya.

### Folder-folder Penting yang Wajib Lo Tau

Lo gak perlu hafal semua, tapi minimal kenalan:

| Folder | Isinya |
|--------|--------|
| `/` | Root. Akar dari semuanya. |
| `/home` | Tempat folder user. Kalau username lo `andi`, folder lo di `/home/andi`. |
| `/etc` | Tempat file konfigurasi sistem. |
| `/var` | Tempat data yang sering berubah (log, cache). |
| `/usr` | Tempat program-program yang udah keinstall. |
| `/tmp` | Tempat file sementara. |

### Home Directory — Rumah Lo

Folder `/home/[username]` ini disebut **home directory**. Ini "rumah" lo. Di sini lo nyimpen semua kerjaan, dokumen, dll.

Linux punya **simbol pintas** buat home directory yaitu **`~`** (tilde).

Jadi:
- Kalau username lo `andi`, maka `~` = `/home/andi`
- Kalau username lo `budi`, maka `~` = `/home/budi`

Praktis kan? Daripada ngetik `/home/andi/Documents`, cukup ketik `~/Documents`.

### Path Absolut vs Path Relatif

Ini konsep penting yang harus lo paham sekarang.

**Path Absolut** = alamat lengkap dari root `/`.
- Contoh: `/home/andi/Documents/skripsi.pdf`
- Selalu mulai dari `/`

**Path Relatif** = alamat dari posisi lo sekarang.
- Contoh: kalau lo lagi di `/home/andi`, lo cukup tulis `Documents/skripsi.pdf`
- Gak perlu mulai dari `/`

> 📍 Analogi: Kalau ada yang nanya alamat rumah lo:
> - **Absolut** = "Jalan Mawar No. 5, RT 03, Depok, Jawa Barat" (lengkap dari awal)
> - **Relatif** = "Belok kiri 100 meter dari sini" (tergantung posisi lo sekarang)

---

## 2.2 Perintah `pwd` — Lo Lagi di Mana?

### Fungsi

`pwd` singkatan dari **Print Working Directory**.

Fungsinya: **nampilin posisi folder lo sekarang**.

> 🧭 Analogi: kayak GPS yang nunjukin "lo lagi di mana sekarang".

### Cara Pakai

Cukup ketik `pwd` lalu tekan Enter.

```bash
pwd
```

### Contoh

Misal lo baru buka terminal:

```bash
andi@laptop:~$ pwd
/home/andi
```

Penjelasan output:
- `/home/andi` → ini posisi lo sekarang
- Tanda `~` di prompt itu sebenarnya = `/home/andi`. Cuma ditulis pendek aja.

Misal lo udah pindah ke folder Documents:

```bash
andi@laptop:~/Documents$ pwd
/home/andi/Documents
```

### Kapan Pakai `pwd`?

- Pas lo bingung lagi di folder mana
- Pas mau copy alamat folder buat dipakai di tempat lain
- Buat mastiin sebelum ngapus file (jangan sampai ngapus di folder yang salah!)

### Kasus Sederhana

Lo lagi nge-explore folder, udah pindah ke sana ke mari, terus lupa lo lagi di mana. Tinggal ketik `pwd`, beres.

```bash
andi@laptop:~/projects/website/src/components$ pwd
/home/andi/projects/website/src/components
```

Oh, ternyata lo udah masuk ke folder components. Sekarang tau deh.

---

## 2.3 Perintah `ls` — Lihat Isi Folder

### Fungsi

`ls` singkatan dari **list**.

Fungsinya: **nampilin isi folder** (file dan folder apa aja yang ada di dalam).

> 👀 Analogi: kayak buka lemari buat lihat ada apa aja di dalamnya.

### Cara Pakai

Paling simpel, ketik `ls` aja:

```bash
ls
```

### Contoh

Misal lo lagi di home directory:

```bash
andi@laptop:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Videos
```

Penjelasan output:
- Itu daftar folder yang ada di home directory lo
- Folder dan file ditampilin polos, gak ada keterangan apa-apa

### Variasi `ls` yang Wajib Hafal

`ls` punya banyak "modifikasi" yang disebut **flag** atau **opsi**. Ditandai dengan `-`.

#### `ls -l` → Tampilin Detail

```bash
andi@laptop:~$ ls -l
total 28
drwxr-xr-x 2 andi andi 4096 May  1 10:00 Desktop
drwxr-xr-x 2 andi andi 4096 May  1 10:00 Documents
drwxr-xr-x 2 andi andi 4096 May  1 10:00 Downloads
-rw-r--r-- 1 andi andi  220 Apr 30 09:00 catatan.txt
```

Penjelasan output (kiri ke kanan):
- `drwxr-xr-x` → permission (nanti dibahas di Level 4). Yang penting sekarang: kalau diawali `d`, itu folder. Kalau diawali `-`, itu file.
- `2` → jumlah link (skip dulu, gak penting buat sekarang)
- `andi andi` → owner dan group (skip juga)
- `4096` → ukuran (dalam byte)
- `May 1 10:00` → tanggal terakhir diubah
- `Desktop` → nama folder/file

#### `ls -a` → Tampilin Semua Termasuk yang Tersembunyi

Di Linux, file/folder yang **diawali titik (.)** itu **tersembunyi**. Defaultnya gak muncul pas lo `ls`.

```bash
andi@laptop:~$ ls -a
.  ..  .bashrc  .config  Desktop  Documents  Downloads
```

Penjelasan output:
- `.` → folder ini sendiri
- `..` → folder parent (di atasnya)
- `.bashrc`, `.config` → file/folder tersembunyi
- Sisanya = file/folder biasa

#### `ls -la` → Gabungan Detail + Tersembunyi

Ini paling sering dipakai. Kombinasi `-l` dan `-a`:

```bash
andi@laptop:~$ ls -la
total 36
drwxr-xr-x 5 andi andi 4096 May  1 10:00 .
drwxr-xr-x 3 root root 4096 Apr 30 08:00 ..
-rw-r--r-- 1 andi andi  220 Apr 30 09:00 .bashrc
drwxr-xr-x 2 andi andi 4096 May  1 10:00 Documents
```

### Kasus Sederhana

Lo baru download file, mau cek apakah filenya udah masuk ke folder Downloads.

```bash
andi@laptop:~$ cd Downloads
andi@laptop:~/Downloads$ ls
materi-linux.pdf  foto-liburan.jpg
```

Yes, udah ada. Aman.

---

## 2.4 Perintah `cd` — Pindah Folder

### Fungsi

`cd` singkatan dari **Change Directory**.

Fungsinya: **pindah ke folder lain**.

> 🚶 Analogi: kayak lo jalan dari ruang tamu ke kamar tidur. Posisi lo berubah.

### Cara Pakai

Format umumnya:
```bash
cd [nama-folder]
```

### Contoh-contoh

#### Pindah ke Folder yang Ada di Dalam Folder Sekarang

Misal lo lagi di `/home/andi`, mau masuk ke `Documents`:

```bash
andi@laptop:~$ ls
Desktop  Documents  Downloads

andi@laptop:~$ cd Documents

andi@laptop:~/Documents$ pwd
/home/andi/Documents
```

Penjelasan:
- Tadi lo di `~` (yaitu `/home/andi`)
- Setelah `cd Documents`, lo pindah ke `/home/andi/Documents`
- Prompt-nya berubah dari `~$` jadi `~/Documents$`

#### Balik ke Folder Sebelumnya (Folder Atas)

Pakai `..` (dua titik):

```bash
andi@laptop:~/Documents$ cd ..

andi@laptop:~$ pwd
/home/andi
```

Penjelasan:
- `..` artinya "folder parent" (folder yang nampung folder ini)
- Jadi dari `/home/andi/Documents`, kita balik ke `/home/andi`

#### Pulang ke Home Directory

Ada beberapa cara, semuanya hasilnya sama:

```bash
cd ~
cd
cd /home/andi
```

Yang paling praktis: cukup `cd` aja tanpa argumen apa-apa. Otomatis pulang ke home.

```bash
andi@laptop:/etc/network$ cd

andi@laptop:~$ pwd
/home/andi
```

#### Pindah Pakai Path Absolut

Lo bisa pindah ke folder mana aja langsung, asal lo tau path-nya:

```bash
andi@laptop:~$ cd /etc

andi@laptop:/etc$ pwd
/etc
```

#### Balik ke Folder Sebelumnya yang Tadi

Pakai `cd -`:

```bash
andi@laptop:~$ cd /etc

andi@laptop:/etc$ cd -
/home/andi

andi@laptop:~$
```

Penjelasan:
- `cd -` artinya "balik ke folder yang tadi gua kunjungi"
- Berguna pas lo bolak-balik antara 2 folder

### Tabel Cheat Sheet `cd`

| Perintah | Hasil |
|----------|-------|
| `cd Documents` | Masuk ke folder Documents (dari posisi sekarang) |
| `cd ..` | Naik 1 level ke folder atasnya |
| `cd ../..` | Naik 2 level |
| `cd ~` atau `cd` | Pulang ke home directory |
| `cd /` | Pindah ke root (paling atas) |
| `cd -` | Balik ke folder sebelumnya |
| `cd /path/lengkap` | Pindah ke path absolut |

### Kasus Sederhana

Lo mau buka file skripsi di `/home/andi/Documents/Kuliah/Skripsi`:

```bash
andi@laptop:~$ pwd
/home/andi

andi@laptop:~$ cd Documents
andi@laptop:~/Documents$ cd Kuliah
andi@laptop:~/Documents/Kuliah$ cd Skripsi
andi@laptop:~/Documents/Kuliah/Skripsi$ ls
bab1.docx  bab2.docx  bab3.docx
```

Atau langsung sekali jalan pakai path:

```bash
andi@laptop:~$ cd Documents/Kuliah/Skripsi
andi@laptop:~/Documents/Kuliah/Skripsi$ ls
bab1.docx  bab2.docx  bab3.docx
```

Hasilnya sama. Cara kedua lebih cepat.

---

## 2.5 Tips Praktis

### Tab Auto-Complete (PENTING!)

Ini fitur penyelamat hidup. Pas lagi ngetik nama file/folder, **tekan Tab**, terminal otomatis nyelesain namanya.

Contoh:
- Lo punya folder `Documents`
- Ketik `cd Doc`, terus tekan **Tab**
- Otomatis jadi `cd Documents/`

Kalau ada beberapa pilihan yang mirip (misal ada `Documents` dan `Downloads`), tekan Tab 2x buat lihat semua opsi.

> 💡 Pakai Tab terus. Hemat waktu dan hindari typo.

### Panah Atas / Bawah

Tekan **panah atas (↑)** buat ngulang perintah yang baru aja lo ketik. Berguna banget kalau salah ketik dan mau perbaiki.

### Clear Layar

Kalau layar terminal udah penuh dan lo mau bersihin:

```bash
clear
```

Atau tekan **Ctrl + L**.

---

## 📌 Rangkuman Level 2

- **Directory** = folder. Linux pakai struktur pohon dimulai dari `/`.
- **Home directory** = rumah lo, disingkat `~`.
- **`pwd`** = lihat posisi sekarang.
- **`ls`** = lihat isi folder. Variasi: `ls -l`, `ls -a`, `ls -la`.
- **`cd`** = pindah folder. Trick: `cd ..` (naik), `cd ~` atau `cd` (pulang), `cd -` (balik).
- **Tab** = auto-complete. Wajib dipakai.

---

## ✅ Latihan Mandiri

Coba praktik ini di terminal lo:

1. Buka terminal, ketik `pwd`. Catat posisi lo.
2. Ketik `ls` buat lihat isi home directory.
3. Pindah ke `Documents` pakai `cd Documents`.
4. Cek lagi posisi lo dengan `pwd`.
5. Lihat isi Documents dengan `ls`.
6. Balik ke folder atasnya dengan `cd ..`.
7. Pulang ke home dengan `cd` aja.
8. Coba `ls -la` di home, lihat ada banyak file tersembunyi (.bashrc, .config, dll).

Kalau semua langkah di atas berhasil tanpa bingung, lo udah siap lanjut ke **[Level 3 — Manajemen File & Folder](../03-manajemen-file-folder/README.md)**.

Di level berikutnya, kita gak cuma lihat-lihat doang, tapi mulai **bikin, mindahin, dan ngapus** file/folder. Saatnya jadi tukang beneran. 🛠️
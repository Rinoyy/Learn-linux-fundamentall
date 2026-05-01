# Level 4 — Permission Dasar

Pernah ngalamin pas lo coba ngapus file atau jalanin script, terus muncul error kayak gini?

```
Permission denied
```

Itu artinya lo gak punya **izin** buat ngelakuin sesuatu. Di Linux, setiap file dan folder punya **permission** (izin) yang nentuin **siapa boleh ngapain**.

Di level ini kita bakal kupas tuntas konsep permission.

---

## 4.1 Kenapa Linux Pakai Permission?

### Bayangin Skenario

Lo punya laptop bareng adik. Lo bikin file `tabungan-rahasia.txt`. Lo gak mau adik lo:
- Baca isinya
- Ngubah isinya
- Hapus filenya

Tapi lo sendiri harus tetap bisa ngapain aja sama file itu.

Nah, itulah gunanya permission. Linux ngasih lo kontrol penuh: **siapa** boleh **ngapain** sama file lo.

### Linux Itu Multi-User

Beda sama Windows yang biasanya cuma 1 user, Linux dari awal didesain buat banyak user. Satu komputer bisa dipakai banyak orang sekaligus, dan tiap user punya:
- Folder home sendiri
- File-file pribadi
- Permission masing-masing

Makanya konsep permission ini dasar banget di Linux.

---

## 4.2 Konsep Read, Write, Execute

Permission di Linux ada **3 jenis**:

### 1. Read (r) — Boleh Baca

- Buat **file**: bisa lihat isinya (pakai `cat`, buka di editor, dll)
- Buat **folder**: bisa lihat daftar isinya (pakai `ls`)

> 📖 Analogi: kayak baca buku. Lo cuma boleh lihat isinya, gak boleh nulis.

### 2. Write (w) — Boleh Edit/Ubah

- Buat **file**: bisa edit isinya, simpan perubahan
- Buat **folder**: bisa bikin/hapus/rename file di dalamnya

> ✍️ Analogi: kayak pegang spidol. Lo bisa nulis, hapus, ubah.

### 3. Execute (x) — Boleh Jalanin

- Buat **file**: bisa dijalanin sebagai program/script
- Buat **folder**: bisa **masuk** ke folder itu pakai `cd`

> ⚙️ Analogi: kayak tombol "ON" mesin. Lo bisa nyalain mesinnya.

### Tabel Ringkas

| Permission | Singkatan | File | Folder |
|------------|-----------|------|--------|
| Read | `r` | Bisa baca isi | Bisa lihat daftar isi |
| Write | `w` | Bisa edit | Bisa bikin/hapus file |
| Execute | `x` | Bisa dijalanin | Bisa `cd` masuk |

---

## 4.3 Tiga Kelompok Pengguna

Permission gak cuma soal "boleh apa", tapi juga "boleh siapa". Linux bagi pengguna jadi 3 kelompok:

### 1. Owner (User) — `u`

Pemilik file. Biasanya orang yang bikin file itu pertama kali.

### 2. Group — `g`

Grup yang punya file. Di Linux, tiap user bisa masuk ke beberapa grup. Grup ini bisa diatur biar 1 file bisa diakses banyak user yang segrup.

### 3. Others — `o`

Semua orang lain di sistem yang bukan owner dan bukan anggota group.

> 🏠 Analogi: rumah kost.
> - **Owner** = lo sendiri (penghuni kamar)
> - **Group** = teman sekontrakan
> - **Others** = orang luar / tamu

---

## 4.4 Membaca Permission di `ls -l`

Sekarang waktunya kita baca tampilan permission. Coba `ls -l`:

```bash
andi@laptop:~$ ls -l
-rw-r--r-- 1 andi andi  220 Apr 30 09:00 catatan.txt
drwxr-xr-x 2 andi andi 4096 May  1 10:00 Documents
-rwxr-xr-x 1 andi andi  150 May  1 11:30 script.sh
```

Fokus ke kolom paling kiri. Misalnya `-rw-r--r--`. Kita bedah:

```
- rw- r-- r--
│ │   │   │
│ │   │   └── permission untuk OTHERS (orang lain)
│ │   └────── permission untuk GROUP
│ └────────── permission untuk OWNER (user)
└──────────── tipe (- = file, d = folder, l = link)
```

Setiap kelompok 3 huruf, urutannya **selalu** `r-w-x` (read, write, execute).
- Kalau ada huruf, berarti boleh.
- Kalau ada strip `-`, berarti gak boleh.

### Contoh Pembacaan

#### Contoh 1: `-rw-r--r--`

```
- | rw- | r-- | r--
File | Owner: read+write | Group: read | Others: read
```

Artinya:
- Ini **file** (diawali `-`)
- Owner: bisa **read & write**, tapi gak bisa execute
- Group: cuma bisa **read**
- Others: cuma bisa **read**

Ini permission default kalau lo bikin file biasa.

#### Contoh 2: `drwxr-xr-x`

```
d | rwx | r-x | r-x
Folder | Owner: read+write+execute | Group: read+execute | Others: read+execute
```

Artinya:
- Ini **folder** (diawali `d`)
- Owner: bisa baca isi, ngubah isi, dan masuk (cd)
- Group: bisa baca isi dan masuk, tapi gak bisa ngubah
- Others: sama kayak group

Ini permission default folder.

#### Contoh 3: `-rwxr-xr-x`

```
- | rwx | r-x | r-x
File | Owner: full | Group: read+execute | Others: read+execute
```

Artinya:
- Ini **file**
- Owner: bisa baca, edit, dan **jalanin** filenya
- Group & Others: bisa baca dan jalanin, tapi gak bisa edit

Ini biasa buat **script** atau program executable.

#### Contoh 4: `----------`

Semua strip semua. Artinya **gak ada yang boleh ngapain**. Bahkan owner sendiri gak bisa apa-apa. (Owner masih bisa ngubah permission-nya sih, tapi itu beda urusan.)

---

## 4.5 `chmod` — Ngatur Permission

### Fungsi

`chmod` singkatan dari **change mode**.

Fungsinya: **ngubah permission** file atau folder.

> 🔧 Analogi: kayak ngatur "siapa boleh masuk ke rumah lo dan ngapain". Lo yang punya kontrol.

### 2 Cara Pakai `chmod`

Ada 2 cara pakai chmod:
1. **Cara simbolik** (pakai huruf — lebih ramah pemula)
2. **Cara numerik** (pakai angka — lebih cepat, dipakai pro)

Kita bahas dua-duanya.

---

### 4.5.1 Cara Simbolik

Format:
```bash
chmod [siapa][operasi][permission] [file]
```

#### Singkatan "Siapa":
- `u` = user (owner)
- `g` = group
- `o` = others
- `a` = all (semua)

#### Operasi:
- `+` = tambah permission
- `-` = cabut permission
- `=` = set permission persis (timpa yang ada)

#### Permission:
- `r` = read
- `w` = write
- `x` = execute

### Contoh-contoh Cara Simbolik

#### Contoh 1: Kasih Permission Execute ke Owner

Lo bikin script `hello.sh`:

```bash
andi@laptop:~$ touch hello.sh
andi@laptop:~$ ls -l hello.sh
-rw-r--r-- 1 andi andi 0 May  1 12:00 hello.sh
```

Default-nya owner cuma `rw-`. Mau dikasih `x` biar bisa dijalanin:

```bash
andi@laptop:~$ chmod u+x hello.sh
andi@laptop:~$ ls -l hello.sh
-rwxr--r-- 1 andi andi 0 May  1 12:00 hello.sh
```

Penjelasan:
- `u+x` = "user, tambahin x"
- Sekarang owner punya `rwx` (full)
- Group dan others gak berubah

#### Contoh 2: Cabut Permission Read dari Others

Lo punya file rahasia, gak mau orang lain bisa baca:

```bash
andi@laptop:~$ chmod o-r tabungan.txt
andi@laptop:~$ ls -l tabungan.txt
-rw-r----- 1 andi andi 0 May  1 12:00 tabungan.txt
```

Penjelasan:
- `o-r` = "others, cabut r"
- Others yang tadinya `r--`, sekarang `---`

#### Contoh 3: Kasih Permission Execute ke Semua

```bash
andi@laptop:~$ chmod a+x script.sh
andi@laptop:~$ ls -l script.sh
-rwxr-xr-x 1 andi andi 0 May  1 12:00 script.sh
```

Penjelasan:
- `a+x` = "all, tambah x"
- Sekarang owner, group, others sama-sama punya x

#### Contoh 4: Set Permission Persis (Timpa)

Mau set owner `rwx`, group `rx`, others kosong? Pakai `=`:

```bash
andi@laptop:~$ chmod u=rwx,g=rx,o= file.sh
andi@laptop:~$ ls -l file.sh
-rwxr-x--- 1 andi andi 0 May  1 12:00 file.sh
```

Penjelasan:
- `u=rwx` = owner persis rwx
- `g=rx` = group persis rx
- `o=` = others kosong (tanpa permission)

---

### 4.5.2 Cara Numerik (Octal)

Cara ini lebih ringkas. Pakai angka 0-7.

#### Konversinya:

| Angka | Permission | Cara Hitung |
|-------|------------|-------------|
| 0 | `---` | gak ada |
| 1 | `--x` | x doang |
| 2 | `-w-` | w doang |
| 3 | `-wx` | w + x |
| 4 | `r--` | r doang |
| 5 | `r-x` | r + x |
| 6 | `rw-` | r + w |
| 7 | `rwx` | semua |

#### Cara Mengingatnya

Anggap aja:
- r = 4
- w = 2
- x = 1

Tinggal dijumlahin:
- `rwx` = 4+2+1 = **7**
- `rw-` = 4+2 = **6**
- `r-x` = 4+1 = **5**
- `r--` = 4

#### Format Pakai Numerik

`chmod` numerik butuh **3 angka** (untuk owner, group, others).

```bash
chmod [owner][group][others] file
```

### Contoh Cara Numerik

#### Contoh 1: `chmod 755 script.sh`

Artinya:
- Owner = 7 = `rwx`
- Group = 5 = `r-x`
- Others = 5 = `r-x`

Hasilnya: `-rwxr-xr-x`

```bash
andi@laptop:~$ chmod 755 script.sh
andi@laptop:~$ ls -l script.sh
-rwxr-xr-x 1 andi andi 0 May  1 12:00 script.sh
```

Ini permission paling umum buat script atau program.

#### Contoh 2: `chmod 644 file.txt`

Artinya:
- Owner = 6 = `rw-`
- Group = 4 = `r--`
- Others = 4 = `r--`

Hasilnya: `-rw-r--r--`

```bash
andi@laptop:~$ chmod 644 catatan.txt
andi@laptop:~$ ls -l catatan.txt
-rw-r--r-- 1 andi andi 0 May  1 12:00 catatan.txt
```

Ini permission paling umum buat file teks/dokumen.

#### Contoh 3: `chmod 700 rahasia.txt`

Artinya:
- Owner = 7 = `rwx`
- Group = 0 = `---`
- Others = 0 = `---`

Hasilnya: `-rwx------`

```bash
andi@laptop:~$ chmod 700 rahasia.txt
andi@laptop:~$ ls -l rahasia.txt
-rwx------ 1 andi andi 0 May  1 12:00 rahasia.txt
```

Cuma owner yang bisa apa-apa. Yang lain ZERO. Cocok buat file pribadi.

---

## 4.6 Permission Standar yang Sering Dipakai

Buat pemula, lo gak perlu hafal semua kombinasi. Cukup hafal yang sering dipakai:

| Numerik | Simbolik | Kegunaan |
|---------|----------|----------|
| `644` | `rw-r--r--` | File biasa (dokumen, teks) |
| `755` | `rwxr-xr-x` | Script, program, folder |
| `600` | `rw-------` | File pribadi (cuma owner) |
| `700` | `rwx------` | Folder/script pribadi |
| `777` | `rwxrwxrwx` | ⚠️ Semua bisa apa aja (BAHAYA, jangan dipakai!) |

> ⚠️ **Hindari `chmod 777`**! Ini ngasih semua orang akses penuh. Pemula sering pakai ini buat "fix" error padahal sebenernya ngebuka celah keamanan. Kalau ada error permission, cari root cause-nya, jangan langsung 777.

---

## 4.7 `chmod -R` — Permission Recursive

Kalau lo mau ngubah permission **satu folder beserta semua isinya**, pakai `-R` (recursive):

```bash
andi@laptop:~$ chmod -R 755 proyek/
```

Penjelasan:
- Folder `proyek` dan **semua file/subfolder di dalamnya** di-set ke 755

> 💡 Hati-hati pakai `-R`. Kalau salah, semua permission di folder bisa berantakan. Mendingan cek dulu pakai `ls -R` sebelum jalanin.

---

## 4.8 Kasus-kasus Sederhana

### Kasus 1: Bikin Script Bisa Dijalanin

Lo bikin file `backup.sh` yang isinya perintah backup. Default-nya gak bisa dijalanin:

```bash
andi@laptop:~$ ./backup.sh
bash: ./backup.sh: Permission denied
```

Solusi:
```bash
andi@laptop:~$ chmod +x backup.sh
andi@laptop:~$ ./backup.sh
# Sekarang script jalan
```

### Kasus 2: File Tugas Dishare ke Tim

Lo bikin file proposal, mau dibagi ke tim biar bisa baca tapi gak bisa edit:

```bash
andi@laptop:~$ chmod 644 proposal.docx
```

Sekarang owner (lo) bisa edit, yang lain cuma read.

### Kasus 3: Folder Privat

Lo bikin folder buat nyimpen data pribadi, gak mau orang lain ngintip:

```bash
andi@laptop:~$ chmod 700 ~/data-pribadi
```

Cuma lo yang bisa masuk dan lihat isinya.

### Kasus 4: Error Permission Pas Edit File

Lo coba edit file `/etc/hosts`:
```bash
andi@laptop:~$ nano /etc/hosts
```
Pas mau save, error: `Permission denied`.

Kenapa? Karena file `/etc/hosts` itu milik root. Lo butuh akses superuser. Solusinya:
```bash
sudo nano /etc/hosts
```

`sudo` artinya "Super User Do" — eksekusi sebagai admin. Nanti diminta password lo.

> 🔑 `sudo` = pintu masuk ke "mode admin". Hati-hati dipakai. Salah perintah pakai sudo = sistem rusak.

---

## 4.9 Tips Praktis

### Lihat Permission File:

```bash
ls -l namafile
```

### Hitung Numerik dengan Cepat:

Inget rumus: **r=4, w=2, x=1**.

Contoh: mau owner `rw`, group `r`, others kosong?
- Owner: 4+2 = 6
- Group: 4 = 4
- Others: 0
- Jadi: `chmod 640 file`

### Cek Apakah Bisa Dijalanin:

Kalau mau cek file bisa dijalanin atau enggak:
```bash
ls -l namafile
```

Lihat di permission owner ada `x` atau enggak.

---

## 📌 Rangkuman Level 4

- **Permission** ngatur "siapa boleh ngapain" sama file/folder
- **3 jenis permission**: read (r), write (w), execute (x)
- **3 kelompok pengguna**: user/owner (u), group (g), others (o)
- **Baca dari `ls -l`**: 9 karakter (3 untuk owner, 3 untuk group, 3 untuk others)
- **`chmod`** buat ngubah permission
  - Cara simbolik: `chmod u+x file`
  - Cara numerik: `chmod 755 file`
- **Permission umum**: 644 (file), 755 (folder/script), 600 (file privat)
- **Hindari 777**, itu bahaya
- **`sudo`** buat eksekusi sebagai admin (hati-hati!)

---

## ✅ Latihan Mandiri

```bash
# 1. Bikin file dan folder latihan
cd ~
mkdir latihan-permission
cd latihan-permission
touch publik.txt rahasia.txt script.sh

# 2. Lihat permission default
ls -l

# 3. Ubah permission script.sh jadi executable
chmod +x script.sh
ls -l script.sh

# 4. Bikin rahasia.txt cuma bisa dibaca owner
chmod 600 rahasia.txt
ls -l rahasia.txt

# 5. Bikin publik.txt bisa dibaca semua orang tapi cuma owner yang bisa edit
chmod 644 publik.txt
ls -l publik.txt

# 6. Beresin
cd ~
rm -r latihan-permission
```

---

## ✅ Checklist Sebelum Lanjut

- [ ] Paham bedanya read, write, execute
- [ ] Bisa baca permission `-rwxr-xr-x`
- [ ] Tau bedanya owner, group, others
- [ ] Bisa pakai `chmod` simbolik (`u+x`, `o-r`, dll)
- [ ] Bisa pakai `chmod` numerik (644, 755, dll)
- [ ] Tau kapan butuh `sudo`

Kalau udah, lanjut ke **[Level 5 — Process Dasar](../05-process/README.md)** untuk belajar gimana cara monitor dan ngontrol program yang lagi jalan di sistem lo. ⚙️
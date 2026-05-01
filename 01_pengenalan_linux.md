# Level 1 — Kenalan Linux

Selamat datang! Di level paling awal ini, kita belum akan ngetik command apa-apa dulu. Kita kenalan dulu sama "siapa sih Linux ini?" supaya nanti pas mulai praktik, lo gak bingung.

Anggap aja ini kayak hari pertama masuk kelas baru — kenalan dulu sama gurunya, baru besok mulai belajar.

---

## 1.1 Apa Itu Linux?

### Penjelasan Sederhana

Linux itu **sistem operasi**, sama kayak Windows atau MacOS.

Kalau lo bingung apa itu sistem operasi, gini analoginya:

> Bayangin komputer/laptop itu kayak **mobil**.
> Hardware (CPU, RAM, hard disk) = **mesin mobil**.
> Sistem operasi = **dashboard, setir, pedal** — alat yang lo pakai buat ngontrol mesin.

Tanpa sistem operasi, komputer cuma kumpulan besi dan chip yang gak bisa dipakai. Sistem operasi itu yang bikin lo bisa ngetik di Word, buka browser, main game, dan lain-lain.

### Linux vs Windows vs MacOS

Ketiganya sama-sama sistem operasi, tapi beda "rasanya":

- **Windows** → paling umum dipakai di kantor, sekolah. Tampilannya familiar.
- **MacOS** → buat MacBook, iMac. Tampilannya elegan.
- **Linux** → biasa dipakai server, programmer, dan orang yang suka ngutak-atik. Banyak "rasa" alias **distribusi** (distro).

### Distro Linux Itu Apa?

Linux punya banyak "varian" yang disebut **distro** (singkatan dari *distribution*).

Analoginya kayak es krim:
- Es krim = Linux
- Rasa coklat, vanilla, stroberi = distro

Beberapa distro populer:
- **Ubuntu** → cocok buat pemula, paling ramah.
- **Debian** → induknya Ubuntu, lebih stabil.
- **Fedora** → kekinian, sering update.
- **Kali Linux** → buat hacker / cyber security.
- **Arch Linux** → buat yang suka tantangan.

> 💡 Kalau lo baru mulai, gua saranin **Ubuntu** karena paling gampang dipelajari dan komunitasnya gede banget.

---

## 1.2 Kenapa Harus Pakai Linux?

Pertanyaan bagus. Kenapa repot-repot belajar Linux kalau Windows udah cukup?

### 1. Gratis dan Open Source

- **Gratis** → gak perlu bayar lisensi kayak Windows.
- **Open Source** → kode programnya terbuka, siapapun boleh lihat, modifikasi, bahkan bikin versi sendiri.

### 2. Ringan dan Cepat

Linux gak butuh spek tinggi. Laptop tua yang udah lemot di Windows bisa jadi kenceng lagi pas pakai Linux.

### 3. Aman dari Virus

Virus yang nyerang Windows hampir gak ada efeknya di Linux. Bukan karena Linux gak bisa kena virus, tapi:
- Strukturnya beda
- Permission system-nya ketat (nanti kita pelajari di Level 4)
- Komunitas cepat banget patch celah keamanan

### 4. Wajib buat Developer & Server

Hampir **90% server di internet** pakai Linux. Kalau lo mau jadi:
- Backend developer
- DevOps
- Cloud engineer
- Cybersecurity
- Data scientist

...lo **wajib** ngerti Linux. Gak bisa enggak.

### 5. Bikin Lo Lebih "Ngerti" Komputer

Pakai Linux memaksa lo ngerti gimana komputer bekerja dari dalam. Ini skill yang gak bisa lo dapat dari klik-klik di Windows.

---

## 1.3 Apa Itu Terminal?

Nah, ini bagian yang paling sering bikin orang takut sama Linux. Padahal sebenernya simpel banget.

### Penjelasan Sederhana

**Terminal** itu aplikasi buat ngomong sama komputer pakai **teks** (bukan klik-klik mouse).

Analoginya gini:

> Di Windows, kalau mau buka folder, lo **klik dua kali** ikon foldernya. Itu namanya GUI (Graphical User Interface).
>
> Di Terminal, lo **ngetik perintah** kayak `cd folder-aku` buat masuk ke folder. Itu namanya CLI (Command Line Interface).

Hasilnya sama — sama-sama buka folder. Cuma cara ngomongnya beda.

### Tampilan Terminal

Pas lo buka terminal, biasanya muncul tampilan kayak gini:

```
user@laptop:~$
```

Mari kita bedah:

- `user` → nama user lo (contoh: `andi`, `budi`, dll)
- `@` → pemisah, baca aja "at"
- `laptop` → nama komputer lo
- `:` → pemisah lagi
- `~` → posisi lo sekarang (tanda `~` artinya lo lagi di home folder)
- `$` → tanda terminal udah siap nerima perintah

Setelah `$`, lo bisa mulai ngetik perintah.

### Kenapa Harus Belajar Terminal?

Pertanyaan wajar: "Kenapa gak pakai mouse aja kayak Windows?"

Jawabannya:

1. **Lebih cepat** → kalau udah hafal, ngetik 2-3 huruf udah bisa ngerjain hal yang di Windows butuh 10x klik.
2. **Lebih powerful** → ada banyak hal yang **gak bisa** dilakuin lewat klik mouse, cuma bisa lewat terminal.
3. **Bisa otomatisasi** → lo bisa bikin script biar komputer ngerjain tugas berulang otomatis.
4. **Server gak punya GUI** → kalau lo ngurus server di cloud (AWS, Google Cloud), gak ada mouse di sana. Cuma terminal.

### Istilah yang Sering Disamain

Sering nih orang nyebut beberapa istilah ini buat hal yang sama. Biar lo gak bingung:

| Istilah | Artinya |
|---------|---------|
| Terminal | Aplikasi tempat lo ngetik perintah |
| Console | Mirip terminal, tapi biasanya yang langsung di komputer (bukan via remote) |
| Shell | Program yang **menerjemahkan** perintah lo. Contoh shell: bash, zsh, fish |
| CLI | Command Line Interface — konsep umumnya |
| Command Prompt / CMD | Versi terminal di Windows |

> Buat sekarang, lo gak usah pusingin bedanya. Anggap aja semua ini = "tempat ngetik perintah ke komputer".

---

## 1.4 Sebelum Lanjut ke Level 2

Sebelum masuk praktik, pastiin lo punya akses ke terminal Linux. Ada beberapa cara:

### Opsi 1: Install Ubuntu (paling direkomendasiin buat belajar serius)

Cara ini paling "berasa" Linux-nya. Tapi butuh effort install.

### Opsi 2: WSL (Windows Subsystem for Linux)

Kalau lo masih pakai Windows dan males install ulang, pakai aja WSL. Ini fitur Windows yang bikin lo bisa pakai Linux di dalam Windows.

### Opsi 3: Online Terminal

Kalau cuma mau coba-coba dulu, lo bisa pakai terminal online gratis kayak:
- https://www.tutorialspoint.com/unix_terminal_online.php
- https://cocalc.com/

Buka aja, langsung bisa ngetik perintah Linux tanpa install apa-apa.

### Opsi 4: MacOS Terminal

Kalau lo pakai Mac, MacOS itu basis-nya Unix (sodaranya Linux). Hampir semua perintah Linux bisa langsung jalan di Terminal Mac.

---

## 📌 Rangkuman Level 1

- **Linux** = sistem operasi gratis dan open source.
- **Distro** = "rasa" Linux. Pemula → pakai **Ubuntu**.
- **Terminal** = tempat ngomong sama komputer pakai teks (bukan klik mouse).
- Belajar Linux penting buat developer, server, dan biar lebih paham komputer.

---

## ✅ Checklist Sebelum Lanjut

Sebelum lanjut ke Level 2, pastiin lo udah:

- [ ] Paham bahwa Linux itu sistem operasi
- [ ] Tau apa itu distro (minimal pernah denger Ubuntu)
- [ ] Punya akses ke terminal (entah via WSL, install Ubuntu, atau online terminal)
- [ ] Bisa buka terminal dan lihat tampilan `user@laptop:~$`

Kalau semua udah ✅, kita lanjut ke **[Level 2 — Terminal Dasar](../02-terminal-dasar/README.md)** buat mulai ngetik perintah pertama lo.
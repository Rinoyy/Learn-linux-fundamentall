# Level 5 — Process Dasar

Selamat sampai level terakhir! 🎉

Di level ini kita bahas **process** — yaitu program yang lagi berjalan di komputer lo. Lo bakal belajar:

- Apa itu process
- Cara lihat process yang lagi jalan
- Cara monitor performa sistem
- Cara matiin process yang ngelag/hang

Topik ini penting banget terutama kalau lo lagi ngoding atau ngurus server. Kadang ada program yang nge-hang, dan lo perlu cara buat matiin paksa.

---

## 5.1 Apa Itu Process?

### Penjelasan Sederhana

**Process** = program yang **lagi jalan**.

Bedanya program sama process:
- **Program** = file yang masih disimpen di hard disk (kayak `chrome.exe`)
- **Process** = pas program itu udah lo buka dan jalan di RAM

> 🍔 Analogi: Program kayak resep masakan. Process kayak masakan yang lagi dimasak. Resep cuma kertas, tapi masakan beneran "hidup" di kompor.

### Contoh

Pas lo buka Chrome → ada process Chrome jalan.
Pas lo buka VS Code → ada process VS Code jalan.
Pas lo buka terminal → ada process bash/zsh jalan.

Bahkan banyak process yang lo gak liat tapi tetep jalan di background:
- Process notifikasi
- Process indexing file
- Process bluetooth
- Process koneksi WiFi

### PID — KTP Setiap Process

Setiap process punya nomor identitas unik yang disebut **PID** (Process ID).

> 🆔 Analogi: PID itu kayak NIK di KTP. Tiap process punya nomor sendiri-sendiri, gak ada yang dobel.

PID dipakai pas lo mau "tunjuk" process tertentu, contohnya pas mau matiin.

---

## 5.2 `ps` — Lihat Daftar Process

### Fungsi

`ps` singkatan dari **process status**.

Fungsinya: **nampilin daftar process yang lagi jalan**.

> 📋 Analogi: kayak buka daftar absen — sekarang siapa aja yang lagi "hadir" di komputer lo.

### Cara Pakai

#### `ps` Polos

Coba ketik `ps` doang:

```bash
andi@laptop:~$ ps
    PID TTY          TIME CMD
   2341 pts/0    00:00:00 bash
   3456 pts/0    00:00:00 ps
```

Penjelasan output:
- `PID` → nomor identitas process
- `TTY` → terminal mana yang ngejalanin
- `TIME` → udah berapa lama process ini pakai CPU
- `CMD` → nama perintah/program

⚠️ Tapi `ps` polos cuma nampilin process di terminal lo aja. Kebanyakan process lain gak kelihatan.

#### `ps aux` — Lihat Semua Process di Sistem

Ini yang sering dipakai:

```bash
andi@laptop:~$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.1 168520 11540 ?        Ss   08:00   0:02 /sbin/init
root         234  0.0  0.0  10000  3000 ?        S    08:00   0:00 /usr/sbin/cron
andi        2341  0.1  0.5  20000 50000 pts/0    Ss   10:00   0:01 bash
andi        3456  5.2  3.1  90000 30000 ?        S    10:30   0:30 chrome
andi        3457  2.0  1.5  60000 15000 ?        S    10:30   0:10 code
...
```

Penjelasan kolom (kiri ke kanan):

| Kolom | Artinya |
|-------|---------|
| `USER` | Siapa yang ngejalanin process |
| `PID` | Nomor identitas process |
| `%CPU` | Persentase CPU yang dipakai |
| `%MEM` | Persentase RAM yang dipakai |
| `VSZ` | Virtual memory yang dipakai |
| `RSS` | RAM fisik yang dipakai (KB) |
| `TTY` | Terminal yang ngejalanin (`?` artinya gak ada terminal) |
| `STAT` | Status process (S=sleeping, R=running, dst) |
| `START` | Kapan process mulai |
| `TIME` | Total waktu CPU yang dipakai |
| `COMMAND` | Nama program |

#### Apa Arti `aux`?

- `a` → tampilin process semua user (bukan cuma punya lo)
- `u` → format yang user-friendly (ada nama user, %CPU, %MEM)
- `x` → tampilin process yang gak nempel ke terminal (process background)

### Cari Process Tertentu Pakai `grep`

`ps aux` outputnya panjang banget. Kalau lo mau cari satu process tertentu, kombinasiin sama `grep`:

```bash
andi@laptop:~$ ps aux | grep chrome
andi        3456  5.2  3.1  90000 30000 ?        S    10:30   0:30 chrome
andi        3460  3.1  2.8  85000 28000 ?        S    10:31   0:20 chrome --type=renderer
andi        9999  0.0  0.0   8000  1000 pts/0    S+   12:00   0:00 grep chrome
```

Penjelasan:
- `|` (pipe) artinya: "ambil output perintah pertama, masukin ke perintah kedua"
- `grep chrome` artinya: "saring, cuma tampilin baris yang ada kata 'chrome'"

> 💡 Pipe (`|`) ini fitur powerful banget di Linux. Kita bakal sering ketemu.

⚠️ Catatan: Baris terakhir di output (yang ada `grep chrome`) itu sebenernya grep-nya sendiri. Bisa diabaikan.

### Kasus Sederhana

Lo curiga ada program yang berat banget di laptop. Mau cari mana yang paling makan CPU:

```bash
ps aux --sort=-%cpu | head -10
```

Penjelasan:
- `--sort=-%cpu` → urutin dari CPU tertinggi (tanda `-` = descending)
- `| head -10` → ambil 10 baris teratas aja

Output:
```
USER     PID %CPU %MEM ...  COMMAND
andi   3456 25.0  3.1  ...  chrome
andi   4567 12.0  5.0  ...  code
andi   5678  8.5  2.0  ...  spotify
...
```

Oh, ternyata Chrome paling makan CPU.

---

## 5.3 `top` — Monitor Real-Time

### Fungsi

`top` itu kayak **Task Manager**-nya Linux. Bedanya sama `ps`:
- `ps` = snapshot satu kali, langsung balik ke prompt
- `top` = real-time, terus-terusan update tiap detik

> 📊 Analogi: kalau `ps` itu kayak foto, `top` itu kayak video live.

### Cara Pakai

Cukup ketik `top`:

```bash
andi@laptop:~$ top
```

Tampilannya kayak gini:

```
top - 12:30:15 up 4:30,  1 user,  load average: 0.15, 0.20, 0.25
Tasks: 230 total,   1 running, 228 sleeping,   1 stopped,   0 zombie
%Cpu(s):  5.2 us,  1.0 sy,  0.0 ni, 93.5 id,  0.3 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   8000.0 total,   3500.0 free,   3000.0 used,   1500.0 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   4500.0 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   3456 andi      20   0  900000 300000  50000 S  25.0   3.7   1:30.20 chrome
   4567 andi      20   0  600000 150000  30000 S  12.0   1.9   0:45.10 code
   5678 andi      20   0  400000 200000  20000 S   8.5   2.5   0:30.00 spotify
   ...
```

Mari kita bedah:

#### Bagian Atas (Header)

- **Baris 1**: Waktu sekarang, sistem udah nyala berapa lama, jumlah user, load average (beban sistem)
- **Baris 2**: Total task, yang lagi running, sleeping, stopped, zombie
- **Baris 3**: Statistik CPU (us=user, sy=system, id=idle/nganggur)
- **Baris 4**: Statistik RAM
- **Baris 5**: Statistik Swap (memory cadangan di hard disk)

#### Bagian Bawah (List Process)

Mirip `ps`, tampilin daftar process. Defaultnya **diurut berdasarkan %CPU** (yang paling banyak makan CPU di atas).

### Tombol Berguna di `top`

Sambil `top` jalan, lo bisa pencet:

| Tombol | Fungsi |
|--------|--------|
| `q` | **Q**uit (keluar dari top) |
| `M` | Urutin berdasarkan %**M**emory |
| `P` | Urutin berdasarkan %CPU (default) |
| `k` | **K**ill process (nanti diminta PID) |
| `h` | **H**elp |
| `1` | Lihat statistik tiap CPU core |

### Kasus Sederhana

Laptop lo terasa lemot. Buka top, lihat siapa yang makan resource paling banyak:

```bash
top
```

Setelah liat hasilnya:
- Pencet `M` → urutin dari yang paling makan RAM
- Pencet `P` → urutin dari yang paling makan CPU

Setelah selesai, pencet `q` buat keluar.

### `htop` — Versi `top` yang Lebih Cantik

Ada alternatif `top` yang lebih user-friendly namanya `htop`. Tampilannya lebih warna-warni dan bisa di-scroll.

Biasanya gak terinstall by default. Install dulu:

```bash
sudo apt install htop    # buat Ubuntu/Debian
```

Lalu jalanin:
```bash
htop
```

Tampilannya jauh lebih nyaman dipakai, ada bar warna buat CPU dan RAM, dan lo bisa scroll pakai panah. Recommended buat pemula.

---

## 5.4 `kill` — Matiin Process

### Fungsi

`kill` (gak ada singkatan, ya emang artinya "bunuh").

Fungsinya: **matiin process** berdasarkan PID-nya.

> 🔫 Analogi: kayak nyabut colokan listrik dari mesin yang nge-hang.

### Kapan Pakai `kill`?

- Program nge-hang (nge-freeze)
- Program makan resource gila-gilaan
- Mau matiin process background tertentu
- Mau restart program

### Cara Pakai

Format dasar:
```bash
kill [PID]
```

### Contoh 1: Matiin Process Biasa

Lo cek dulu PID-nya pakai `ps` atau `top`:

```bash
andi@laptop:~$ ps aux | grep firefox
andi        4567  3.2  5.0  90000 50000 ?        S    10:30   0:30 firefox
```

PID-nya `4567`. Sekarang matiin:

```bash
andi@laptop:~$ kill 4567
```

Cek lagi:
```bash
andi@laptop:~$ ps aux | grep firefox
andi        9999  0.0  0.0   8000  1000 pts/0    S+   12:00   0:00 grep firefox
```

✅ Process firefox udah ilang.

### Contoh 2: Kalau `kill` Biasa Gak Mempan

Kadang process bandel, di-`kill` biasa gak mati. Pakai sinyal **paksa**:

```bash
kill -9 [PID]
```

`-9` itu sinyal **SIGKILL** — sinyal "matiin paksa, gak peduli". Process gak akan bisa nolak.

```bash
andi@laptop:~$ kill -9 4567
```

> ⚠️ Hati-hati pakai `kill -9`. Ini ngebunuh process tanpa kasih kesempatan buat save data atau cleanup. Pakai cuma kalau `kill` biasa gak mempan.

### Bedanya `kill` Biasa vs `kill -9`

- `kill PID` (default sinyal `-15` / SIGTERM):
  - Sopan: "Bro, please tutup, save dulu kerjaan lo"
  - Process bisa nolak/abaikan
  - Process bisa cleanup dulu sebelum mati

- `kill -9 PID` (SIGKILL):
  - Paksa: "MATI SEKARANG"
  - Process gak bisa nolak
  - Gak ada cleanup, langsung mati
  - Risiko data hilang

> 💡 Best practice: coba `kill` biasa dulu. Kalau gak mati setelah beberapa detik, baru `kill -9`.

### `pkill` — Matiin Process Pakai Nama

Ribet kalau harus cari PID dulu. Pakai `pkill` aja, langsung pakai nama:

```bash
andi@laptop:~$ pkill firefox
```

Semua process bernama "firefox" langsung mati.

Buat paksa:
```bash
pkill -9 firefox
```

### `killall` — Mirip `pkill`

Hampir sama:

```bash
killall chrome
```

Matiin semua process bernama chrome.

### Kasus Sederhana

#### Kasus 1: Editor Hang

Lo lagi pake VS Code, tiba-tiba hang gak responsif. Buka terminal:

```bash
ps aux | grep code
# cari PID-nya, misal 5678

kill 5678
# kalau gak mati setelah 10 detik:
kill -9 5678
```

Atau langsung:
```bash
pkill code
```

#### Kasus 2: Server Web Lokal Macet

Lo jalanin server di port 3000, terus mau matiin. Cari process:

```bash
ps aux | grep node
```

Misal PID-nya 6789:
```bash
kill 6789
```

---

## 5.5 Tips Praktis

### Lihat Process Tree (Hierarki)

Pakai `ps -ef --forest` atau `pstree`:

```bash
andi@laptop:~$ pstree
systemd─┬─NetworkManager
        ├─bluetoothd
        ├─cron
        ├─sshd
        └─bash───firefox─┬─chrome-renderer
                        └─chrome-renderer
```

Bagus buat lihat hubungan parent-child antar process.

### Background vs Foreground Process

Kadang lo mau jalanin program tapi pengen terminal-nya tetap bisa dipakai. Caranya tambahin `&` di akhir:

```bash
sleep 60 &
```

Program jalan di background, terminal langsung balik ke prompt.

### Cek Resource Usage Sederhana

Kalau cuma mau lihat sekilas:

```bash
free -h         # cek RAM
df -h           # cek disk space
uptime          # cek lama sistem nyala dan load
```

---

## 📌 Rangkuman Level 5

- **Process** = program yang lagi jalan. Tiap process punya **PID**.
- **`ps aux`** → lihat daftar semua process.
- **`ps aux | grep nama`** → cari process tertentu.
- **`top`** → monitor real-time. Pencet `q` buat keluar.
- **`htop`** → versi `top` yang lebih cantik (perlu install).
- **`kill PID`** → matiin process (sopan).
- **`kill -9 PID`** → matiin paksa (terakhir option).
- **`pkill nama`** → matiin pakai nama, gak perlu PID.

---

## ✅ Latihan Mandiri

```bash
# 1. Lihat 10 process yang paling makan CPU
ps aux --sort=-%cpu | head -10

# 2. Lihat 10 process yang paling makan RAM
ps aux --sort=-%mem | head -10

# 3. Buka top, monitor sebentar, lalu keluar dengan 'q'
top

# 4. Cari process bernama "bash"
ps aux | grep bash

# 5. Jalanin process dummy buat dimatiin
sleep 300 &
# catat PID-nya yang muncul

# 6. Matiin process tadi
kill [PID-nya]

# 7. Atau pakai pkill
pkill sleep
```

---

## ✅ Checklist Akhir

- [ ] Paham apa itu process dan PID
- [ ] Bisa pakai `ps aux` buat lihat process
- [ ] Bisa pakai `top` buat monitor real-time
- [ ] Bisa matiin process pakai `kill`
- [ ] Tau bedanya `kill` biasa dan `kill -9`
- [ ] Bisa pakai `pkill` / `killall`

---

## 🎉 SELESAI!

Lo udah selesai semua level Linux Fundamental! Yang udah lo kuasai:

✅ **Level 1**: Kenalan dengan Linux dan terminal
✅ **Level 2**: Navigasi pakai `pwd`, `ls`, `cd`
✅ **Level 3**: Manajemen file & folder (`mkdir`, `touch`, `cp`, `mv`, `rm`)
✅ **Level 4**: Permission (`chmod`, read/write/execute)
✅ **Level 5**: Process (`ps`, `top`, `kill`)

### Selanjutnya Belajar Apa?

Kalau mau lanjut ke level menengah, topik-topik ini wajib dipelajari:

1. **Text Processing**: `cat`, `grep`, `sed`, `awk`, `less`, `head`, `tail`
2. **Pipes & Redirection**: `>`, `>>`, `|`, `<`
3. **Environment Variables**: `export`, `$PATH`, `.bashrc`
4. **Networking**: `ping`, `curl`, `wget`, `ssh`, `netstat`
5. **Package Manager**: `apt`, `yum`, `pacman` (tergantung distro)
6. **User Management**: `useradd`, `usermod`, `passwd`, `sudo`
7. **Bash Scripting**: bikin script otomatisasi
8. **Cron Jobs**: jadwalin task otomatis

### Tips Belajar Lanjut

1. **Latihan tiap hari**, walau cuma 15 menit
2. **Pakai Linux jadi daily driver** kalau bisa (atau WSL)
3. **Baca man page**: `man [command]` buat dokumentasi lengkap
4. **Bikin project kecil**: server pribadi, blog, dll
5. **Ikut komunitas**: Reddit r/linux, Discord, dll

Selamat, lo udah jadi **bukan pemula lagi** di Linux! 🐧🚀
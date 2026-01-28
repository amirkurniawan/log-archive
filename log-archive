# Log Archive Tool

Tool CLI sederhana untuk mengarsipkan log files dengan kompresi. Berguna untuk membersihkan log lama sambil tetap menyimpan backup-nya dalam format terkompresi.

Project ini bagian dari [roadmap.sh/projects/log-archive-tool](https://roadmap.sh/projects/log-archive-tool).

---

## Features

- Compress log directory ke format `.tar.gz`
- Auto-generate nama file dengan timestamp
- Logging aktivitas archive
- Validasi input dan error handling
- Menampilkan compression ratio dan file size

---

## Installation

```bash
# Clone repository
git clone https://github.com/amirkurniawan/log-archive.git

# Masuk ke directory
cd log-archive

# Beri execute permission
chmod +x log-archive

# (Optional) Copy ke /usr/local/bin supaya bisa diakses dari mana saja
sudo cp log-archive /usr/local/bin/
```

---

## Usage

```bash
# Basic usage
log-archive <log-directory>

# Contoh: archive /var/log
sudo log-archive /var/log

# Contoh: archive custom log directory
log-archive /home/user/myapp/logs

# Contoh: archive relative path
log-archive ./logs

# Tampilkan help
log-archive --help
```

---

## Output

Archive files disimpan di `~/log-archives/` dengan format nama:

```
logs_archive_YYYYMMDD_HHMMSS.tar.gz
```

Contoh:
```
logs_archive_20240816_100648.tar.gz
logs_archive_20240817_143022.tar.gz
```

---

## Sample Output

```
═══════════════════════════════════════════════════════
              LOG ARCHIVE TOOL                         
═══════════════════════════════════════════════════════

→ Source directory: /var/log
→ Archive name: logs_archive_20240816_100648.tar.gz

→ Files to archive: 47
→ Original size: 125.8 MB

Compressing...

✓ Archive created successfully!

═══════════════════════════════════════════════════════
  Archive Details
═══════════════════════════════════════════════════════
  Location    : /home/user/log-archives/logs_archive_20240816_100648.tar.gz
  Size        : 12.3 MB
  Compression : 90.2% saved
  Files       : 47 files archived
═══════════════════════════════════════════════════════

→ Activity logged to: /home/user/log-archives/archive.log
```

---

## Activity Log

Setiap archive dicatat di `~/log-archives/archive.log`:

```
[2024-08-16 10:06:48] SUCCESS - Archived /var/log -> /home/user/log-archives/logs_archive_20240816_100648.tar.gz (47 files, 12.3 MB)
[2024-08-17 14:30:22] SUCCESS - Archived /home/user/app/logs -> /home/user/log-archives/logs_archive_20240817_143022.tar.gz (12 files, 856 KB)
```

---

## Extract Archive

Untuk extract archive yang sudah dibuat:

```bash
# Extract ke current directory
tar -xzvf logs_archive_20240816_100648.tar.gz

# Extract ke specific directory
tar -xzvf logs_archive_20240816_100648.tar.gz -C /path/to/destination
```

---

## Automation dengan Cron

Untuk menjalankan archive secara otomatis (misal setiap hari jam 2 pagi):

```bash
# Edit crontab
crontab -e

# Tambahkan line ini
0 2 * * * /usr/local/bin/log-archive /var/log
```

---

## Configuration

Default configuration bisa diubah di bagian atas script:

```bash
# Directory untuk menyimpan archive
ARCHIVE_DIR="$HOME/log-archives"

# File untuk logging aktivitas
LOG_FILE="$ARCHIVE_DIR/archive.log"
```

---

## Requirements

- Bash 4.0+
- `tar` command (biasanya sudah ada di semua Linux)
- `bc` command (untuk kalkulasi)

---

## License

MIT License - silakan dipakai dan dimodifikasi sesuai kebutuhan.

# 🦆 Yazi Cheat Sheet (Windows Edition)

Panduan lengkap tombol pintas (shortcuts) untuk file manager Yazi.

## 🧭 Navigasi (Navigation)
Gerakan dasar mirip dengan Vim.

| Tombol | Fungsi | Penjelasan |
| :--- | :--- | :--- |
| `j` / `↓` | Turun | Bergerak ke file di bawah |
| `k` / `↑` | Naik | Bergerak ke file di atas |
| `h` / `←` | Parent Dir | Kembali ke folder induk (keluar folder) |
| `l` / `→` | Child Dir | Masuk ke folder yang disorot / Buka file |
| `gg` | Top | Lompat langsung ke file paling atas |
| `G` | Bottom | Lompat langsung ke file paling bawah |
| `Space` | Select | Pilih (highlight) file saat ini |
| `Enter` | Open | Buka file dengan aplikasi default Windows |
| `Ctrl` + `u` | Page Up | Scroll naik setengah halaman |
| `Ctrl` + `d` | Page Down | Scroll turun setengah halaman |

## 📂 Operasi File (File Operations)
Ingat: **Huruf Besar** dan **kecil** seringkali memiliki fungsi berbeda!

| Tombol | Aksi | Keterangan |
| :--- | :--- | :--- |
| `a` | **Create** | Buat file baru (akhiri dengan `/` untuk buat folder) |
| `r` | **Rename** | Ubah nama file/folder |
| `y` | **Copy** (Yank) | Salin file yang dipilih |
| `x` | **Cut** | Potong file yang dipilih |
| `p` | **Paste** | Tempel file (Paste) |
| `P` | **Paste (Force)** | Tempel & timpa (overwrite) jika file sudah ada |
| `d` | **Trash** | Pindahkan ke Recycle Bin (Aman) |
| `D` | **Delete** | Hapus permanen selamanya (Hati-hati!) |
| `.` | **Hidden** | Tampilkan/Sembunyikan file tersembunyi |
| `c` lalu `c` | Copy Path | Salin lokasi (path) file ke clipboard |
| `c` lalu `f` | Copy Name | Salin nama file saja ke clipboard |

## ✅ Seleksi & Visual Mode
Cara memilih banyak file sekaligus.

| Tombol | Aksi |
| :--- | :--- |
| `v` | Masuk **Visual Mode** (gunakan panah untuk blok area) |
| `V` | Masuk **Visual Mode** (batal pilih) |
| `Ctrl` + `a` | Pilih **Semua** file di folder ini |
| `Ctrl` + `r` | **Inverse** seleksi (balikkan pilihan) |
| `Esc` | **Batal** / Keluar dari mode seleksi |

## 📑 Tabs & Multitasking
Bekerja dengan banyak folder sekaligus.

| Tombol | Aksi |
| :--- | :--- |
| `t` | Buat **Tab Baru** (di folder yang sama) |
| `[` | Pindah ke Tab **Sebelumnya** |
| `]` | Pindah ke Tab **Berikutnya** |
| `1` - `9` | Lompat ke nomor Tab tertentu |
| `Ctrl` + `c` | **Tutup** Tab saat ini |

## 🔍 Pencarian & Filter (Search)

| Tombol | Aksi |
| :--- | :--- |
| `/` | **Find** | Cari file berdasarkan nama di folder ini |
| `n` | Next | Lompat ke hasil pencarian berikutnya |
| `N` | Previous | Lompat ke hasil pencarian sebelumnya |
| `f` | **Filter** | Saring tampilan (hanya tampilkan file yg cocok) |
| `s` | **Search** | Cari teks *di dalam* file (pakai Ripgrep) |
| `Z` | **FZF** | Cari file fuzzy finding (jika fzf terinstall) |
| `z` | **Zoxide** | Lompat cepat ke folder sering dikunjungi |

## 📊 Pengurutan (Sorting)
Tekan tombol `,` (koma) diikuti huruf berikut:

| Tombol | Urutkan Berdasarkan... |
| :--- | :--- |
| `,` + `m` | **Modified** (Waktu edit terbaru) |
| `,` + `M` | Modified (Terlama) |
| `,` + `s` | **Size** (Ukuran file terbesar) |
| `,` + `S` | Size (Terkecil) |
| `,` + `a` | **Alfabet** (A-Z) |
| `,` + `A` | Alfabet (Z-A) |
| `,` + `e` | **Ekstensi** file |

## 🛠️ Konfigurasi Khusus (User Config)
Shortcut tambahan yang sudah kita pasang di `keymap.toml`.

| Tombol | Aksi |
| :--- | :--- |
| `E` | Buka file/folder ini di **VS Code** |
| `g` lalu `r` | Buka di **Windows Explorer** |
| `g` lalu `d` | Pindah cepat ke **Drive D:** |
| `g` lalu `c` | Pindah cepat ke **Drive C:** |

## ℹ️ Lain-lain
| Tombol | Aksi |
| :--- | :--- |
| `Shift` + `F1` | Buka menu **Bantuan/Help** (Lihat semua keybinds) |
| `~` | Buka menu Bantuan (alternatif) |
| `q` | Keluar dari Yazi (Pindah direktori terminal) |
| `Q` | Keluar dari Yazi (Terminal tetap di tempat asal) |

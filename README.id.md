<p align="center">
  <img src="docs/images/icon.png" width="128" alt="Ikon Melatonin">
</p>

<h1 align="center">Melatonin</h1>

<p align="center">
  <b>Tutup laptopnya. Agen tetap bekerja.</b><br>
  Aplikasi bar menu macOS mungil yang membuat MacBook Anda tetap terjaga meski ditutup —<br>
  pakai baterai, tanpa layar eksternal — selama Claude Code, Codex, dan kawan-kawan menuntaskan tugasnya.
</p>

<p align="center">
  <a href="https://github.com/jugol/Melatonin/releases/latest/download/Melatonin.dmg"><b>Unduh</b></a> ·
  <a href="https://jugol.github.io/Melatonin/">Situs web</a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>

<p align="center">
  <img src="docs/images/notch-expanded-on.png" width="640" alt="Melatonin terbuka penuh di notch">
</p>

## Kenapa

Anda memulai tugas panjang di Claude Code, menutup laptop, lalu pergi. macOS masuk mode tidur dan prosesnya mati di tengah jalan.

Aplikasi anti-tidur seperti `caffeinate`, KeepingYouAwake, dan sebagian besar aplikasi sejenisnya memakai power assertion, padahal macOS mengabaikannya begitu Mac ditutup. Satu-satunya cara yang benar-benar mencegah Mac tidur saat ditutup adalah `pmset disablesleep`, dan itu butuh akses root. Melatonin membungkusnya dalam alat bantu kecil berhak akses root dengan pengaman yang ketat, lalu menaruh sakelarnya di tempat yang selalu terlihat: di notch.

## Fitur

- **Tinggal di notch.** Saat Melatonin menyala, lampu hangat berpendar di samping kamera beserta sisa waktunya. Arahkan kursor ke sana untuk membuka panel kontrol lengkap. Di layar tanpa notch, pil ini menggantung dari bar menu.
- **Sakelar di bar menu.** Garis bulan sabit berarti Mac Anda akan tidur; bulan sabit yang memeluk lampu amber berarti Mac tetap terjaga. Di **Tampilkan di**, pilih bar menu, notch, atau keduanya.
- **Timer.** 1, 2, 4, atau 8 jam, atau sampai Anda mematikannya.
- **Bulan, otomatis, lampu.** Satu sakelar di bawah lampu: **Mati** membiarkan Mac tidur, **Otomatis** membuatnya terjaga hanya selama agen bekerja, dan **Nyala** membuatnya terjaga sampai timer selesai, lalu kembali ke mode sebelumnya.
- **Otomatis untuk agen AI.** Tetap terjaga hanya selama ada agen yang benar-benar bekerja: Claude Code, Codex, Hermes, OpenCode, T3 Code, Orca, Gemini CLI, Cursor Agent, Amp, Goose, Crush, atau Antigravity. Deteksinya melihat aktivitas CPU di seluruh pohon proses tiap agen, jadi agen yang cuma diam menunggu di prompt tidak dihitung. Untuk Claude Code dan Codex, Melatonin juga membaca log sesinya, jadi balasan model yang lama, perintah yang berjalan diam-diam, atau subagen di latar belakang tetap dihitung sebagai kerja. Agen yang dijalankan oleh T3 Code atau Orca dihitung sebagai aplikasi tersebut.
- **Tetap online.** Jika internet terputus saat Melatonin membuat Mac tetap terjaga, misalnya saat kamu menutup layar dan keluar dari jangkauan Wi-Fi kantor, Melatonin tersambung ke jaringan pertama dalam jangkauan dari daftar prioritas yang kamu pilih dari jaringan tersimpan, seperti hotspot ponselmu. Memilih jaringan berdasarkan nama butuh izin lokasi, karena macOS hanya menampilkan nama Wi-Fi ke app yang punya izin itu; lokasimu sendiri tidak pernah dipakai. Jika semuanya gagal, Melatonin memulai ulang Wi-Fi agar macOS tersambung sendiri ke jaringan tersimpan.
- **Selama kamu pergi.** Saat kembali ke Mac, notch memberi tahu apa yang terjadi: berapa lama Melatonin membuatnya terjaga, agen mana yang bekerja dan berapa lama, berapa kali Wi-Fi pulih dari putus, dan berapa banyak baterai terpakai.
- **Keamanan nomor satu.**
  - Mati sendiri saat baterai menyentuh batas yang Anda pilih (bawaannya 20%) ketika Mac memakai baterai.
  - Mati jika Mac Anda terlalu panas. Laptop yang menyala di dalam tas tertutup adalah cara jitu memanggang baterai.
  - Jika Melatonin ditutup, crash, atau dipaksa keluar, alat bantu langsung mengembalikan mode tidur seperti biasa. Setelah restart pun, semuanya dibereskan.
- **Native dan ringan.** SwiftUI dan AppKit, tanpa Electron, CPU sekitar 0% saat diam. Biner universal untuk Apple silicon dan Intel.
- **Fasih berbahasa Anda.** English, 한국어, 简体中文, 日本語, Español, Français, Deutsch, Português (Brasil), Русский, العربية, हिन्दी, dan Bahasa Indonesia. Secara bawaan mengikuti bahasa macOS Anda; pilih bahasa lain di **⋯ › Bahasa**.

<p align="center">
  <img src="docs/images/menu-on-light.png" width="300" alt="Menu, terjaga">
  <img src="docs/images/menu-off-dark.png" width="300" alt="Menu, boleh tidur">
</p>

<p align="center">
  <img src="docs/images/notch-compact.png" width="640" alt="Pil notch ringkas dengan hitung mundur">
</p>

<p align="center">
  <img src="docs/images/notch-recap.png" width="640" alt="Ringkasan selama kamu pergi di notch">
</p>

<p align="center">
  <img src="docs/images/connection-light.png" width="420" alt="Pengaturan Tetap online">
</p>

## Instalasi

Memerlukan macOS 14 Sonoma atau yang lebih baru.

**Unduh:** ambil [Melatonin.dmg](https://github.com/jugol/Melatonin/releases/latest/download/Melatonin.dmg) dari [rilis terbaru](https://github.com/jugol/Melatonin/releases/latest), lalu seret aplikasinya ke folder Aplikasi.

**Homebrew:**

```bash
brew install --cask jugol/tap/melatonin
```

Rilis ditandatangani dengan Developer ID dan dinotarisasi Apple, jadi bisa langsung dibuka seperti app lain.

Melatonin memperbarui dirinya sendiri. Saat versi baru keluar, lencana kecil muncul di bagian atas menu; kamu juga bisa memilih **⋯ › Periksa Pembaruan…**.

Saat pertama kali Anda menyalakan Melatonin, macOS akan meminta kata sandi Anda sekali untuk menginstal alat bantu.

**Dari kode sumber:** Anda memerlukan Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/jugol/Melatonin.git
cd Melatonin
make run
```

## Cara kerjanya

```
Melatonin.app  ──XPC──▶  io.github.jugol.melatonin.helper (root, launchd)
  UI, timers,              pmset -a disablesleep 1 / 0
  safety checks,           …and back to 0 when the app disconnects
  connection watch         networksetup -setairportpower (Wi-Fi off and on)
```

- **Alat bantunya sangat terbatas.** Seluruh antarmukanya hanya `setSleepDisabled(Bool)` ditambah dua panggilan Wi-Fi: memulai ulang Wi-Fi, dan bergabung ke jaringan yang sudah tersimpan di Mac. Tidak ada akses shell dan tidak ada perintah sembarang yang dijalankan. Lihat [`Sources/MelatoninHelper/main.swift`](Sources/MelatoninHelper/main.swift).
- **Hanya mau bicara dengan Melatonin.** Koneksi XPC harus memenuhi persyaratan code signing untuk bundle identifier aplikasi.
- **Tetap aman saat ada yang gagal.** Mode tidur hanya dinonaktifkan selama ada aplikasi terhubung yang memintanya. Begitu koneksi terputus, mode tidur kembali aktif. Sebuah file penanda menangani saat alat bantu dimulai ulang atau Mac di-reboot.
- **Instal dan copot hanyalah skrip shell biasa** yang bisa Anda baca sendiri: [`Support/install-helper.sh`](Support/install-helper.sh) dan [`Support/uninstall-helper.sh`](Support/uninstall-helper.sh).

## Copot pemasangan

Pilih **⋯ › Copot alat bantu…** di menu, lalu hapus aplikasinya. Untuk menghapus alat bantu secara manual:

```bash
sudo bash Support/uninstall-helper.sh
```

## Pengembangan

```bash
make app        # build build/Melatonin.app (signed with the best identity on this Mac)
make run        # build and launch
make package    # universal build, DMG and zip in dist/
make icon       # regenerate the app icon from Scripts/make-icon.swift
swift build && .build/debug/Melatonin --snapshot /tmp/shots   # render every UI state to PNGs
swift build && .build/debug/Melatonin --agents                 # watch agent detection live
```

Setelah menambah atau mengubah terjemahan, jalankan `python3 Scripts/check-localizations.py` untuk menemukan teks yang hilang dan placeholder yang tidak cocok.

Build ditandatangani dengan Developer ID Mac ini jika ada; jika tidak, dengan identitas lokal dari `Scripts/make-signing-identity.sh` (izin lokasi tetap terjaga antar-build); jika tidak juga, secara ad hoc. `make package` juga melakukan notarisasi jika ada profil keychain notarytool bernama `melatonin`. Untuk menandatangani dengan Developer ID milikmu sendiri, atur `SIGN_IDENTITY`:

```bash
SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" make app
```

## Peta jalan

- [x] Rilis bertanda tangan dan ternotarisasi, serta cask Homebrew
- [x] Tetap online: tersambung ke jaringan tersimpan sesuai urutan pilihanmu
- [x] Ringkasan "Selama kamu pergi" saat kamu kembali
- [x] Pembaruan otomatis lewat Sparkle
- [x] Membaca log sesi Claude Code dan Codex untuk tahu kapan tiap giliran dimulai dan selesai

## Lisensi

[MIT](LICENSE)

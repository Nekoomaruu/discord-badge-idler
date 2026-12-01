# Discord Badge Idler

[English](README.md) | [繁體中文](README.zh-TW.md) | **Bahasa Indonesia**

Aplikasi Windows kecil yang menaikkan badge aktivitas Discord dengan menjalankan "game" tiruan yang dideteksi Discord sebagai game sungguhan.

| Badge | Yang dilakukan aplikasi |
| --- | --- |
| Jam bermain (Casual → … → Unshakeable → Eternal, 5.000 jam) | Menjaga satu game tiruan tetap berjalan supaya jam bermainmu terus bertambah |
| Jumlah game (Sampler → … → Maverick → Polymath → Universalist, 100+) | Berganti-ganti game yang belum pernah kamu mainkan, beberapa menit untuk tiap game |
| Streaming (Newcomer → … → Star → Phenomenon) | Membuka jendela yang bisa kamu pakai untuk Go Live. Tetap harus ada orang yang menonton. |

Tampilannya bertema gelap ala Discord dan mengikuti bahasa tampilan Windows (Mandarin Tradisional atau Inggris). Kamu bisa menggantinya kapan saja lewat menu bahasa di kanan atas. Aplikasinya sendiri belum punya antarmuka berbahasa Indonesia; hanya README ini yang tersedia dalam Bahasa Indonesia.

## Cara kerja

1. Mengunduh daftar publik game yang bisa dideteksi Discord, yang berisi nama file exe tiap game.
2. Memakai program jendela yang sangat kecil sebagai game tiruan. Versi EXE sudah membawanya, sedangkan versi Python membuatnya dengan compiler C# bawaan Windows (`csc.exe`).
3. Menyalin program itu dengan nama exe sebuah game lalu menjalankannya. Aplikasi Discord melihatnya dan menampilkan "Playing" dengan nama game tersebut.

Aplikasi ini tidak membutuhkan token Discord dan tidak mengubah aplikasi Discord. Tidak ada yang dikirim ke Discord selain apa yang memang sudah dilaporkan aplikasi resminya saat mendeteksi sebuah game.

## Unduh

- **ZIP (disarankan):** unduh `DiscordBadgeIdler.zip` dari [rilis terbaru](../../releases/latest) lalu ekstrak (klik kanan → **Extract All**). Buka folder `DiscordBadgeIdler` dan jalankan `DiscordBadgeIdler.exe`. Tidak perlu Python atau alat lain.
- **EXE tunggal:** `DiscordBadgeIdler.exe` di halaman yang sama adalah seluruh aplikasi dalam satu file. Antivirus lebih sering menandainya, karena file ini mengekstrak dirinya ke folder sementara setiap kali dijalankan.
- **Versi Python:** taruh `discord_badge_idler.py` dan `start.bat` di folder yang sama lalu klik dua kali `start.bat`. Kalau Python 3.8+ dengan tkinter tidak ditemukan, program menawarkan untuk memasangnya.

Workflow GitHub Actions mengompilasi versi ZIP dan EXE menjadi kode native dengan Nuitka setiap ada pembaruan. Semua versi membutuhkan Windows 10 atau 11 dan aplikasi desktop Discord yang terbuka dan sudah login.

Versi lama (v1.2 ke atas) ada di halaman [Releases](../../releases), dan [CHANGELOG.md](CHANGELOG.md) mencantumkan perubahan tiap versi.

### Kalau antivirus memblokirnya

Itu false positive. Aplikasi ini tidak ditandatangani secara digital, dan ia menjalankan program kecil dengan nama-nama game supaya Discord mendeteksinya, yang terlihat seperti perilaku malware. Itu sebabnya Windows Defender dan antivirus lain kadang menandainya. Seluruh kodenya ada di repositori ini, dan GitHub Actions membuat setiap unduhan dari kode tersebut.

Di VirusTotal, 2 dari 65 mesin antivirus menandai ZIP v1.6 ([hasil](https://www.virustotal.com/gui/file/37f3bad70830aae5448a23d47cc29bb6f1061243d5a3eb855670e8cafdf56d49)), sedangkan 19 dari 71 menandai EXE tunggal, termasuk Microsoft Defender sebagai `Trojan:Win32/Wacatac.B!ml` ([hasil](https://www.virustotal.com/gui/file/e830a56d10b3c42b3c83cbb263a6e2a84ea7968bb409c43970a57cdd1b86bf0a)).

- Pakai versi ZIP. Antivirus jauh lebih jarang menandainya dibanding EXE tunggal.
- Kalau Windows Security menghapus file-nya, buka **Windows Security → Virus & threat protection → Protection history**, pilih entrinya, lalu **Actions → Allow on device**, kemudian unduh lagi.
- Kalau muncul **Windows protected your PC** saat membukanya, klik **More info → Run anyway**.
- Kamu juga bisa memakai versi Python, yang menjalankan kode sumbernya langsung.

## Cara pakai

1. Buka `DiscordBadgeIdler.exe` (atau `start.bat`).
2. Kalau ada yang kurang atau tidak berfungsi, klik **Check & repair** di tab Help (lihat di bawah).
3. Tab **Game hours**: klik *Start hours mode*. Setelah sekitar 30 detik, pastikan Discord menampilkan "Playing …" (atau lihat Discord Settings → Registered Games). Kalau tidak muncul, klik *Not detected by Discord? Switch game* (kamu bisa kembali dengan *Previous game*).
4. Tab **Games played**: isi jumlah game yang sekarang tampil di Discord dan targetmu, lalu klik *Start games-played mode*.
5. Tab **Streaming**: klik *Open stream window*, lalu bagikan jendela itu di voice channel. Jam streaming hanya dihitung selama ada yang menonton.

### Opsi

- **Run at once (eksperimental):** menjalankan sampai 100 game tiruan sekaligus. Kalau Discord menghitung tiap game secara terpisah, jam bermain akan bertambah lebih cepat. Ini belum terkonfirmasi, jadi bandingkan badge-mu setelah sehari.
- Menu **Show** di daftar game: *All games*, *Opened before*, *Never opened*, atau *New games*. Pilihan acak, termasuk game tambahan untuk *Run at once*, mengikuti menu ini. Mode games-played selalu memakai game yang belum pernah dibuka aplikasi.
- **Search (pencarian):** ketik di kotak pencarian di atas daftar game mana pun. Huruf besar/kecil, aksen, dan tanda baca tidak berpengaruh, urutan kata juga tidak, dan kamu bisa mencari lewat nama exe atau ID game. Salah ketik sedikit tetap ketemu. Tekan **Enter** untuk memilih hasil pertama, **↓** untuk pindah ke daftar, **Esc** untuk menghapus teks.
- **Previous game:** di tab Game hours, *Previous game* kembali ke game yang baru saja diganti oleh *Switch game* (sampai 50 langkah) dan menghapus tanda "not detected" miliknya.
- **Tab History:** menampilkan semua game yang pernah kamu pakai beserta kapan terakhir dipakai, berapa kali, dan total waktunya. Cari atau urutkan, lalu klik dua kali sebuah game (atau klik *Use this game*) untuk berganti ke game itu. *Clear history* mengosongkan daftar tetapi tanda "opened" tetap ada.
- **New games:** daftar game memperbarui dirinya setiap hari, bahkan saat aplikasi tetap terbuka. Kalau Discord menambah game, aplikasi memberi tahu game mana saja dan menandainya dengan ★ selama 14 hari.
- **Open this app when Windows starts** dan **Start hours mode when the app opens:** idle berlanjut sendiri setelah restart.
- **Stop automatically after N hours of idling** (tab Game hours): mode jam berhenti sendiri setelah idle selama itu, dan Windows bisa tidur lagi. Waktu saat Discord tertutup tidak dihitung. Kalau kamu menyalakan atau mengubahnya saat mode jam berjalan, hitung mundur dimulai dari saat itu.
- Selama idle, aplikasi mencegah Windows tidur dengan sendirinya. Layar tetap boleh mati.
- **Open Discord** (di sebelah status Discord) membuka aplikasi Discord untukmu. Kalau kamu mulai idle saat Discord tertutup, aplikasi menawarkan untuk membukanya.

### Check & repair

Tombol **Check & repair** di tab Help memeriksa semua yang dibutuhkan aplikasi dan memperbaiki yang bisa diperbaiki:

- folder data bisa ditulisi;
- runner game tiruan ada (dibuat ulang kalau hilang) dan uji peluncuran berhasil, yang bisa mendeteksi pemblokiran antivirus atau Smart App Control;
- daftar game sudah dimuat (diunduh ulang kalau belum);
- Discord terpasang dan berjalan (aplikasi menawarkan untuk membukanya, atau membuka halaman unduhan kalau belum terpasang).

Kalau aplikasi crash, error-nya ditampilkan di jendela pop-up dan detailnya disimpan ke `crash_log.txt` di folder data. `start.bat` versi Python juga menyimpan error saat startup ke `last_error.txt`.

File aplikasi (exe tiruan, cache daftar game, pengaturan, dan log) disimpan di `%LOCALAPPDATA%\DiscordBadgeIdler`.

## Keterbatasan

- Waktu tidak bisa dipercepat. Satu jam idle tetap satu jam; dari 2.000 ke 5.000 jam butuh sekitar 125 hari jika berjalan 24/7.
- Jam streaming membutuhkan penonton sungguhan. Aplikasi ini tidak mengotomatiskan akun Discord, karena self-bot melanggar aturan Discord.
- Progres badge bisa butuh sampai sehari untuk diperbarui.
- Discord bisa mengubah cara deteksi kapan saja, jadi tidak ada jaminan waktunya dihitung.

## Disclaimer

Memalsukan aktivitas game bisa melanggar Ketentuan Layanan Discord dan dapat menyebabkan badge direset atau tindakan terhadap akunmu. Gunakan dengan risikomu sendiri. Proyek ini tidak berafiliasi dengan, dan tidak didukung oleh, Discord.

## Lisensi

[Lisensi MIT](LICENSE)

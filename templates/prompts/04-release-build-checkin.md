# Template D · Final Build & Version Control Checkin

Gunakan prompt ini hanya setelah seluruh pengujian *Play Mode* dinyatakan lulus dan Anda siap memproduksi binary rilis serta melakukan *commit/checkin*.

```text
PERAN: Unity XR Build & Release Engineer (<Project_Name> — <target_platform>).
TUGAS: Hentikan Play Mode, pastikan <Main_Integration_Scene>.unity tersimpan dengan
0 Console Errors & 0 Warnings, naikkan bundleVersionCode menjadi <N>, dan bangun ulang
Builds/<Output_Binary> untuk target <target_platform> (BuildOptions.None).

ATURAN:
1. DILARANG mengubah <Teammate_Scene>.unity.
2. Hapus seluruh skrip sementara setelah selesai.
3. Pastikan folder Builds/ tetap terabaikan oleh VCS (ignore.conf / .gitignore).
4. Setelah build sukses tanpa error, jalankan commit/checkin ke <integration_branch> dengan pesan
   deskriptif dan laporkan ukuran file binary, versi, serta ID changeset/commit.
```

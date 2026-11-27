# Template C · Pengujian Otomatis Play Mode (End-to-End QA)

Gunakan prompt ini untuk memverifikasi alur gameplay, transisi state, audio 3D, dan fungsi *Restart/Reset* secara otomatis di *Play Mode*.

```text
PERAN: Unity XR QA & Gameplay Automation Engineer (<Project_Name>).
TUGAS: Lakukan verifikasi end-to-end seluruh alur gameplay pada
Assets/_Core_Dev/Scene/<Main_Integration_Scene>.unity di Play Mode.

LANGKAH UJI:
1. Pastikan Play Mode berhenti, bersihkan Console, lalu jalankan Play Mode.
2. Simulasikan berurutan: Tahap Awal (SOP/Menu) -> Kondisi Gagal/Peringatan -> Kondisi Lengkap/Lolos
   -> Mekanik Utama -> Evaluasi Akhir -> Fungsi Restart/Reset.
3. Verifikasi setiap status state, audio 3D (Spatial Blend = 1.0f), dan UI ter-reset ke kondisi awal.
4. Pastikan 0 Console Errors & 0 Warnings selama Play Mode dan setelah kembali ke Edit Mode.
5. Hapus seluruh skrip uji sementara dan laporkan hasil per tahap secara ringkas.
```

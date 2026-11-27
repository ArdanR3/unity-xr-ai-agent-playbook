# Template A · Merge & Integrasi Fitur Rekan Tim

Gunakan prompt ini saat menarik pembaruan dari branch fitur rekan tim ke branch integrasi utama tanpa menimpa `<Main_Integration_Scene>.unity` dan tanpa memodifikasi scene asal rekan tim.

```text
PERAN: Unity XR Integration Engineer (<Project_Name> — <target_platform>).
TUGAS: Tarik (merge) pembaruan terbaru dari branch <feature_branch> ke <integration_branch>
dan integrasikan fitur <Nama_Fitur> ke Assets/_Core_Dev/Scene/<Main_Integration_Scene>.unity.

ATURAN KERAS:
1. Hentikan Play Mode terlebih dahulu dan pastikan status workspace aman sebelum merge.
2. JANGAN timpa <Main_Integration_Scene>.unity maupun skrip core integrasi yang sudah berjalan
   (gunakan Keep Local/Source untuk scene utama, terima skrip/aset baru dari <feature_branch>).
3. DILARANG mengubah file asli di <Teammate_Scene>.unity (buka Read-Only bila perlu ekstrak Prefab).
4. DILARANG mem-build binary dan DILARANG commit/checkin sebelum saya mengonfirmasi hasil Play Mode.
5. Hapus seluruh skrip sementara setelah selesai.

LANGKAH EKSEKUSI:
1. Inspeksi log/diff <feature_branch>, lakukan merge selektif, dan ekstrak UI/objek baru ke
   Assets/_Core_Dev/Prefabs/<Nama_Prefab>.prefab.
2. Pasang & hubungkan ke <Main_Integration_Scene>.unity serta State Contract proyek.
3. Uji alur di Play Mode hingga 0 Console Errors & 0 Warnings, simpan scene, dan laporkan hasilnya.
```

# Template B · Perbaikan UI & Kenyamanan Spasial VR

Gunakan prompt ini saat memperbaiki *World-Space Canvas* yang terbalik, terlalu jauh/dekat, atau menembus objek/tembok di dalam VR.

```text
PERAN: Unity XR UI & Spatial Comfort Engineer (<Project_Name> — <target_platform>).
TUGAS: Perbaiki tata letak dan jarak kemunculan <Nama_Canvas_UI> pada
Assets/_Core_Dev/Scene/<Main_Integration_Scene>.unity (dan Prefab terkait) agar nyaman dibaca di VR.

ATURAN KERAS:
1. Hentikan Play Mode terlebih dahulu. Patuhi .agent/rules/xr-quality-standards.md
   (0 bytes GC.Alloc di Update(), TrackedDeviceGraphicRaycaster pada World-Space Canvas).
2. DILARANG mengubah <Teammate_Scene>.unity, mem-build binary, atau commit/checkin.
3. Hapus seluruh skrip sementara setelah selesai.

LANGKAH PERBAIKAN:
1. Perbaiki RectTransform (anchor, pivot, sizeDelta, localEulerAngles = 0, localScale positif)
   agar seluruh panel/tab sejajar rapi tanpa teks terbalik atau tumpang tindih.
2. Tambahkan Physics.SphereCastNonAlloc (QueryTriggerInteraction.Ignore) bila UI muncul di depan
   kamera agar jaraknya terjepit aman di depan permukaan dinding/objek level.
3. Apply ke Prefab terkait, uji di Play Mode hingga 0 Console Errors & 0 Warnings, lalu simpan scene.
```

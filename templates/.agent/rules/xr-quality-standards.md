# XR & Unity Quality Standards (`.agent/rules/xr-quality-standards.md`)

> Salin file ini ke `.agent/rules/xr-quality-standards.md` di root proyek Unity Anda agar AI Coding Agent otomatis mematuhi standar performa XR, isolasi scene, dan kebersihan workspace di setiap sesi.

---

## 1. Scene Isolation & Version Control Guardrails
- **Read-Only Teammate Scenes:** Perlakukan seluruh scene fitur rekan tim (`Assets/_Workspaces/**/Scene/*.unity`) sebagai **Read-Only**. Dilarang menyimpan atau memodifikasi file `.unity` milik rekan tim.
- **Hub Integration:** Seluruh *wiring*, penyesuaian posisi, dan integrasi akhir hanya dilakukan pada `<Main_Integration_Scene>.unity` melalui ekstraksi **Prefab** ke `Assets/_Core_Dev/Prefabs/`.
- **Stop Play Mode First:** Selalu pastikan Unity Editor berada di **Edit Mode** sebelum menyunting skrip, prefab, atau scene.
- **No Unapproved Build/Checkin:** Dilarang menjalankan `BuildPipeline.BuildPlayer` atau melakukan *commit/checkin* sebelum seluruh uji *Play Mode* lulus `0` Errors & `0` Warnings dan disetujui oleh operator.

---

## 2. Frame Budget, Render Pipeline & Project Profile Adaptation
Sesuaikan parameter di bawah ini berdasarkan target platform proyek Unity Anda:

| Profil Proyek | Target Frame Rate | UI & Raycaster | Fokus Optimasi Utama |
| :--- | :--- | :--- | :--- |
| **Standalone XR / Mobile VR (Quest / Pico)** | `72–90 FPS` (`<= 11.1–13.9 ms`) | `TrackedDeviceGraphicRaycaster` (World-Space) | `Single Pass Instanced`, `0 bytes GC.Alloc` ketat, `Spatial Blend = 1.0f`. |
| **PC / Console 3D (URP / HDRP)** | `60–120 FPS` | `GraphicRaycaster` / UI Toolkit | *Draw Call Batching*, *Occlusion Culling*, dan *Object Pooling*. |
| **Mobile 2D / Casual** | `60 FPS` | `GraphicRaycaster` (Screen-Space) | *Sprite Atlas*, hemat *overdraw*, dan nol alokasi memori di `Update()`. |

- **Lighting & Shadows:** Untuk target Mobile/XR, batasi maksimal `1` *Directional Light* dengan *realtime shadow*; seluruh lampu tambahan wajib *Baked* atau *Mixed* tanpa *realtime shadow*.

---

## 3. Memory & GC Discipline (`0 bytes GC.Alloc`)
- **Zero Allocation in Hot Loops:** Dilarang memanggil `GetComponent`, `FindFirstObjectByType`, `GameObject.Find`, LINQ (`.Where`, `.Select`, `.ToList`), penggabungan string (`+` atau `$""`), `new List<>()`, atau `foreach` pada koleksi non-struct di dalam `Update()`, `FixedUpdate()`, dan `LateUpdate()`.
- **Cache in `Awake()` / `Start()`:** Simpan seluruh referensi `Transform`, `Renderer`, `Collider`, `Camera`, dan `AudioSource` saat inisialisasi.
- **Dynamic Material Changes:** Gunakan `MaterialPropertyBlock` (`renderer.GetPropertyBlock` / `SetPropertyBlock`) untuk mengubah warna, emisi, atau progres shader — dilarang mengakses `renderer.material` saat runtime karena membuat instance material baru.
- **Non-Alloc Physics:** Gunakan `Physics.RaycastNonAlloc`, `Physics.SphereCastNonAlloc`, dan `Physics.OverlapSphereNonAlloc` dengan array buffer yang sudah dialokasikan di awal.

---

## 4. Spatial UI, Comfort & 3D Audio
- **World-Space Canvas:** Seluruh *World-Space Canvas* wajib memakai `TrackedDeviceGraphicRaycaster` (XR Interaction Toolkit) dengan *scale* positif dan `localEulerAngles = Vector3.zero` yang menghadap kamera secara ergonomis.
- **Obstacle Clamping:** UI yang mengikuti pandangan atau muncul di depan pemain wajib menggunakan `Physics.SphereCastNonAlloc(..., QueryTriggerInteraction.Ignore)` agar tidak menembus dinding atau objek level.
- **Spatial Audio:** Seluruh `AudioSource` efek dunia nyata wajib memiliki `spatialBlend = 1.0f` dengan kurva *logarithmic rolloff*.
- **Contract-Based Reset:** Modul gameplay wajib *subscribe* ke event reset sesi di `OnEnable()` dan *unsubscribe* di `OnDisable()` agar fitur *Restart* me-reset state, audio, dan visual secara deterministik.

---

## 5. Scratch Hygiene & Verification
- **Verify-First:** Setelah perubahan skrip atau scene, jalankan pengujian *Play Mode* otomatis dan pastikan **`0` Console Errors** serta **`0` Warnings** baik selama *Play Mode* maupun setelah kembali ke *Edit Mode*.
- **No Leftover Test Scripts:** Skrip editor atau pengujian sementara harus dieksekusi di luar `Assets/` atau segera dihapus dari `Assets/Editor/` sebelum *build* dan *commit*.

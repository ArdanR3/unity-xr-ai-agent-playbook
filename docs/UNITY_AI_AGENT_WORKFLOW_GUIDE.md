# Panduan Standar Operasional: Kolaborasi Proyek Unity & XR dengan AI Agent

Dokumen ini merupakan referensi standar operasional (*Standard Operating Procedure*) untuk kolaborasi pengembangan proyek **Unity & XR** (VR/AR) menggunakan **AI Coding Agent** (seperti Google Antigravity + Unity MCP) dalam tim multi-developer. Seluruh alur dirancang agar integrasi lintas *branch*, pengujian otomatis di *Play Mode*, hingga *release build* berjalan deterministik, aman dari konflik *Scene*, dan memenuhi standar performa *target hardware*.

---

## 1. Filosofi & Arsitektur Kerja Tim (*Hub-and-Spoke / Scene Isolation*)

File `.unity` (Scene) adalah berkas YAML berukuran besar yang sangat rentan mengalami *merge conflict* apabila disunting oleh dua orang atau agen secara bersamaan. Oleh karena itu, proyek wajib menerapkan arsitektur **Hub-and-Spoke (Isolasi Scene)**:

| Peran Zona | Lokasi Contoh | Hak Akses | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| **Main Integration Scene** (*Hub*) | `Assets/_Core_Dev/Scene/<Main_Integration_Scene>.unity` | *Integration Lead* / AI Agent saat sesi integrasi | Scene produksi utama tempat seluruh modul fitur, UI, audio, dan *XR Rig* digabungkan serta diuji *end-to-end*. |
| **Workspace / Feature Scene** (*Spoke*) | `Assets/_Workspaces/<Feature_Module>/Scene/<Teammate_Scene>.unity` | Pemilik fitur masing-masing | Tempat developer mengembangkan dan menguji modul secara terisolasi sebelum ditarik ke integrasi utama. |
| **Shared Core & Prefabs** | `Assets/_Core_Dev/Prefabs/`, `Assets/_Core_Dev/Scripts/` | Bersama (*Contract-Based*) | Menyimpan *Prefab* hasil ekstraksi, *Singleton/State Contract*, *Shader*, dan skrip utilitas lintas modul. |

> [!IMPORTANT]
> **Aturan Emas *Read-Only*:**
> 1. **Dilarang Memodifikasi Scene Rekan Tim:** AI Agent **wajib** memperlakukan `<Teammate_Scene>.unity` sebagai sumber *Read-Only* (hanya baca). Segala bentuk *fix*, penyesuaian posisi, atau *wiring* dilakukan hanya pada `<Main_Integration_Scene>.unity`.
> 2. **Ekstraksi ke Prefab:** Untuk membawa UI, objek interaktif, atau sistem gameplay baru dari `<Teammate_Scene>.unity` ke scene utama, agen AI wajib membuka scene rekan tim secara aditif/baca-saja, mengekstrak objek menjadi **Prefab** di `Assets/_Core_Dev/Prefabs/`, lalu menutup scene asal tanpa menyimpan perubahan apa pun.

---

## 2. Anatomi & Aturan Pembuatan Prompt Efektif (*Prompt Engineering* untuk Unity Agent)

Instruksi yang ambigu membuat agen AI menebak-nebak arsitektur atau menyentuh file yang tidak semestinya. Gunakan **Template 5 Blok Wajib** pada setiap *prompt*:

```text
1. PERAN & KONTEKS TEKNIS:
   Unity <Unity_Version> (<Render_Pipeline>), target <target_platform>
   (mis. Mobile VR Standalone / Single Pass Instanced / PCVR), proyek <Project_Name>.

2. TUJUAN SPESIFIK & TERUKUR:
   Satu fokus fitur atau perbaikan pada Assets/_Core_Dev/Scene/<Main_Integration_Scene>.unity
   dan skrip terkait (sebutkan perilaku awal -> aksi -> hasil akhir).

3. ATURAN KERAS / GUARDRAILS:
   - Hentikan Play Mode terlebih dahulu sebelum menyunting aset/scene.
   - Patuhi .agent/rules/xr-quality-standards.md (0 bytes GC.Alloc di Update(), caching di Awake()).
   - DILARANG mengubah <Teammate_Scene>.unity.
   - DILARANG mem-build binary atau menjalankan commit/checkin sebelum konfirmasi Play Mode.
   - Hapus seluruh skrip uji sementara setelah selesai.

4. LANGKAH EKSEKUSI BERTAHAP:
   - Langkah 1 (Inspeksi): Periksa hirarki objek, collider, dan referensi script terkait.
   - Langkah 2 (Implementasi): Perbarui script, material/shader, dan wiring di scene utama.
   - Langkah 3 (Verifikasi): Jalankan uji otomatis di Play Mode untuk semua skenario.

5. FORMAT LAPORAN & DEFINITION OF DONE:
   - 0 Console Errors & 0 Warnings saat Play Mode maupun kembali ke Edit Mode.
   - Simpan <Main_Integration_Scene>.unity dan laporkan hasil dengan ringkasan metrik uji.
```

### Perbandingan *Prompt Buruk* vs *Prompt Baik*

| Aspek | *Prompt Buruk* (Terlalu Vague) | *Prompt Baik* (Presisi & Aman) |
| :--- | :--- | :--- |
| **Kejelasan Target** | *"Tolong benerin pintu scannernya biar bagus."* | *"Perbarui `ScannerGate.cs` pada `<Main_Integration_Scene>.unity` agar laser diam di `Y_top` saat standby, menyapu 1 siklus (`1.35s`) saat `OnTriggerEnter`, lalu kembali standby saat `OnTriggerExit`."* |
| **Batasan File** | Tidak ada batasan (*risiko scene rekan tim ikut tersimpan*). | *"DILARANG mengubah `<Teammate_Scene>.unity`, jangan build atau checkin dulu."* |
| **Standar Performa** | Agen bisa memakai `GetComponent`/`Find` di `Update()`. | *"Patuhi `0 bytes GC.Alloc` di `Update()`, gunakan `MaterialPropertyBlock`, dan `Spatial Blend = 1.0f`."* |
| **Bukti Selesai** | *"Coba cek sudah jalan belum."* | *"Uji 3 kondisi di Play Mode (Standby, Gagal, Lolos) hingga `0` Console Errors & `0` Warnings, lalu hapus skrip sementara."* |

---

## 3. Protokol Inisialisasi Proyek & Standar Kualitas (`.agent/rules/`)

Sebelum memulai kolaborasi, buat file aturan permanen di `.agent/rules/` (lihat starter template di [templates/.agent/rules/xr-quality-standards.md](../templates/.agent/rules/xr-quality-standards.md)) agar AI Agent otomatis mematuhi standar teknis proyek di setiap sesi tanpa perlu diulang di setiap *prompt*.

> [!WARNING]
> **Disiplin Memori XR (`0 bytes GC.Alloc`):**
> - Dilarang memanggil `GetComponent`, `FindFirstObjectByType`, `GameObject.Find`, LINQ, penggabungan string (`+`), atau alokasi array/list baru di dalam `Update()`, `FixedUpdate()`, dan `LateUpdate()`.
> - Wajib melakukan *caching* referensi (`Transform`, `Renderer`, `Camera.main`, `AudioSource`) di `Awake()`/`Start()`, menggunakan `MaterialPropertyBlock` untuk perubahan warna/emisi dinamis, dan *Object Pooling* atau `Physics.*NonAlloc` untuk *raycast/spherecast*.

### Poin Wajib Lain dalam `.agent/rules/`
- **Anggaran Frame & Render Pipeline:** Tetapkan target FPS (`72 FPS` / `<= 13.9 ms/frame` atau `90 FPS`), mode render XR (`Single Pass Instanced`), batas *draw calls*, serta aturan *lighting/shadow* (maksimal 1 `Directional Light` dengan *realtime shadow*, sisanya *Baked*).
- **Ergonomi & Audio Spasial XR:** Seluruh *World-Space Canvas* wajib memakai `TrackedDeviceGraphicRaycaster` dan *obstacle clamping* (`SphereCastNonAlloc`). Seluruh sumber audio efek dunia nyata wajib menggunakan `Spatial Blend = 1.0f` dengan kurva *rolloff* logaritmik.
- **Kebersihan Skrip Sementara (*Scratch Hygiene*):** Skrip editor/uji satu kali pakai harus disimpan di direktori *scratch* di luar `Assets/`, atau bila harus berada sementara di `Assets/Editor/`, wajib dihapus sebelum *build* dan *checkin*.

---

## 4. Alur Kerja Integrasi & Merge Lintas Branch (Git / PlasticSCM)

Menarik fitur rekan tim dari `<feature_branch>` ke *branch* integrasi utama (`<integration_branch>`) harus mengikuti prosedur berikut:

```text
[<feature_branch>] ──(Inspeksi & Merge Selektif)──> [<integration_branch>]
      │                                                    │
      ├─ Terima: Skrip & Aset Baru                         ├─ Pertahankan: <Main_Integration_Scene>.unity (Keep Local)
      └─ Ekstrak (Read-Only): UI / Prefab ─────────────────┴─> Pasang Prefab + Sinkronkan Contract
```

### Langkah Aman Lintas Branch
1. **Pre-Merge Check:** Hentikan *Play Mode* di Unity Editor (`Edit Mode` aktif) dan pastikan status *workspace* bersih (`git status` / `cm status`).
2. **Strategi Resolusi Konflik:** Untuk `<Main_Integration_Scene>.unity` dan skrip *core* integrasi yang sedang aktif, selalu pilih **Keep Local / Source** agar *wiring* yang sudah stabil tidak tertimpa. Terima seluruh skrip fitur baru, model 3D, *prefab*, dan aset pendukung dari `<feature_branch>`.
3. **Teknik *Prefab Extraction / Transplant*:** Buka `<Teammate_Scene>.unity` secara aditif (*Read-Only*), simpan objek induknya sebagai *Prefab* ke `Assets/_Core_Dev/Prefabs/`, tutup scene rekan tim tanpa menyimpan, lalu *instantiate* *Prefab* tersebut ke `<Main_Integration_Scene>.unity`.
4. **Perlindungan *Contract / Interface* Antar-Skrip:** Hubungkan antar-modul melalui satu *State Contract* terpusat (misal `SessionState` atau *ScriptableObject Event Channel*). Berlangganan (*subscribe*) pada event `OnSessionReset` di `OnEnable()` dan lepas (`unsubscribe`) di `OnDisable()` agar fitur *Restart* otomatis me-reset seluruh modul secara serentak.

---

## 5. Siklus Pengujian Otomatis, *Debugging* Visual & Validasi *Play Mode*

> [!TIP]
> **Prinsip Verify-First:** Jangan mengandalkan pengecekan manual semata untuk regresi logika. Minta AI Agent mensimulasikan seluruh skenario di *Play Mode* sampai `0` Console Errors & `0` Warnings sebelum Anda menekan tombol Build.

### Siklus Verify-First dengan AI Agent
1. **Susun Skrip Uji Sementara:** Minta agen AI mengeksekusi skrip pengujian *Play Mode* otomatis yang menyentuh seluruh titik alur secara berurutan (mis. *Stage 1 -> Stage 2 -> Stage 3 -> Reset*).
2. **Validasi Metrik & Console:** Pastikan seluruh asersi skenario bernilai `True` dan periksa log konsol Unity hingga **`0` Console Errors** & **`0` Warnings**.
3. **Hapus Skrip Uji:** Segera bersihkan file skrip sementara begitu verifikasi lulus.

### Cara Melaporkan Bug Visual / UX Spasial ke AI Agent
- **Sertakan Screenshot Ganda:** Lampirkan tangkapan layar **Scene View** (menunjukkan posisi *collider*, *gizmos*, dan arah sumbu) sekaligus **Game View** (menunjukkan sudut pandang mata pemain).
- **Jelaskan Posisi Relatif terhadap Pemain:** Sebutkan apakah objek/UI muncul terbalik `180°`, terlalu tinggi/rendah, menembus dinding/objek level, atau menghalangi jangkauan tangan/ray.
- **Definisikan *Progressive Signposting* yang Diinginkan:**
  - Gunakan **Highlight Outline** (*inverted-hull shader* ramah *Single Pass Instanced*) pada objek asli alih-alih menumpuk kubus/beacon besar yang menutupi objek target.
  - Gunakan **Auto-Docking Drop Zone** (zona trigger tipis dengan cincin hologram lantai + animasi otomatis) untuk interaksi presisi berulang (seperti memegang tuas/alat, memasang item ke slot, atau menuang cairan).

---

## 6. Checklist Rilis Final (*Build Binary* & *Version Control Checkin*)

> [!IMPORTANT]
> Sebelum menghasilkan *build* rilis (`.apk` / `.exe`) dan mengirim perubahan ke *repository*, pastikan seluruh butir berikut terpenuhi:

- [ ] **Play Mode Berhenti:** Editor berada di *Edit Mode* dan seluruh perubahan scene & prefab sudah tersimpan.
- [ ] **Zero-Bug Console:** `0` Console Errors dan `0` Console Warnings setelah kompilasi ulang (*recompile*) maupun uji *Play Mode* terakhir.
- [ ] **Isolasi Scene Rekan Tim:** Tidak ada perubahan tidak disengaja pada `<Teammate_Scene>.unity`.
- [ ] **Kebersihan Workspace:** Seluruh skrip uji sementara sudah dihapus dan folder output build (`Builds/`, `*.apk`) terdaftar di `.gitignore` / `ignore.conf`.
- [ ] **Naikkan Versi Build:** `PlayerSettings.<Platform>.bundleVersionCode` dinaikkan (`+1`) agar instalasi baru dapat menimpa versi sebelumnya di perangkat target.

```text
1. Stop Play Mode
2. Save All Modified Prefabs & <Main_Integration_Scene>.unity
3. Increment Version Code (+1)
4. Run BuildPipeline.BuildPlayer (<target_platform>, BuildOptions.None)
5. Verify Output Binary Size & 0 Console Errors
6. Clean Temporary / Scratch Scripts
7. Verify VCS Status (pastikan Builds/ terabaikan) -> Commit / Checkin ke <integration_branch>
```

---

## 7. Koleksi Template Prompt Siap Pakai

Seluruh template *copy-paste* tersedia terpisah di folder `templates/prompts/`:
- [Template A: Merge & Ekstraksi Prefab](../templates/prompts/01-merge-and-integration.md)
- [Template B: Perbaikan UI & Kenyamanan VR](../templates/prompts/02-spatial-ui-comfort.md)
- [Template C: Pengujian Otomatis Play Mode](../templates/prompts/03-playmode-e2e-qa.md)
- [Template D: Final Build & Version Control](../templates/prompts/04-release-build-checkin.md)

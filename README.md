# Unity & XR AI Agent Workflow Playbook

**Standard Operating Procedure (SOP), aturan arsitektur, dan koleksi prompt *copy-paste* universal untuk membangun proyek Unity (PC/Console 3D, Mobile/2D, maupun XR/VR/AR) bersama AI Coding Agent — tanpa konflik YAML `.unity` dan tanpa *frame drop*.**

> [!NOTE]
> **100% Universal untuk Semua Versi & Genre Unity:** Arsitektur inti di playbook ini (**Hub-and-Spoke Scene Isolation**, **Contract-Based State**, **5-Block Prompt Template**, dan **Verify-First Play Mode**) berlaku penuh untuk seluruh proyek Unity—mulai dari game PC/Console 3D, Mobile 2D/Casual, hingga simulasi XR/VR/AR. Target performa spesifik tinggal disesuaikan melalui tabel adaptasi di bawah.

[![Unity](https://img.shields.io/badge/Unity-2022.3%20%2F%206%2B-000000?style=flat-square&logo=unity)](https://unity.com/)
[![OpenXR](https://img.shields.io/badge/OpenXR-VR%20%2F%20AR-60a5fa?style=flat-square)](https://www.khronos.org/openxr/)
[![AI Coding Agent](https://img.shields.io/badge/AI%20Coding%20Agent-Workflow%20SOP-facc15?style=flat-square)](#)
[![Unity MCP Ready](https://img.shields.io/badge/Unity%20MCP-Ready-86efac?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-c4b5fd?style=flat-square)](LICENSE)

---

## Why This Playbook? (Problem vs Solution)

Menggunakan AI Coding Agent di proyek Unity multi-developer sering menimbulkan masalah khas yang tidak terjadi di proyek web biasa. Playbook ini menyelesaikan 3 sumber kegagalan utamanya:

| Masalah Klasik Tim Unity + AI | Solusi di Playbook Ini |
| --- | --- |
| **Konflik File Scene (`.unity` YAML)** saat dua developer atau AI menyentuh scene yang sama. | **Hub-and-Spoke Scene Isolation:** Scene rekan tim (`<Teammate_Scene>.unity`) diperlakukan *Read-Only*; fitur diekstrak menjadi **Prefab** lalu dipasang di `<Main_Integration_Scene>.unity`. |
| **Frame Drop & Stutter** akibat AI memanggil `GetComponent`, `Find`, LINQ, atau `renderer.material` di `Update()`. | **Starter Rule `.agent/rules/`:** Mengunci standar `0 bytes GC.Alloc` di *hot loop*, *caching* di `Awake()`, `MaterialPropertyBlock`, dan target frame budget sesuai platform. |
| **Perubahan Liar Tanpa Verifikasi** yang baru ketahuan rusak saat binary `.apk` sudah selesai di-build. | **Siklus Verify-First:** Wajib menghentikan *Play Mode* sebelum edit, menjalankan pengujian otomatis di *Play Mode* hingga `0` Console Errors & `0` Warnings, lalu menghapus skrip uji sementara sebelum build. |

---

## Project Profile Adaptation (XR vs PC/Console vs Mobile/2D)

Gunakan arsitektur **Hub-and-Spoke** dan **Verify-First** secara identik di semua proyek, lalu sesuaikan parameter render & UI berikut berdasarkan target platform Anda:

| Profil Proyek | Target Frame Rate | UI & Raycaster | Fokus Optimasi Utama |
| :--- | :--- | :--- | :--- |
| **Standalone XR / Mobile VR (Quest / Pico)** | `72–90 FPS` (`<= 11.1–13.9 ms`) | `TrackedDeviceGraphicRaycaster` (World-Space) | `Single Pass Instanced`, `0 bytes GC.Alloc` ketat di `Update()`, `Spatial Blend = 1.0f`, `SphereCastNonAlloc`. |
| **PC / Console 3D (URP / HDRP)** | `60–120 FPS` | `GraphicRaycaster` / UI Toolkit | *Draw Call Batching* (SRP Batcher / GPU Instancing), *Occlusion Culling*, dan *Object Pooling*. |
| **Mobile 2D / Casual** | `60 FPS` | `GraphicRaycaster` (Screen-Space) | *Sprite Atlas*, hemat *overdraw* transparan, dan hindari alokasi memori di `Update()`. |

---

## Arsitektur Hub-and-Spoke Scene Isolation

![Hub-and-Spoke Unity Scene Isolation Architecture](docs/assets/hub-and-spoke-architecture.svg)

### Siklus Kerja Harian AI Agent

```mermaid
flowchart LR
  A["1. Stop Play Mode & Cek Workspace"] --> B["2. Baca Rules (.agent/rules/)"]
  B --> C["3. Ekstrak Prefab (Teammate Scene Read-Only)"]
  C --> D["4. Integrasi ke Main Scene + State Contract"]
  D --> E["5. Uji Otomatis Play Mode (0 Errors & Warnings)"]
  E --> F{"Lulus?"}
  F -- "Belum" --> D
  F -- "Ya" --> G["6. Hapus Scratch Script & Save Scene"]
  G --> H["7. Build Binary (+1 Version) & Checkin"]
```

---

## Quick Start (2 Menit)

1. **Pasang Aturan Permanen AI:** Salin [`templates/.agent/rules/xr-quality-standards.md`](templates/.agent/rules/xr-quality-standards.md) ke folder `.agent/rules/` di root proyek Unity Anda.
2. **Pilih Template Prompt:** Buka salah satu prompt siap pakai di [`templates/prompts/`](templates/prompts/01-merge-and-integration.md), ganti placeholder `<Project_Name>`, `<Main_Integration_Scene>.unity`, dan `<Teammate_Scene>.unity`, lalu klik *Copy*.
3. **Jalankan Siklus Verify-First:** Minta agen AI mengeksekusi langkah *Inspeksi → Implementasi → Play Mode Verification* hingga `0` Console Errors & `0` Warnings sebelum melakukan build rilis.

---

## Navigasi Dokumen & Template

| File | Deskripsi |
| --- | --- |
| **[docs/UNITY_AI_AGENT_WORKFLOW_GUIDE.md](docs/UNITY_AI_AGENT_WORKFLOW_GUIDE.md)** | Panduan lengkap SOP: filosofi *Hub-and-Spoke*, anatomi prompt 5 blok, strategi merge lintas branch, *debugging* visual VR, dan checklist rilis. |
| **[templates/.agent/rules/xr-quality-standards.md](templates/.agent/rules/xr-quality-standards.md)** | File aturan siap *copy-paste* untuk `.agent/rules/` (matriks adaptasi platform, `0 bytes GC.Alloc`, `MaterialPropertyBlock`, `Spatial Blend = 1.0f`, `SphereCastNonAlloc`). |
| **[templates/prompts/01-merge-and-integration.md](templates/prompts/01-merge-and-integration.md)** | **Template A:** Merge selektif dari `<feature_branch>` dan ekstraksi Prefab tanpa menyentuh `<Teammate_Scene>.unity`. |
| **[templates/prompts/02-spatial-ui-comfort.md](templates/prompts/02-spatial-ui-comfort.md)** | **Template B:** Perbaikan *World-Space Canvas*, `RectTransform`, dan `SphereCastNonAlloc` untuk kenyamanan VR. |
| **[templates/prompts/03-playmode-e2e-qa.md](templates/prompts/03-playmode-e2e-qa.md)** | **Template C:** Pengujian otomatis *end-to-end* di *Play Mode* hingga `0` Errors & `0` Warnings. |
| **[templates/prompts/04-release-build-checkin.md](templates/prompts/04-release-build-checkin.md)** | **Template D:** Final build binary (`.apk`/`.exe`), kenaikan `bundleVersionCode`, dan *checkin* aman. |

---

## Lisensi

Dirilis di bawah lisensi [MIT](LICENSE).

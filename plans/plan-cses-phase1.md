# Plan: CSES Phase 1 — Meeting Accountability + Dashboard Gambaran

> Source PRD: plans/prd-cses-phase1.md

## Architectural decisions

- **Routes**: `/` → redirect ke `/dashboard` | `/dashboard` | `/rapat` | `/rapat/baru` | `/rapat/[id]` | `/action-items`
- **Schema**:
  - `meetings` — id (uuid), title, date, participants (text), agenda (text), decisions (text), risks (text), created_at
  - `action_items` — id (uuid), meeting_id (uuid FK), description, pic, deadline (date), status (enum: belum/proses/selesai), category (text), custom_fields (jsonb), created_at
- **Key models**: Meeting, ActionItem
- **Auth**: Tidak ada di Phase 1 — akses langsung tanpa login
- **Data**: Meeting Notes pakai Supabase. Dashboard pakai dummy data hardcoded.
- **UI**: Desktop-first, Tailwind CSS, sidebar navigation, status warna hijau/kuning/merah
- **Multi-branch**: Kolom `branch_id` disiapkan di schema tapi belum dipakai di UI

---

## Phase 1: Foundation Shell

**User stories**: #9, #10

### What to build

Setup Supabase client, buat layout utama dengan sidebar navigasi (Dashboard | Rapat | Action Items), dan halaman placeholder di setiap route. Semua layer terhubung end-to-end: database schema sudah ada di Supabase, client bisa query, UI menampilkan hasilnya (meski masih kosong).

### Acceptance criteria

- [ ] Supabase client terkonfigurasi dan bisa connect dari Next.js
- [ ] Tabel `meetings` dan `action_items` sudah ada di Supabase dengan schema yang benar
- [ ] Layout dengan sidebar nav tampil di semua halaman
- [ ] Route `/dashboard`, `/rapat`, `/action-items` masing-masing bisa diakses
- [ ] Sidebar menandai halaman aktif
- [ ] Tampilan desktop-first, bersih, profesional

---

## Phase 2: Meeting Notes

**User stories**: #1, #2

### What to build

Form buat rapat baru (judul, tanggal, peserta) plus empat section free text (Agenda, Keputusan, Risiko, Action Items summary). List semua rapat di `/rapat`, klik untuk buka detail rapat di `/rapat/[id]`. Data disimpan ke Supabase.

### Acceptance criteria

- [ ] Form buat rapat baru tersedia di `/rapat/baru`
- [ ] Rapat tersimpan ke Supabase dan muncul di list `/rapat`
- [ ] Halaman detail rapat `/rapat/[id]` menampilkan semua section
- [ ] Section Agenda, Keputusan, Risiko bisa diedit inline
- [ ] List rapat diurutkan terbaru di atas

---

## Phase 3: Action Items per Rapat

**User stories**: #3, #4, #5

### What to build

Di halaman detail rapat, tambahkan panel action items. User bisa tambah action item baru dengan field: deskripsi, PIC, deadline, status, kategori. Status bisa di-toggle inline (Belum → Proses → Selesai). Custom fields dinamis bisa ditambah per action item (key-value, disimpan sebagai JSONB).

### Acceptance criteria

- [ ] Form tambah action item muncul di halaman detail rapat
- [ ] Action item tersimpan ke Supabase dengan semua field
- [ ] Status bisa diubah inline tanpa reload halaman
- [ ] Tombol "+ Tambah Field" memunculkan input key-value baru
- [ ] Custom fields tersimpan dan tampil kembali saat halaman dibuka ulang
- [ ] Kode warna status: Belum (merah), Proses (kuning), Selesai (hijau)

---

## Phase 4: Action Items Global View

**User stories**: #6

### What to build

Halaman `/action-items` menampilkan semua action items dari semua rapat dalam satu tabel. Ada filter by status, kategori, dan PIC. Setiap row menampilkan nama rapat asal sebagai referensi.

### Acceptance criteria

- [ ] Semua action items dari semua rapat tampil di `/action-items`
- [ ] Filter by status berfungsi
- [ ] Filter by kategori berfungsi
- [ ] Filter by PIC berfungsi
- [ ] Nama rapat asal tampil di setiap row
- [ ] Status bisa diubah langsung dari tabel global

---

## Phase 5: Dashboard Gambaran (dummy data)

**User stories**: #7, #8

### What to build

Halaman `/dashboard` dengan tampilan eksekutif menggunakan dummy data hardcoded. Section 1: 5 Star Metrics cards. Section 2: Company Health Score. Section 3: BSC 6 perspektif dengan KPI dan badge warna. Tujuan: tunjukkan visi sistem kepada tim.

### Acceptance criteria

- [ ] 5 Star Metrics tampil sebagai cards: Margin Laba, LTV/CAC, Repeat Rate, Skor Produktivitas, Skor Sistem
- [ ] Setiap card menampilkan nilai, target, dan delta (naik/turun)
- [ ] Company Health Score tampil sebagai progress/gauge visual
- [ ] BSC 6 perspektif tampil dengan 3-4 KPI per perspektif
- [ ] Setiap KPI memiliki badge warna: hijau/kuning/merah
- [ ] Layout profesional, layak ditunjukkan ke tim manajemen

## Problem Statement

Grup DrMetz mengoperasikan 1-3 klinik kecantikan dengan data yang tersebar di berbagai sistem — Jurnal (keuangan), Google Sheets (CRM, operasional, HR), dan laporan pemasaran terpisah. CEO/pemilik kesulitan mendapatkan gambaran terpadu dan memastikan tim mengeksekusi keputusan rapat dengan akuntabel. Saat ini tidak ada sistem untuk mencatat hasil rapat, mendistribusikan action items, dan memantau statusnya secara terpusat.

## Solution

Membangun **Clinic Strategy Execution System (CSES) Phase 1** — sebuah Next.js web app yang berjalan di localhost — yang terdiri dari dua bagian:

1. **Modul Meeting & Accountability**: mencatat notulen rapat terstruktur dan action items dengan penanggung jawab, deadline, status, kategori, dan custom fields dinamis.
2. **Dashboard Gambaran (dummy data)**: tampilan visual eksekutif dan Balanced Scorecard untuk menunjukkan visi sistem kepada tim — menggunakan data dummy yang realistis.

Tidak ada autentikasi di Phase 1. Akses langsung via localhost.

## User Stories

1. Sebagai CEO, saya ingin membuat catatan rapat baru dengan judul, tanggal, dan daftar peserta, agar rapat tercatat dengan rapi.
2. Sebagai CEO, saya ingin mengisi section Agenda, Keputusan, Risiko, dan Action Items dalam format free text per section, agar notulen fleksibel tapi tetap terstruktur.
3. Sebagai CEO/GM, saya ingin menambahkan action item dengan field: deskripsi, penanggung jawab, deadline, status, dan kategori departemen, agar setiap keputusan rapat punya pemilik dan tenggat yang jelas.
4. Sebagai CEO/GM, saya ingin menambahkan custom field tambahan ke action item secara real-time (key-value dinamis), agar bisa menyesuaikan kebutuhan rapat yang berbeda-beda.
5. Sebagai CEO/GM, saya ingin mengubah status action item menjadi Belum / Proses / Selesai, agar progress pelaksanaan bisa dipantau.
6. Sebagai CEO/GM, saya ingin melihat daftar semua action items dari semua rapat dalam satu tampilan, difilter berdasarkan status atau kategori, agar tidak ada yang terlewat.
7. Sebagai CEO, saya ingin melihat dashboard eksekutif dengan 5 metrik bintang (Margin Laba, LTV/CAC, Repeat Rate, Skor Produktivitas, Skor Sistem) dalam tampilan visual yang menarik, agar bisa menunjukkan visi CSES kepada tim.
8. Sebagai CEO, saya ingin melihat Balanced Scorecard 6 perspektif (Financial, Customer, Growth Engine, Operational Excellence, System, Learning & Growth) dengan kode warna hijau/kuning/merah, agar tim memahami kerangka pengukuran kinerja yang akan dipakai.
9. Sebagai CEO, saya ingin navigasi antar halaman yang mudah antara Meeting Notes dan Dashboard, agar penggunaan saat rapat tidak membingungkan.
10. Sebagai CEO, saya ingin tampilan desktop-first yang bersih dan profesional, agar nyaman digunakan saat presentasi ke tim.

## Implementation Decisions

**Tech Stack:**
- Next.js (App Router) + TypeScript + Tailwind CSS
- Supabase sebagai database (PostgreSQL)
- Jalankan di localhost — tidak perlu deploy untuk Phase 1

**Database Schema (Supabase):**
- `meetings` — id, title, date, participants (text), agenda (text), decisions (text), risks (text), created_at
- `action_items` — id, meeting_id (FK), description, pic (penanggung jawab), deadline (date), status (enum: belum/proses/selesai), category (text), custom_fields (jsonb), created_at

**Custom Fields:**
- Disimpan sebagai JSONB di kolom `custom_fields` pada tabel `action_items`
- UI memungkinkan tambah field baru (nama + nilai) secara inline tanpa reload
- Field yang ditambah disimpan per action item (bukan global schema)

**Modul Meeting Notes:**
- Halaman list semua rapat, diurutkan terbaru
- Form buat rapat baru dengan section: Judul, Tanggal, Peserta, Agenda, Keputusan, Risiko
- Setiap section adalah textarea bebas
- Action items dalam rapat bisa ditambah inline

**Modul Action Items Global:**
- Halaman terpisah yang menampilkan semua action items dari semua rapat
- Filter berdasarkan: status, kategori, PIC
- Tampilan tabel desktop

**Dashboard Gambaran (dummy data):**
- Halaman `/dashboard` dengan layout eksekutif
- Section 1: 5 Star Metrics cards (Margin Laba, LTV/CAC, Repeat Rate, Skor Produktivitas, Skor Sistem)
- Section 2: Company Health Score dengan gauge/progress visual
- Section 3: BSC 6 perspektif — setiap perspektif menampilkan 3-4 KPI dengan badge warna
- Semua angka hardcoded sebagai dummy data realistis
- Tidak terhubung ke database

**Navigation:**
- Sidebar atau top nav dengan: Dashboard | Rapat | Action Items

**UI Style:**
- Tailwind CSS dengan palet warna profesional (slate/blue)
- Status warna: hijau (#22c55e), kuning (#eab308), merah (#ef4444)
- Tidak ada animasi kompleks — prioritas kecepatan build

## Out of Scope

- Autentikasi / login (Phase 2)
- Role-based access (CEO/GM/SPV) (Phase 2)
- Integrasi Google Sheets / Jurnal (Phase 2)
- Dashboard dengan data real (Phase 2)
- BSC drill-down ke data detail (Phase 2)
- Modul Manajemen Inisiatif Korporat (Phase 2)
- Mobile/responsive design (Phase 2)
- Deploy ke Vercel / hosting (Phase 2)
- Template rapat per tipe (Phase 3)
- Eskalasi otomatis KPI merah (Phase 3)
- Notifikasi / reminder deadline (Phase 3)

## Further Notes

- Cabang: 1-3 saat ini, desain dengan `branch_id` di schema untuk future-proofing
- Data CRM saat ini di Google Sheets — integrasi Sheets masuk Phase 2
- North Star metric: Margin Laba
- Tema strategis 2026: "Ekosistem Kecantikan Berbasis Referal"
- BSC Grup DrMetz: Financial, Customer Economics, Growth Engine, Operational Excellence, System (Leadership & People), Learning & Growth
- Target selesai Phase 1: hari ini (untuk rapat besok)
- Developer: kombinasi owner sebagai product owner + developer eksekusi

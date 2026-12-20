# Simulasi Anggaran Seroja Melati Putih 2026

> Seluruh isi repo ini adalah perencanaan dan simulasi. Angka adalah asumsi awal, bukan komitmen atau data final.

Budget persiapan 90 hari Eramarindo Corporation (21 Des 2026 – 19 Mar 2027), envelope Rp 2,5 T, kurs Rp 19.000/US$.

| File | Isi |
|---|---|
| `index.html` | Dashboard cashflow: filter, KPI, plan funding per area, donut, S-Curve, Gantt, project timeline, tabel unit rate |
| `app.html` | Dashboard cashflow terhubung ke database Neon dengan login pengguna (email + kata sandi, verifikasi email, peran admin/editor/viewer) |
| `neon-bundle.js` | Pustaka klien Neon (auth dan Data API) yang dibutuhkan `app.html` |
| `neon-schema.sql` | Ringkasan skema database dan kebijakan akses |
| `command-center.html` | Peta modul Enterprise Command Center (ringkasan eksekutif, 25 modul + 5 pelengkap) |
| `Templat-Impor-Dashboard.xlsx` | Templat impor realisasi, pos biaya, dan status ke dashboard (sheet Realisasi, Pos Biaya, Status) |
| `Eramarindo-Budget-90-Hari.xlsx` | Rincian 210 pos biaya dengan rumus unit rate, kontingensi 17,5% dan pajak |

Menampilkan online: aktifkan GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root).

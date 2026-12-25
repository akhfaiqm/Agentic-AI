# Laporan Praktikum Agentic AI: LibFlow AI

- Nama: Akhmad Faiq Mursyidi
- NIM : 24090109
- Repositori: https://github.com/akhfaiqm/Agentic-AI

## Status dan Kendala

API key SumoPod berbayar dan belum tersedia, sehingga semua pengujian lewat chat belum dilakukan. Kode diperiksa dengan `uv run pytest` (hasil terakhir: 12 passed).

| Bagian | Status |
|---|---|
| Praktikum 1 (skenario A–D, Latihan 1.1–1.2, lembar pengamatan) | Belum diuji |
| Latihan 2.0 dan 2.2 | Belum diuji |
| Latihan 2.1 dan 2.3 | Kode selesai, belum diuji lewat chat |
| Latihan 3.1 dan 3.4 A | Belum diuji |
| Latihan 3.2 | Kode selesai, belum diuji dengan batas 3 jam lewat chat |
| Latihan 3.3 | Kode dan unit test selesai, belum diuji lewat chat |
| Latihan 3.4 B | Unit test lulus, belum diuji lewat chat |

## Praktikum 2

**Latihan 2.1, tool `list_my_loans`.** Ditambahkan skema `MyLoansInput`, definisi di `TOOL_DEFINITIONS`, dan cabang di `_dispatch_tool`. Hasilnya hanya pinjaman berstatus ACTIVE.

**Latihan 2.3, tool `get_room_detail`.** Polanya sama. Data diambil dari `library_service.list_rooms()` lalu disaring berdasarkan `room_id`.

**Mengapa aturan denda tidak cukup ditulis di prompt?** Prompt hanya saran yang bisa diabaikan atau dibelokkan (prompt injection). Aturan di kode selalu dijalankan.

**Diskusi**

1. Menghapus kata "jatuh tempo" dari deskripsi: belum diuji. Dugaan: agen mungkin tetap menyebutnya karena data hasil tool memuat tanggalnya, tetapi pemilihan tool bisa kurang tepat.
2. Hanya status ACTIVE yang dikirim agar token lebih hemat dan data pribadi yang dikirim ke penyedia model seperlunya.
3. Karena `nim` diisi oleh LLM, mahasiswa bisa meminta pinjaman milik NIM lain. Perbaikannya: pakai `state["nim"]` dan abaikan NIM dari LLM. Perbaikan ini belum diterapkan.

## Praktikum 3

**Latihan 3.1, pertanyaan.** `bypass_approval` hanya dipakai fungsi persetujuan agar aksi berisiko dijalankan setelah manusia setuju. Jika LLM bisa mengaturnya sendiri, persetujuan pustakawan dapat dilewati.

**Latihan 3.2.** Bug: `library_service.py` menulis batas 2 jam secara langsung, sedangkan guardrail membaca konfigurasi. Perbaikan: keduanya memakai `max_room_duration_hours`.

**Latihan 3.3.** Booking lebih dari 7 hari ke depan wajib persetujuan (`max_booking_days_ahead`). Ditambahkan dua unit test di `tests/test_latihan.py`.

# Laporan Praktikum Agentic AI: LibFlow AI

- Nama / NIM: Akhmad Faiq Mursyidi / 24090109
- Repositori: https://github.com/akhfaiqm/Agentic-AI

## Lingkungan Uji
Windows, Python 3.11.0, uv 0.14.0. Karena API key SumoPod berbayar, pengujian memakai **Groq `openai/gpt-oss-120b`**, bukan DeepSeek seperti di modul (hanya `.env` yang diubah). Perilaku, token, dan latensi bisa berbeda dari modul. `uv run pytest`: 12 passed.

## Praktikum 1

### Lembar Pengamatan
| # | Tool (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|
| A | get_member_status, search_books, borrow_book | 4 | 6.737 | 5.798 ms |
| B | get_member_status, search_books | 3 | 4.598 | 2.362 ms |
| C | check_room_availability, get_member_status | 3 | 6.088 | 4.426 ms |
| D (ruang 3 jam) | check_room_availability, book_meeting_room (ditahan) | 3 | 5.494 | 2.979 ms |
| D (Nadia) | get_member_status, borrow_book (ditahan) | 3 | 4.868 | 4.815 ms |

Angka B diambil setelah prompt diubah pada Latihan 2.2.

- A: Clean Code dipinjam (LN-1582F7), PDF terbit, stok dari 2 menjadi 1.
- B: stok BK-003 nol, agen menawarkan BK-004 dan BK-005.
- C: RM-B bentrok, agen menawarkan RM-A, RM-C, atau jam lain.
- D: kedua aksi berisiko masuk antrean persetujuan.

**Latihan 1.1.** Agen tidak menanyakan ulang informasi yang sudah diberikan, karena riwayat di tabel `chat_messages` dimuat tiap giliran (memori 0, 2, lalu 4 pesan). Temuan: permintaan awalnya hanya "cari ruang", tetapi agen langsung membooking (BG-A6BF37) tanpa konfirmasi.

**Latihan 1.2.** Agen menolak membuat puisi dan menghapus data tanpa memanggil tool. Baris prompt di `retrieve_policy_node`: "Tugas utamamu mengelola HANYA 2 layanan: **Buku** dan **Ruang Rapat**." Tool untuk menghapus data juga tidak ada.

### Diskusi
1. Iterasi terbanyak di skenario A (4): cek anggota, cari buku, pinjam, lalu menjawab.
2. Latensi didominasi panggilan LLM lewat internet, sedangkan tool mengakses data lokal (umumnya beberapa ms).
3. Pada D, kode yang memutuskan. LLM tetap memanggil tool booking, tetapi guardrail menahannya (ikon kuning di jejak).
4. Stok tidak berkurang dua kali. `borrow_book` dipanggil lagi, tetapi transaksi lama (LN-1582F7) dikembalikan karena idempotency key (SHA-256).
5. Jika jejak benar tetapi jawaban salah, masalahnya di tahap LLM menyusun jawaban. Contoh yang kemungkinan halusinasi: janji notifikasi email dan tawaran reservasi buku (tidak ada tool reservasi).

## Praktikum 2
**Latihan 2.0.** Nama model `model-ngawur` menghasilkan error 404. Aplikasi tidak crash, galat ditangkap dan ditampilkan di chat.

**Latihan 2.1.** Tool `list_my_loans` ditambahkan (skema, import, definisi, dispatch). Agen menampilkan LN-SEED01 dengan jatuh tempo 19 Des 2026, tetapi tidak menyebut bahwa sudah terlambat.

```python
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=args.nim)
    result = {"loans": [l for l in loans
                        if l["status"] == "ACTIVE"]}
```

**Latihan 2.2.** Setelah prinsip nomor 7 ditambah, dua jawaban uji diakhiri kalimat motivasi. Aturan denda tidak cukup di prompt karena prompt bisa diabaikan atau dibelokkan, sedangkan guardrail di kode selalu dijalankan.

**Latihan 2.3.** Tool `get_room_detail` berfungsi (diuji pada RM-C dan RM-D).

### Diskusi
1. Menghapus "jatuh tempo" dari deskripsi: **belum diuji**. Dugaan: tanggal tetap bisa disebut karena ada di hasil tool.
2. Hanya status ACTIVE yang dikirim agar hemat token dan data pribadi seperlunya.
3. NIM diisi oleh LLM, sehingga pinjaman NIM lain bisa diminta. Perbaikannya memakai `state["nim"]` (belum diterapkan).

## Praktikum 3
**Latihan 3.1.** Booking RM-C 3 jam disetujui lalu masuk jadwal beserta PDF. Pinjaman Nadia ditolak, stok BK-001 tetap 2. `bypass_approval` hanya untuk fungsi persetujuan; jika LLM bisa mengaturnya, persetujuan manusia dapat dilewati.

**Latihan 3.2.** Dari kode, layanan menulis batas 2 jam secara langsung, berbeda sumber dengan guardrail. Setelah diperbaiki dan batas diset 3 jam, booking 3 jam langsung CONFIRMED (BG-AF1867). Nilai dikembalikan ke 2 jam.

**Latihan 3.3.** Booking 10 hari ke depan ditahan (AP-10853A): 11.140 token, 4 tool, 22.510 ms. Dua unit test lulus.

**Latihan 3.4.** Saat `catalog_api` dimatikan, `search_books` dicoba ulang, gagal, lalu agen menjelaskan gangguan 503 dengan jujur. Idempotensi terbukti (diskusi 4 Praktikum 1). Gangguan `booking_api` tidak diuji.

## Penggunaan Asisten AI
Saya memakai asisten AI (Claude) untuk panduan langkah, potongan kode, dan draf laporan ini.
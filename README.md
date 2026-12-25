# Time-Aware Hybrid Book Recommendation

Kode eksperimen Tugas Akhir dan paper ICoABCD 2026:

> M. R. R. Sashiqinthara and Z. K. A. Baizal, "Sentence-BERT and Ebbinghaus Forgetting Curve for Time-Aware Hybrid Book Recommendation," 4th International Conference on AI, Blockchain, Cloud Computing and Data Analytics (ICoABCD 2026). Paper ID 1571371742.

Muhammad Reyenno Rakhazhillan Sashiqinthara (103012300326), S1 Informatika, Telkom University.
Pembimbing: Prof. Dr. Z. K. Abdurahman Baizal, S.Si., M.Kom.

## Isi repo

| File | Isi |
|---|---|
| `TA_Reyenno.ipynb` | Semua kode dalam satu notebook: download data, preprocessing, model, baseline, evaluasi, dan semua tabel di paper (Tabel II sampai IX) |
| `outputs/` | Hasil eksperimen dalam CSV. `outputs/paper_tables.md` menaruh angka hasil run di samping angka di paper |
| `requirements.txt` | Library yang dipakai |

## Cara menjalankan

```
pip install -r requirements.txt
```

Buka `TA_Reyenno.ipynb` lalu Run All. Notebook akan mengunduh data ke folder `data/`, menyiapkan data, lalu menjalankan semua eksperimen. Hasilnya tersimpan di `outputs/`.

Kebutuhan: Python 3.11 atau lebih baru, RAM minimal 7 GB, ruang disk sekitar 20 GB untuk data mentah ditambah data olahan. GPU tidak wajib, hanya mempercepat embedding SBERT.

Perkiraan waktu di mesin 2 core: preprocessing Books beberapa jam (sebagian besar untuk SBERT), Kindle dan CDs sekitar 1 sampai 2 jam, hasil utama 12 menit, letak peluruhan 2 menit, sensitivitas 9 menit, riwayat pendek 14 menit, kebocoran temporal sekitar 1,5 jam, dataset lain 8 menit. Bagian data yang sudah selesai akan dilewati kalau notebook dijalankan ulang.

Untuk cek cepat apakah kode berjalan, ubah `FAST = None` menjadi `FAST = 500` di bagian Setting. Hasilnya masuk ke `outputs/_fast/` dan angkanya tidak dipakai sebagai hasil.

## Data

Data mentah tidak disimpan di repo ini. Notebook mengunduh langsung dari sumber resminya:

- Amazon Reviews 2023, McAuley Lab UCSD (https://amazon-reviews-2023.github.io/): kategori Books, Kindle Store, dan CDs and Vinyl
- Vektor FastText crawl-300d-2M (https://fasttext.cc/docs/en/english-vectors.html), untuk model pembanding
- Model SBERT all-MiniLM-L6-v2 (https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)

## Catatan reproduksi

Semua NDCG@10 di Tabel II sampai V dan VII sampai IX sama sampai empat desimal, kecuali tiga nilai yang beda 0,0001. Selisih kecil ini muncul karena ada buku dengan skor kembar (edisi berbeda dari buku yang sama) yang urutannya bisa bergantung pada versi NumPy. iALS dan BPR-MF juga dilatih dengan beberapa thread, jadi beberapa nilai P@10, R@10, dan F1@10 bisa bergeser paling banyak 0,0003.

## Lisensi

Kode memakai lisensi MIT. Lisensi ini tidak berlaku untuk data Amazon Reviews 2023.

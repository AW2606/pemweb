# Pertemuan 11 — Kerangka Kerja FastAPI

- **NIM:** `124140007` (`A = 7`, `B = 3`)
- **Batas bawaan `GET /matkul`:** `5 + A = 12`
- **Batas total SKS KRS (Next.js P7):** `20 + B = 23`

## 1. Menjalankan Backend (`api-krs`)

```powershell
cd pertemuan11/api-krs
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
fastapi dev main.py
```

- Server berjalan di `http://localhost:8000`
- Dokumentasi interaktif (Swagger UI): `http://localhost:8000/docs`

## 2. Menjalankan Frontend Next.js (`krs-app`)

```powershell
cd pertemuan11/krs-app
npm install
npm run dev
```

- Aplikasi KRS berjalan di `http://localhost:3000`

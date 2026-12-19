# My Flop — Releases

Halaman unduhan resmi aplikasi **My Flop** (worker airdrop testnet FLOP).

> Repo ini HANYA berisi rilisan APK (mirror otomatis dari CI). **Source code tidak publik** — repo utama bersifat private.

## Unduh

Buka halaman [**Releases**](https://github.com/SecretArrow/My-Flop-Releases/releases), pilih versi, unduh APK sesuai perangkat:

| File | Varian | Untuk |
| --- | --- | --- |
| `My-Flop-vX.Y.Z-arm64-v8a-release.apk` | **Full** | Perangkat 64-bit modern (paling umum) — termasuk fitur root/su (toggle Mode Pesawat otomatis) |
| `My-Flop-vX.Y.Z-armeabi-v7a-release.apk` | **Full** | Perangkat 32-bit lama |
| `My-Flop-vX.Y.Z-universal-release.apk` | **Full** | Semua arsitektur (ukuran terbesar) |
| `My-Flop-vX.Y.Z-x86_64-release.apk` / `x86` | **Full** | Emulator |
| `My-Flop-Lite-vX.Y.Z-arm64-v8a-release.apk` | **Lite** | 64-bit — TANPA fitur root/su (mode a11y/manual saja), utk perangkat non-root |
| `My-Flop-Lite-vX.Y.Z-*.apk` | **Lite** | Varian ABI lain, tanpa root/su |

**Cara pilih cepat**: kalau ragu, ambil `My-Flop-v…-arm64-v8a-release.apk` (Full). HP tidak di-root? Ambil varian `Lite`.

## Instalasi

1. Unduh APK dari halaman Release.
2. Buka file-nya di perangkat → izinkan "instal dari sumber tidak dikenal" bila diminta.
3. Selesai. Semua APK sudah **ditandatangani** (signature diverifikasi otomatis oleh CI sebelum dipublikasikan).

## Verifikasi keaslian

Semua rilisan dibangun & ditandatangani oleh CI (GitHub Actions) dari repo sumber — tidak ada APK yang diunggah manual.

## Changelog ringkas

- **v1.21.0** — Kamus prompt raksasa (~10^22 kombinasi) + jaminan prompt selalu unik (hash + minhash Jaccard, persist lintas restart) + verifikasi mirip oleh AI + nama file APK berisi versi.
- **v1.20.0** — Sesi 4-turn direct (preset PROVEN) — voucher ~0.15/sesi.
- **v1.19.x** — Pemisahan peran UI (Worker & Dashboard) + optimasi voucher G_n.

Detail lengkap ada di catatan rilis tiap versi.

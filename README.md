# Antigravity Gateway Setup (`agy-gateway-ext`)

Extension **VS Code / Antigravity IDE** + CLI statis untuk mengonfigurasi **Custom Model / Enterprise Gateway** Google Antigravity (`~/.gemini/config/config.json`) lewat form UI — tanpa menyimpan data apa pun di luar file konfigurasi lokal Anda.

> Repository ini adalah **Public Release Repo** (hanya berisi rilis terkurasi & dokumentasi publik).

---

## Unduh & Instalasi

1. Buka halaman [**Releases**](https://github.com/vnot-programming/agy-gateway-setup/releases/latest).
2. Unduh file **`agy-gateway-ext.vsix`** (dan opsional binary CLI sesuai OS/arsitektur Anda).
3. Verifikasi checksum menggunakan **`SHA256SUMS.txt`** (opsional tapi disarankan):
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```
4. Instal ke IDE:
   ```bash
   # Antigravity IDE
   antigravity-ide --install-extension agy-gateway-ext.vsix --force

   # atau VS Code
   code --install-extension agy-gateway-ext.vsix --force
   ```
5. Jalankan **`Window: Reload Window`** (`Cmd+Shift+P` / `Ctrl+Shift+P`).

---

## Penggunaan Singkat

1. Buka ikon **Gateway Setup** di Activity Bar atau Command Palette → **`Open Gateway Setup`**.
2. Atur switch **`enabled`** (`ON` = `true` / `OFF` = `false`).
3. Isi **URL Gateway (`https://`)**, **API Key**, **Wire Protocol** (`genai` / `openai`), dan **Custom Headers** opsional (mis. `CF-Access-Client-Id: ...`).
4. Klik **Fetch dari gateway** (atau **Input manual…**), pilih model & tier (`flashLite`, `flash`, `pro`), lalu pilih **Default Model**.
5. Klik **Test connection** (opsional) → **Apply** → **Restart Antigravity**.

### Fitur Keamanan
- API key hanya singgah di form saat submit dan tidak disimpan oleh extension.
- Penulisan `~/.gemini/config/config.json` selalu menggunakan **merge** (key lain seperti `plugins` & `userSettings` tetap utuh), membuat backup `config.json.bak.<timestamp>`, dan mengatur permission **`0600`**.

---

## Lisensi

Dilisensikan di bawah **Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`)**. Lihat file [LICENSE](LICENSE).

Copyright (c) 2026 **vnot-programming**

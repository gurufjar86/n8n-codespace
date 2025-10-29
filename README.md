Di terminal Codespace jalankan:

sudo apt update -y
sudo apt install -y curl wget gnupg ca-certificates

🧩 3. Install Node.js versi LTS (misalnya 20)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v


Pastikan muncul misalnya:

v20.x.x
10.x.x

📦 4. Install n8n Secara Global
npm install -g n8n


Tunggu sampai selesai. Ini akan menaruh binary n8n di global PATH.
Kalau sudah, cek versi:

n8n --version

🧠 5. Jalankan n8n Manual

Langsung jalankan:

n8n


Kalau berhasil, terminal akan menampilkan:

Editor is now accessible via:
http://localhost:5678/


Di Codespaces, klik “Open in Browser” saat popup muncul.
➡️ Kamu akan langsung lihat dashboard n8n yang siap digunakan!

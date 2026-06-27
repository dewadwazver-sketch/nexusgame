# 🎰 Bikinkan - All-in-One Gaming Management Platform

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0.0-blue?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/Status-Stable-success?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Platform-Web%20%26%20Telegram-important?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Encryption-AES256-FF6B6B?style=for-the-badge" alt="AES256">
  <img src="https://img.shields.io/badge/Telegram%20Bot-API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot">
</p>

---

## 📸 Preview Project

| Dashboard Admin | Dashboard Player | Telegram Bot |
|:---------------:|:----------------:|:------------:|
| ![Admin Dashboard](https://via.placeholder.com/400x250/2c3e50/ffffff?text=Admin+Dashboard+%F0%9F%96%A5%EF%B8%8F) | ![Player Dashboard](https://via.placeholder.com/400x250/34495e/ffffff?text=Player+Dashboard+%F0%9F%8E%AE) | ![Telegram Bot](https://via.placeholder.com/400x250/1a1a2e/ffffff?text=Telegram+Bot+%F0%9F%A4%96) |
| *Manajemen lengkap untuk admin* | *Pengalaman bermain yang seamless* | *Kontrol penuh via Telegram* |

---

## 🛠️ Tech Stack

| Komponen | Teknologi | Keterangan |
|----------|-----------|------------|
| **Runtime** | ![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js&logoColor=white) | Server-side JavaScript |
| **Framework** | ![Express.js](https://img.shields.io/badge/Express.js-4.x-000000?logo=express) | Web framework untuk REST API |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql) | Database relasional utama |
| **Encryption** | ![AES256](https://img.shields.io/badge/AES-256-FF6B6B) | Enkripsi data sensitif (password, saldo, transaksi) |
| **Bot Platform** | ![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram) | Admin & Player Bot |
| **Payment Gateway** | QRIS, JayaPay, NexusPay | Integrasi pembayaran |
| **Security** | bcrypt, JWT, AES256, 2FA | Keamanan berlapis |
| **Cache** | Redis / Memcached | Caching performa tinggi |

---

## ✨ Fitur-Fitur Unggulan

### 🛡️ Admin Panel — *Kendali Penuh dalam Genggaman*

<table>
  <tr>
    <td width="50%">
      <h3>📊 Dashboard & Manajemen</h3>
      <ul>
        <li>✅ Dashboard real-time dengan grafik interaktif (Chart.js)</li>
        <li>✅ Manajemen member (CRUD, filter, pencarian)</li>
        <li>✅ Manajemen rekening dan saldo <code>(AES256 encrypted)</code></li>
        <li>✅ Export data member & rekening (CSV/Excel)</li>
        <li>✅ Audit log untuk semua aktivitas admin</li>
      </ul>
    </td>
    <td width="50%">
      <h3>💰 Transaksi & Keuangan</h3>
      <ul>
        <li>✅ Deposit & Withdraw otomatis</li>
        <li>✅ Riwayat transaksi lengkap <code>(encrypted)</code></li>
        <li>✅ Manajemen bonus dan turnover PG/PGSOFT</li>
        <li>✅ Rekening bank terintegrasi <code>(AES256)</code></li>
        <li>✅ Laporan keuangan periodik</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🎮 Provider & Game</h3>
      <ul>
        <li>✅ Tampilkan semua provider/game</li>
        <li>✅ Mode maintenance per game</li>
        <li>✅ Atur urutan dan featured game</li>
        <li>✅ Upload gambar & banner game (Multer)</li>
        <li>✅ Status aktif/nonaktif per provider</li>
      </ul>
    </td>
    <td width="50%">
      <h3>⚙️ Pengaturan Sistem</h3>
      <ul>
        <li>✅ Pengaturan livechat & kontak</li>
        <li>✅ Manajemen bank dan metode pembayaran</li>
        <li>✅ SEO optimization (meta tags, sitemap)</li>
        <li>✅ 2FA & reCAPTCHA keamanan</li>
        <li>✅ Whitelist IP untuk akses admin</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🎮 Player Panel — *Pengalaman Bermain Maksimal*

<table>
  <tr>
    <td width="50%">
      <h3>🔐 Akun & Keamanan</h3>
      <ul>
        <li>✅ Registrasi & Login mudah (JWT Authentication)</li>
        <li>✅ Sistem referral dengan bonus</li>
        <li>✅ Remember username untuk akses cepat</li>
        <li>✅ Ubah password dengan aman <code>(bcrypt)</code></li>
        <li>✅ Manajemen rekening pribadi <code>(AES256)</code></li>
      </ul>
    </td>
    <td width="50%">
      <h3>💳 Saldo & Transaksi</h3>
      <ul>
        <li>✅ Saldo lokal dan saldo Nexus <code>(encrypted)</code></li>
        <li>✅ Deposit via QRIS Statis / JayaPay</li>
        <li>✅ Withdraw instan ke rekening</li>
        <li>✅ Riwayat transaksi detail</li>
        <li>✅ Progres turnover real-time</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🎰 Koleksi Game</h3>
      <ul>
        <li>✅ Slot dari berbagai provider</li>
        <li>✅ Casino live & table games</li>
        <li>✅ Sportbook & taruhan olahraga</li>
        <li>✅ Arcade & game interaktif</li>
        <li>✅ Last Bet / Last Win tracker</li>
      </ul>
    </td>
    <td width="50%">
      <h3>💬 Layanan & Informasi</h3>
      <ul>
        <li>✅ Livechat 24/7 dengan admin (Socket.io)</li>
        <li>✅ Halaman informasi & panduan</li>
        <li>✅ Notifikasi transaksi (WebSocket)</li>
        <li>✅ Kontak darurat</li>
        <li>✅ FAQ & bantuan</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🤖 Telegram Admin Bot — *Manajemen Mobile*

<p align="center">
  <img src="https://via.placeholder.com/600x200/2c3e50/ffffff?text=Telegram+Admin+Bot+%F0%9F%94%90" alt="Telegram Admin Bot">
</p>

| Fitur | Keterangan |
|-------|------------|
| 🔐 **Login OTP/2FA** | Keamanan berlapis untuk akses bot |
| 📢 **Notifikasi Real-time** | Login, registrasi, deposit, withdraw |
| ✅ **Approval Transaksi** | Setujui/tolak deposit & withdraw via inline button |
| 💰 **Manajemen Saldo** | Cek & inject saldo player, cek saldo agent Nexus |
| 📡 **Broadcast** | Kirim promo ke semua bot player |
| 💾 **Backup & Monitoring** | Backup data otomatis & monitor server (CPU, RAM, Disk) |
| 🔒 **Data Encryption** | Semua data sensitif dienkripsi AES256 |

---

### 👤 Telegram Player Bot — *Bermain dari Mana Saja*

<p align="center">
  <img src="https://via.placeholder.com/600x200/1a1a2e/ffffff?text=Telegram+Player+Bot+%F0%9F%8E%AF" alt="Telegram Player Bot">
</p>

| Fitur | Keterangan |
|-------|------------|
| 📝 **Registrasi Bertahap** | Proses daftar yang mudah & terarah |
| 🔑 **Login Aman** | Session management dengan JWT |
| 💳 **Transaksi Lengkap** | Deposit, withdraw, rekening, riwayat |
| 🎮 **Daftar Game** | Lihat semua provider & buka game langsung |
| 📱 **Menu Inline** | Navigasi cepat dengan tombol interaktif |
| 📨 **Broadcast Admin** | Terima promo & pengumuman dari admin |
| 📞 **Kontak Admin** | Hubungi admin langsung dari bot |

---

## 🔐 Keamanan dengan AES256

Semua data sensitif di Bikinkan dilindungi dengan **enkripsi AES-256**:

```javascript
// Contoh implementasi AES256 encryption
const crypto = require('crypto');

const encrypt = (text) => {
  const cipher = crypto.createCipher('aes-256-cbc', process.env.ENCRYPTION_KEY);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return encrypted;
};

const decrypt = (encrypted) => {
  const decipher = crypto.createDecipher('aes-256-cbc', process.env.ENCRYPTION_KEY);
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
};

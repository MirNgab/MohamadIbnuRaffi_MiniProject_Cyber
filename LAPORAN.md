# Laporan Bug Bounty — OWASP NodeGoat

* **Nama Lengkap:** Mohamad Ibnu Raffi
* **Email Terdaftar:** mibnuraffi13@gmail.com
* **Tanggal Pengujian:** 
* **Target:** OWASP NodeGoat

---

## Ringkasan Eksekutif (Executive Summary)

| No | Judul Kerentanan | Kategori OWASP | Severity | Endpoint / Fitur Terdampak |
| :---: | :--- | :--- | :---: | :--- |
| 1 | SSJS Injection pada halaman Contribution | A05:2025 - Injection | High | `/contributions` |
| 2 | [Contoh: NoSQL Injection pada Halaman Login] | A03:2021 - Injection | Critical | `/login` |

---

## Temuan #1: SSJS Injection pada halaman Contributions

### 1. Informasi Kerentanan
* **Kategori OWASP:** A05:2025 - Injection
* **Severity:** High
* **Endpoint / Lokasi:** `POST /contributions`

### 2. Deskripsi
Ini adalah kerentanan Server Side JavaScript Injection. Ini terjadi dikarenakan aplikasi menggunakan fungsi bawaan JavaScript `eval()` secara langsung untuk memparsing input mentah dari pengguna tanpa sanitasi atau validasi tipe data sehingga membiarkan penyerang bisa memasukkan Remote Code Execution (RCE).

### 3. Langkah Reproduksi (Steps to Reproduce)
1. Login ke aplikasi OWASP NodeGoat menggunakan akun pengguna standar.
2. Buka menu `Contributions` dan perhatikan input box pada tabel.
3. Di kolom `New Payroll Contribution Percent` pada tabel, masukkan code injection seperti berikut pada salah satu input kolom:
   
   ```javascript
   
   ```
    
4. Klik enter dan amati respons aplikasi yang muncul.

### 4. Bukti Eksploitasi (Proof of Concept / PoC)
> Pastikan gambar bukti sudah diunggah ke dalam folder `assets/` dan nama filenya sama persis (termasuk huruf besar dan kecil).

![Bukti Eksploitasi Temuan 1]

### 5. Dampak (Impact)
[Jelaskan risiko yang dapat terjadi apabila kerentanan ini dieksploitasi oleh penyerang, misalnya pencurian sesi, akses data pengguna lain, atau eksekusi kode.]

### 6. Rekomendasi Perbaikan (Remediation)
[Jelaskan langkah mitigasi yang disarankan. Sertakan contoh perbaikan kode pada Node.js/Express jika memungkinkan.]

```javascript
// Contoh potongan kode perbaikan (opsional namun direkomendasikan)
```

---

## Temuan #2: [Judul Kerentanan]

### 1. Informasi Kerentanan
* **Kategori OWASP:** A05:2025 - Injection
* **Severity:** [Critical / High / Medium / Low / Informational]
* **Endpoint / Lokasi:** `[Contoh: POST /contributions atau app/routes/contributions.js]`

### 2. Deskripsi
Ini adalah kerentanan Server Side JavaScript Injection. Ini terjadi dikarenakan aplikasi menggunakan fungsi bawaan JavaScript `eval()` secara langsung untuk memparsing input mentah dari pengguna tanpa sanitasi atau validasi tipe data sehingga membiarkan penyerang bisa memasukkan Remote Code Execution (RCE).

### 3. Langkah Reproduksi (Steps to Reproduce)
1. Login ke aplikasi OWASP NodeGoat menggunakan akun pengguna standar.
2. Buka menu `Contributions` dan perhatikan input box pada tabel.
3. Di kolom `New Payroll Contribution Percent` pada tabel, masukkan code injection seperti berikut pada salah satu input kolom:
   ```javascript
   
   ``` 
4. Klik tombol `[Submit]` dan amati respons aplikasi yang muncul.

### 4. Bukti Eksploitasi (Proof of Concept / PoC)
> Pastikan gambar bukti sudah diunggah ke dalam folder `assets/` dan nama filenya sama persis (termasuk huruf besar dan kecil).

![Bukti Eksploitasi Temuan 1]

### 5. Dampak (Impact)
[Jelaskan risiko yang dapat terjadi apabila kerentanan ini dieksploitasi oleh penyerang, misalnya pencurian sesi, akses data pengguna lain, atau eksekusi kode.]

### 6. Rekomendasi Perbaikan (Remediation)
[Jelaskan langkah mitigasi yang disarankan. Sertakan contoh perbaikan kode pada Node.js/Express jika memungkinkan.]

```javascript
// Contoh potongan kode perbaikan (opsional namun direkomendasikan)
```

---

## Temuan #3: [Judul Kerentanan]

### 1. Informasi Kerentanan
* **Kategori OWASP:** A05:2025 - Injection
* **Severity:** [Critical / High / Medium / Low / Informational]
* **Endpoint / Lokasi:** `[Contoh: POST /contributions atau app/routes/contributions.js]`

### 2. Deskripsi
Ini adalah kerentanan Server Side JavaScript Injection. Ini terjadi dikarenakan aplikasi menggunakan fungsi bawaan JavaScript `eval()` secara langsung untuk memparsing input mentah dari pengguna tanpa sanitasi atau validasi tipe data sehingga membiarkan penyerang bisa memasukkan Remote Code Execution (RCE).

### 3. Langkah Reproduksi (Steps to Reproduce)
1. Login ke aplikasi OWASP NodeGoat menggunakan akun pengguna standar.
2. Buka menu `Contributions` dan perhatikan input box pada tabel.
3. Di kolom `New Payroll Contribution Percent` pada tabel, masukkan code injection seperti berikut pada salah satu input kolom:
   ```javascript
   
   ``` 
4. Klik tombol `[Submit]` dan amati respons aplikasi yang muncul.

### 4. Bukti Eksploitasi (Proof of Concept / PoC)
> Pastikan gambar bukti sudah diunggah ke dalam folder `assets/` dan nama filenya sama persis (termasuk huruf besar dan kecil).

![Bukti Eksploitasi Temuan 1]

### 5. Dampak (Impact)
[Jelaskan risiko yang dapat terjadi apabila kerentanan ini dieksploitasi oleh penyerang, misalnya pencurian sesi, akses data pengguna lain, atau eksekusi kode.]

### 6. Rekomendasi Perbaikan (Remediation)
[Jelaskan langkah mitigasi yang disarankan. Sertakan contoh perbaikan kode pada Node.js/Express jika memungkinkan.]

```javascript
// Contoh potongan kode perbaikan (opsional namun direkomendasikan)
```

---

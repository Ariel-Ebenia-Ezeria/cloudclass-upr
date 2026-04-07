# CloudClass UPR

### Final Project Cloud Computing

---

## 📌 Deskripsi Proyek

CloudClass UPR adalah platform e-learning berbasis cloud yang dirancang untuk mendukung proses pembelajaran secara online. Sistem ini memungkinkan pengguna (mahasiswa dan dosen) untuk mengakses materi pembelajaran, menyimpan data, dan berinteraksi melalui aplikasi berbasis web.

Proyek ini dibangun menggunakan layanan cloud dari Amazon Web Services (AWS) dengan tujuan menciptakan sistem yang scalable, aman, dan efisien.

---

## 🎯 Tujuan Proyek

- Membangun aplikasi e-learning berbasis cloud
- Menerapkan arsitektur cloud yang scalable dan terstruktur
- Mengintegrasikan berbagai layanan cloud (compute, storage, database, networking)
- Menerapkan best practice cloud computing

---

## ☁️ Layanan Cloud yang Digunakan

- **Amazon EC2** → Menjalankan aplikasi web (compute)
- **Amazon RDS** → Database aplikasi
- **Amazon S3** → Penyimpanan file materi
- **Amazon VPC** → Jaringan virtual
- **Application Load Balancer (ALB)** → Distribusi trafik
- **Amazon CloudWatch** → Monitoring dan logging

---

## 🏗️ Arsitektur Sistem (Singkat)

Pengguna mengakses aplikasi melalui internet, kemudian request diteruskan ke Application Load Balancer. Selanjutnya, request diproses oleh Amazon EC2 sebagai server aplikasi.

Data aplikasi disimpan di Amazon RDS, sedangkan file materi disimpan di Amazon S3. Seluruh sistem berada dalam Amazon VPC untuk menjaga keamanan jaringan. Monitoring sistem dilakukan menggunakan Amazon CloudWatch.

---

## 👥 Anggota Kelompok

| No  | Nama                | NIM           | Peran             |
| --- | ------------------- | ------------- | ----------------- |
| 1   | Rusma Watie WN      | 213030503139  | Cloud Architect   |
| 2   | Ariel Ebenia Ezeria | 213030503140  | DevOps Engineer   |
| 3   | Ariel Ebenia Ezeria | 213030503140  | Backend Developer |
| 4   | Bambang Satrio      | 2330105030027 | Security Engineer |

---

## 📁 Struktur Repository

cloudclass-upr/
│
├── README.md
├── docs/
│ └── perencanaan.md
├── architecture/
│ └── diagram.png
├── src/
└── infra/

---

## 🚀 Status Proyek

**Minggu 1 – Perencanaan & Arsitektur**

---

## 📎 Catatan

- Proyek ini merupakan bagian dari Final Project mata kuliah Cloud Computing
- Pengembangan dilakukan secara bertahap selama 5 minggu
- Fokus Minggu 1 adalah perencanaan arsitektur dan desain sistem

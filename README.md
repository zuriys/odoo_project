# Odoo Project
Ini adalah project kustomisasi dan pengembangan sistem invoice otomatis menggunakan Odoo, Docker, dan PostgreSQL.

## Fitur Utama 
- Integrasi otomatis invoice
- Role-based access untuk admin dan staf
- Penyimpanan data via Docker volumes
- Migrasi data antar perangkat

## Cara Menjalankan
1. Clone repo ini.
2. Jalankan `docker-compose up -d`
3. Akses via `localhost:8069`

## Akses database
1. Ketika anda mengkases port , maka akan dibawa kearah pembuatan akun dan database baru. (http://localhost:8069/web/database/manager)
2. Isi form dan create database (jika anda baru)
3. Jika sebelumnya anda sudah pernah membuat akun odoo dan database, maka migrate data dengan cara pilih "restore database"
4. Siapkan Master_admin (dari pembuat akun / database)
5. Siapkan Backup file Zip database (dari pembuat akun / database)
6. Isi kan nama database (bisa disamakan dengan nama database sebelumnya)
7. Centang copied database (jika anda ingin menggunakan nama yang sama , tanpa menghapus database awal) = disarankan
8. silahkan lakukan konfirmasi , maka settingan database sudah dapat diakses dari device yang berbeda

## Login ke akun odoo
1. Setelah mengakses database , anda bisa pergi ke http://localhost:8069/web/login
2. Siapkan email dan password dari akun odoo yang telah dibuat di device sebelumnya (dari pembuat akun / database)
3. Klik tombol login , dan anda bisa mengakses serta menggunakan fitur odoo yang telah di set up.



## Struktur Folder
- `addons/` - Custom module
- `config/odoo.conf` - Konfigurasi Odoo
- `docker-compose.yml` - Konfigurasi container

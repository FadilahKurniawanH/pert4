# Pert4 Data Mahasiswa RPL

Aplikasi desktop untuk manajemen data mahasiswa menggunakan Java, Hibernate ORM, dan MySQL.

## Deskripsi Program

Program ini adalah aplikasi desktop yang dibangun untuk mengelola data mahasiswa. Menggunakan arsitektur MVC (Model-View-Controller) dengan Hibernate sebagai ORM (Object-Relational Mapping) untuk akses database MySQL.

## Teknologi yang Digunakan

- **Java 24** - Bahasa pemrograman utama
- **Hibernate 6.6.0** - Object-Relational Mapping (ORM)
- **MySQL 8.0** - Database
- **Maven** - Build tool dan dependency management
- **Swing** - GUI Framework

## Struktur Proyek

```
src/
├── main/
│   ├── java/
│   │   └── com/mycompany/pert4_51422399/
│   │       ├── Pert4_51422399.java          # Main application entry point
│   │       ├── controller/
│   │       │   ├── MahasiswaController.java
│   │       │   └── MahasiswaControllerImpl.java
│   │       ├── model/
│   │       │   ├── HibernateUtil.java       # Hibernate session factory
│   │       │   ├── ModelMahasiswa.java      # Entity model
│   │       │   └── ModelTableMahasiswa.java # Table model
│   │       └── view/
│   │           ├── MahasiswaView.java       # UI view
│   │           └── MahasiswaView.form       # Form designer file
│   └── resources/
│       └── hibernate.cfg.xml                # Hibernate configuration
└── test/
    └── java/                                 # Unit tests
```

## Model Data

### Mahasiswa
- **id** (int) - Unique identifier, auto-increment
- **npm** (String, max 10) - Nomor Pokok Mahasiswa (Student ID)
- **nama** (String, max 50) - Nama mahasiswa
- **semester** (int, max 2) - Semester saat ini
- **ipk** (float, max 4) - Indeks Prestasi Kumulatif

## Fitur Utama

- ✅ Menampilkan data mahasiswa dalam bentuk tabel
- ✅ Menambah data mahasiswa baru
- ✅ Mengedit data mahasiswa
- ✅ Menghapus data mahasiswa
- ✅ Integrasi dengan database MySQL menggunakan Hibernate

## Instalasi dan Setup

### Prerequisites
- Java Development Kit (JDK) 24 atau lebih tinggi
- Maven 3.6 atau lebih tinggi
- MySQL Server 8.0 atau lebih tinggi

### Langkah-Langkah Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/rayinailham/Pert4_DataMahasiswa_RPL.git
   cd Pert4_DataMahasiswa_RPL
   ```

2. **Setup Database MySQL**
   ```sql
   CREATE DATABASE pert4_db;
   USE pert4_db;
   
   CREATE TABLE mahasiswa (
       id INT AUTO_INCREMENT PRIMARY KEY,
       npm VARCHAR(10) NOT NULL,
       nama VARCHAR(50) NOT NULL,
       semester INT NOT NULL,
       ipk FLOAT NOT NULL
   );
   ```

3. **Konfigurasi Hibernate**
   Edit file `src/main/resources/hibernate.cfg.xml` dan sesuaikan:
   - Database URL
   - Username
   - Password
   - Driver class

   Contoh konfigurasi:
   ```xml
   <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/pert4_db</property>
   <property name="hibernate.connection.username">root</property>
   <property name="hibernate.connection.password">your_password</property>
   ```

4. **Build Project**
   ```bash
   mvn clean install
   ```

5. **Jalankan Aplikasi**
   ```bash
   mvn exec:java@run
   ```
   atau
   ```bash
   java -jar target/pert4_51422399-1.0-SNAPSHOT.jar
   ```

## Cara Penggunaan

1. Jalankan aplikasi
2. Aplikasi akan membuka jendela utama dengan tabel data mahasiswa
3. Gunakan tombol-tombol untuk:
   - **Tambah**: Menambahkan data mahasiswa baru
   - **Edit**: Mengubah data mahasiswa terpilih
   - **Hapus**: Menghapus data mahasiswa terpilih
4. Klik pada baris tabel untuk memilih data

## Dependencies

Proyek ini menggunakan Maven untuk manajemen dependencies:

```xml
<!-- Hibernate ORM -->
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>6.6.0.Final</version>
</dependency>

<!-- MySQL Connector -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>
```

## Kontribusi

Untuk berkontribusi pada proyek ini:

1. Fork repository
2. Buat branch feature (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## Author

- **Rayin Ailham** - [rayinailham](https://github.com/rayinailham)

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Catatan

Proyek ini dikembangkan sebagai bagian dari tugas pertemuan ke-4 (Pert4) untuk mata kuliah RPL (Rekayasa Perangkat Lunak) dengan ID mahasiswa 51422399.

---

**Last Updated:** November 2025

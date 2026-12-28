# Project 1: Simulasi Autonomous Mobile Robot dengan ROS 2 dan Gazebo

**RET502 Arsitektur Sistem Robot Cerdas**
Program Studi Teknologi Rekayasa Robotika, Politeknik Negeri Batam (2026/2027)

| Nama | NIM |
|---|---|
| Muhamad Choiru Afada | 4222401072 |
| Daffa’ Dhiya ‘Ulhaq | 4222401075 |
| Alicia Theresa Sianturi | 4222401081 |

## Deskripsi

Proyek ini mensimulasikan robot darat *differential drive* dengan satu kamera depan. Robot berangkat dari start plane, bergerak berlawanan arah jarum jam mengikuti waypoint di arena 30 × 30 m, mengambil gambar objek target, lalu berhenti di zona docking di samping tiga bola biru.

![Simulasi di Gazebo dan RViz2](docs/images/simulasi-gazebo-rviz.png)

**Video demonstrasi:** [Tonton di Google Drive](https://drive.google.com/file/d/14yQ_CEwPbfl-P5ySGJ5nADvZbxRzyvHk/view?usp=drive_link)

**Laporan lengkap:** [Laporan_Project_1.pdf](docs/Laporan_Project_1.pdf)

## Spesifikasi Robot

| Komponen | Spesifikasi |
|---|---|
| Tipe robot | Differential drive |
| Roda penggerak / caster | 2 / 2 (tanpa gesekan) |
| Massa chassis | 10 kg |
| Ukuran chassis | 0,6 × 0,4 × 0,15 m |
| Radius roda | 0,1 m |
| Jarak antar roda | 0,5 m |
| Kamera | 1 kamera depan, 640 × 480 piksel, 15 FPS |
| Horizontal FOV | 1,5 radian |

## Lingkungan Simulasi

Arena dibuat dengan file SDF (*Simulation Description Format*) berisi:

- 10 buoy merah dan 10 buoy hijau
- 1 kotak biru dan 1 kotak hijau sebagai target pengambilan gambar
- 3 bola biru sebagai penanda docking

## Cara Kerja

### Navigasi waypoint
Robot mengikuti 22 waypoint yang disusun berurutan di `course.py`.

| Jenis | Fungsi |
|---|---|
| Gate | Titik tengah antara buoy merah dan hijau yang harus dilewati |
| Via | Titik perantara untuk mengarahkan lintasan |
| Capture | Titik berhenti untuk mengambil gambar |
| Dock | Titik akhir perjalanan |

### Kendali gerak
Robot dikendalikan lewat kecepatan linear (v) dan kecepatan sudut (ω). *Proportional controller* mengoreksi selisih antara heading aktual dan heading tujuan. *Visual servoing* membantu koreksi arah saat mendekati gate, dan robot melambat saat mendekati finish.

### Deteksi objek dan pengambilan gambar
Segmentasi warna HSV membedakan buoy, kotak, dan bola docking. Di titik capture, robot:

1. Berhenti.
2. Menghadap objek.
3. Menunggu deteksi stabil.
4. Mengirim perintah pengambilan gambar (area *surface* dan *underwater*).
5. Melanjutkan perjalanan.

| Kamera: kotak hijau | Kamera: kotak biru |
|---|---|
| ![Kotak hijau](docs/images/kamera-kotak-hijau.png) | ![Kotak biru](docs/images/kamera-kotak-biru.png) |

## Cara Menjalankan

**Kebutuhan:** Ubuntu 24.04 LTS, ROS 2 Jazzy, Gazebo Harmonic.

### 1. Instal dependensi
```bash
source /opt/ros/jazzy/setup.bash
sudo apt update
sudo apt install ros-$ROS_DISTRO-ros-gz ros-$ROS_DISTRO-cv-bridge ros-$ROS_DISTRO-rviz2 python3-opencv
```

### 2. Unduh dan build
```bash
git clone https://github.com/daffaadhiya/project-1-amr-ros2.git ~/project_1
cd ~/project_1
colcon build --symlink-install
source install/setup.bash
```

### 3. Jalankan simulasi
```bash
ros2 launch robot_kki_sim sim.launch.py
```

## Kesimpulan

Sistem simulasi AMR *differential drive* dikembangkan dengan ROS 2 Jazzy dan Gazebo Harmonic. Navigasi memakai waypoint yang telah ditentukan, dikombinasikan dengan kendali heading proporsional dan visual servoing, dengan satu kamera depan sebagai sensor visual.

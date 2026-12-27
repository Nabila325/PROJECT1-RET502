# gate_runner_sim

**gate_runner_sim** adalah proyek simulasi navigasi robot *differential drive* menggunakan sistem **computer vision dari kamera overhead**. Sistem dikembangkan pada **ROS 2 Jazzy** dan **Gazebo Harmonic**.

Dalam simulasi ini, robot harus mengikuti rangkaian lintasan yang terdiri dari **10 gerbang**, masing-masing dibentuk oleh pasangan bola hijau dan merah. Setelah melewati seluruh gerbang, robot diarahkan untuk mengunjungi zona biru dan zona hijau sebelum mencapai area **finish**. Status perjalanan robot ditampilkan melalui indikator LED di dalam simulasi.

> **Middle Semester Exam — Arsitektur Sistem Robot Cerdas (RET502)**  
> Program Studi D4 Teknologi Rekayasa Robotika  
> Jurusan Teknik Elektro, Politeknik Negeri Batam

---

## 👥 Tim Pengembang

| No. | NIM | Nama |
|:---:|------|------|
| 1 | 4222411014 | Yasin Aprian |
| 2 | 4222411015 | Nabila Maharani Syawitri |
| 3 | 4222411030 | Raja Muhammad Aidilsyah |

---

## 🎯 Gambaran Sistem

Sistem dibagi menjadi beberapa komponen ROS 2 yang memiliki tugas masing-masing:

- **`kuning_pose`**  
  Mengestimasi posisi dan orientasi robot menggunakan plat berwarna kuning. Orientasi robot diperoleh melalui metode PCA.

- **`aruco_pose`**  
  Alternatif estimasi pose dengan mendeteksi marker ArUco ID `0`.

- **`gate_detector`**  
  Mengidentifikasi pasangan bola hijau–merah sebagai gerbang dan menentukan urutan waypoint berdasarkan posisi gerbang terhadap titik awal.

- **`zona_led`**  
  Mengelola deteksi zona biru, zona hijau, serta area finish. Node ini juga memberikan informasi status LED robot.

- **`gate_controller`**  
  Mengatur pergerakan robot berdasarkan pose dan waypoint. Kontrol dilakukan secara proporsional dengan frekuensi sekitar 20 Hz.

- **Launch system**  
  Menjalankan komponen simulasi secara bertahap menggunakan `TimerAction` sehingga proses startup antarnode tidak saling bertabrakan.

---

## 🧩 Alur Komunikasi

Secara umum, data berjalan dengan alur berikut:

```text
                 Gazebo Harmonic
                       │
                       │ ros_gz_bridge
                       ▼
          ┌──────────────────────────┐
          │ Kamera Overhead           │
          │ /kamera_atas/image_raw   │
          │ /kamera_atas/camera_info │
          └────────────┬─────────────┘
                       │
          ┌────────────┼─────────────┐
          ▼            ▼             ▼
   kuning_pose    gate_detector   zona_led
          │            │             │
          │            ▼             │
          │     /gate_waypoints      │
          │                          │
          └────────────┬─────────────┘
                       ▼
                gate_controller
                       │
             ┌─────────┼──────────┐
             ▼         ▼          ▼
          /cmd_vel   /jejak   /zona_tercapai
```

Pose robot dapat berasal dari `kuning_pose` maupun `aruco_pose`, tergantung mode penanda yang dipilih saat menjalankan simulasi.

---

# 📁 Struktur Proyek

Struktur utama repository:

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── SUBMISSION_CHECKLIST.md
│
└── gate_runner_sim/
    ├── package.xml
    ├── setup.py
    ├── setup.cfg
    │
    ├── resource/
    │
    ├── config/
    │
    ├── gate_runner_sim/
    │   ├── aruco_pose.py
    │   ├── kuning_pose.py
    │   ├── gate_detector.py
    │   ├── zona_led.py
    │   └── gate_controller.py
    │
    ├── launch/
    │   ├── lapangan.launch.py
    │   └── semua.launch.py
    │
    ├── models/
    │   └── robot_gerbang/
    │       ├── model.sdf
    │       ├── model_kuning.sdf
    │       └── tekstur ArUco
    │
    ├── worlds/
    │   ├── lapangan.sdf
    │   └── world cadangan lainnya
    │
    ├── rviz/
    │   └── lapangan.rviz
    │
    ├── tools/
    │   ├── buat_world.py
    │   ├── buat_marker.py
    │   └── uji_aruco.py
    │
    └── test/
        ├── ament_copyright
        ├── flake8
        └── pep257
```

---

# ⚙️ Kebutuhan Sistem

Proyek ini ditujukan untuk lingkungan berikut:

- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
- Gazebo Harmonic
- `ros_gz_sim`
- `ros_gz_bridge`
- OpenCV
- NumPy
- `cv_bridge`
- `tf2_ros`
- RViz2

Paket utama dapat dipasang dengan:

```bash
sudo apt update

sudo apt install \
    ros-jazzy-ros-gz \
    ros-jazzy-cv-bridge \
    ros-jazzy-tf2-ros \
    ros-jazzy-rviz2 \
    python3-opencv \
    python3-numpy
```

---

# 📦 Persiapan Workspace

Buat workspace baru kemudian letakkan repository pada direktori `src`:

```bash
mkdir -p ~/gerbang_ws_baru/src
cd ~/gerbang_ws_baru/src

git clone <URL-REPOSITORI-ANDA> .
```

Kemudian kembali ke workspace dan lakukan build:

```bash
cd ~/gerbang_ws_baru

source /opt/ros/jazzy/setup.bash

colcon build --packages-select gate_runner_sim

source install/setup.bash
```

Jika build berhasil, environment workspace harus di-*source* kembali setiap kali membuka terminal baru:

```bash
source /opt/ros/jazzy/setup.bash
source ~/gerbang_ws_baru/install/setup.bash
```

---

# ▶️ Menjalankan Simulasi

## 1. Membersihkan proses simulasi sebelumnya

Sebelum memulai sesi baru, disarankan menghentikan proses Gazebo dan node ROS 2 yang masih berjalan:

```bash
pkill -f "ros2 launch"
pkill -f parameter_bridge
pkill -f rviz2
pkill -f "gz sim"
pkill -f ruby
pkill -f "gate_controller|gate_detector|kuning_pose|zona_led"

sleep 2
```

Untuk memastikan tidak ada proses lama:

```bash
pgrep -af "gate_|kuning|zona_led|gz|ruby|rviz|parameter_bridge"
```

Idealnya tidak ada proses lama yang tersisa.

---

## 2. Menjalankan launch utama

Pada **Terminal 1**:

```bash
cd ~/gerbang_ws_baru
source install/setup.bash

ros2 launch gate_runner_sim semua.launch.py
```

Launch ini menangani komponen utama simulasi, termasuk world, robot, bridge, node ROS 2, dan RViz2.

---

## 3. Membuka GUI Gazebo

Jika GUI Gazebo belum dibuka melalui launch, gunakan **Terminal 2**:

```bash
source /opt/ros/jazzy/setup.bash
gz sim -g
```

GUI ini bersifat opsional apabila simulasi sudah dijalankan dengan mode GUI.

---

## 4. Memulai misi robot

Setelah seluruh node aktif, gunakan **Terminal 3**:

```bash
source /opt/ros/jazzy/setup.bash
source ~/gerbang_ws_baru/install/setup.bash

ros2 service call /mulai std_srvs/srv/Trigger
```

Untuk menghentikan robot secara manual:

```bash
ros2 service call /berhenti std_srvs/srv/Trigger
```

---

# 🔧 Parameter Launch

Launch utama menyediakan beberapa pilihan konfigurasi:

| Parameter | Nilai Awal | Fungsi |
|---|---|---|
| `gui` | `false` | Menentukan apakah GUI Gazebo ikut dijalankan |
| `rviz` | `true` | Mengaktifkan RViz2 dengan konfigurasi yang tersedia |
| `penanda` | `kuning` | Memilih metode estimasi pose robot |

Pilihan `penanda`:

```text
kuning
```

Menggunakan plat kuning dan estimasi orientasi PCA.

atau:

```text
aruco
```

Menggunakan marker ArUco dengan ID `0`.

Contoh menjalankan simulasi menggunakan ArUco sekaligus membuka GUI Gazebo:

```bash
ros2 launch gate_runner_sim semua.launch.py \
    penanda:=aruco \
    gui:=true
```

---

# 📡 Interface ROS 2

Beberapa interface utama yang digunakan sistem:

| Interface | Tipe | Keterangan |
|---|---|---|
| `/kamera_atas/image_raw` | `sensor_msgs/Image` | Citra dari kamera overhead |
| `/kamera_atas/camera_info` | `sensor_msgs/CameraInfo` | Informasi intrinsik kamera |
| `/robot_pose` | `geometry_msgs/PoseStamped` | Estimasi pose robot |
| `/gate_waypoints` | `geometry_msgs/PoseArray` | Posisi waypoint gerbang |
| `/gate_markers` | `visualization_msgs/MarkerArray` | Visualisasi gerbang |
| `/zona_waypoints` | `geometry_msgs/PoseArray` | Waypoint zona |
| `/zona_markers` | `visualization_msgs/MarkerArray` | Visualisasi zona |
| `/robot_markers` | `visualization_msgs/MarkerArray` | Marker visual robot |
| `/led_warna` | `std_msgs/String` | Status warna LED |
| `/cmd_vel` | `geometry_msgs/Twist` | Perintah kecepatan robot |
| `/jejak` | `nav_msgs/Path` | Rekaman lintasan robot |
| `/zona_tercapai` | `std_msgs/String` | Informasi zona yang telah dicapai |
| `/mulai` | `std_srvs/Trigger` | Service untuk memulai misi |
| `/berhenti` | `std_srvs/Trigger` | Service untuk menghentikan misi |

---

# 🚦 Urutan Misi dan LED

Robot menjalankan misi secara bertahap.

| Tahapan | Event | Kondisi LED |
|---|---|---|
| Awal / Gerbang 1–10 | `mulai` | Semua LED mati |
| Zona biru | `biru` | LED biru menyala |
| Keluar zona biru | `biru_lewat` | LED kembali mati |
| Zona hijau | `hijau` | LED hijau menyala |
| Keluar zona hijau | `hijau_lewat` | LED kembali mati |
| Finish | `finish` | LED merah menyala |

Dengan demikian, indikator LED dapat digunakan untuk melihat status tahapan misi secara langsung dari simulasi.

---

# 🧭 Metode Estimasi Pose

Terdapat dua metode yang dapat digunakan.

### Mode plat kuning

Node:

```text
kuning_pose
```

Metode ini melakukan segmentasi warna kuning pada citra kamera. Setelah area robot diperoleh, PCA digunakan untuk memperkirakan arah/orientasi robot.

### Mode ArUco

Node:

```text
aruco_pose
```

Metode ini menggunakan marker ArUco ID `0` yang terdapat pada robot untuk memperoleh posisi dan orientasi.

Mode dapat dipilih ketika launch:

```bash
ros2 launch gate_runner_sim semua.launch.py penanda:=aruco
```

---

# 🚪 Deteksi Gerbang

`gate_detector` mencari pasangan objek:

```text
bola hijau + bola merah
```

Pasangan tersebut dianggap sebagai satu gerbang.

Setelah seluruh gerbang terdeteksi, posisi gerbang diurutkan berdasarkan konfigurasi lintasan dari titik awal robot. Hasilnya dikirim melalui:

```text
/gate_waypoints
```

Waypoint tersebut kemudian digunakan oleh `gate_controller` untuk menentukan arah gerak robot.

---

# 🎮 Kontrol Robot

Pengendalian robot dilakukan oleh:

```text
gate_controller
```

Kontroler bekerja pada sekitar **20 Hz** dan menggunakan pendekatan proporsional terhadap error posisi/orientasi robot terhadap waypoint.

Selain menentukan pergerakan melewati gerbang, controller juga menangani:

- waypoint masuk gerbang,
- waypoint keluar gerbang,
- perpindahan antar zona,
- penghentian robot pada finish,
- pencatatan jejak robot,
- service `/mulai`,
- service `/berhenti`.

---

# 🛠️ Tools

Direktori:

```text
gate_runner_sim/tools/
```

berisi beberapa utilitas pendukung:

| File | Kegunaan |
|---|---|
| `buat_world.py` | Membantu menghasilkan world simulasi |
| `buat_marker.py` | Membuat gambar marker ArUco ID 0 |
| `uji_aruco.py` | Pengujian deteksi marker ArUco secara terpisah |

---

# 🌍 World Gazebo

World utama yang digunakan simulator adalah:

```text
worlds/lapangan.sdf
```

File tersebut menjadi world aktif yang dipanggil oleh launch system.

Beberapa file world lainnya digunakan sebagai cadangan atau arsip pengembangan, seperti:

```text
lapangan_backup.sdf
lapangan_dengan_robot.sdf
lapangan_lama.sdf
lapangan_pagar_lama.sdf
```

File-file tersebut tidak menjadi world utama ketika simulasi standar dijalankan.

---

# 🔍 Pemeriksaan Node

Setelah launch berhasil, daftar node dapat diperiksa menggunakan:

```bash
ros2 node list
```

Node yang digunakan seharusnya tidak muncul secara ganda akibat proses simulasi sebelumnya yang masih berjalan.

Untuk melihat komunikasi topic:

```bash
ros2 topic list
```

Sedangkan untuk memeriksa status waypoint atau pose dapat digunakan:

```bash
ros2 topic echo /robot_pose
```

---

# 🧪 Pengujian Paket

Pengujian bawaan ROS 2 dapat dijalankan dari workspace:

```bash
cd ~/gerbang_ws_baru

colcon test --packages-select gate_runner_sim
```

Kemudian tampilkan hasil pengujian:

```bash
colcon test-result --verbose
```

Pengujian ini membantu memastikan struktur dan kualitas dasar paket tetap sesuai dengan standar ROS 2.

---

# 📚 Catatan Pengembangan

Urutan startup menggunakan `TimerAction` pada launch file untuk memberikan jeda antarkomponen. Pendekatan tersebut digunakan agar Gazebo, bridge, sensor, dan node pemrosesan vision memiliki waktu untuk aktif sebelum controller mulai bekerja.

Hal ini penting karena sistem memiliki beberapa dependency antarnode, terutama pada proses:

```text
Gazebo
   ↓
ros_gz_bridge
   ↓
kamera
   ↓
vision
   ↓
waypoint
   ↓
controller
   ↓
robot
```

---

# 📄 Lisensi

Proyek ini didistribusikan menggunakan **MIT License**. Detail lisensi dapat dilihat pada file:

```text
LICENSE
```

---

## 👨‍💻 Kontributor

Proyek ini dikembangkan sebagai bagian dari **Middle Semester Exam (UTS)** pada mata kuliah **Arsitektur Sistem Robot Cerdas (RET502)**, Program Studi D4 Teknologi Rekayasa Robotika, Politeknik Negeri Batam.

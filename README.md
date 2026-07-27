# UAS E-Learning — Domain: E-Learning Kampus

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![AsyncStorage](https://img.shields.io/badge/AsyncStorage-Local_Persistence-00b894)

> UAS E-Learning merupakan aplikasi mobile berbasis React Native yang dirancang untuk membantu mahasiswa mengakses informasi mata kuliah, memantau progres belajar, serta mengelola profil pengguna. Aplikasi menggunakan AsyncStorage sebagai penyimpanan lokal dan React Navigation untuk navigasi antar halaman.

---

# 📸 Screenshots

| Home Screen | Progress Screen | Profile Screen |
|:---:|:---:|:---:|
| ![Home](assets/foto.png) | ![Progress](assets/fotoo.png) | ![Profile](assets/fotooo.png) |

---

# ✨ Fitur Utama

- ✅ Login dan Register dengan validasi form
- ✅ Menampilkan daftar mata kuliah menggunakan FlatList
- ✅ Halaman detail mata kuliah menggunakan Stack Navigation
- ✅ Menampilkan progres belajar mahasiswa
- ✅ Mengubah foto profil menggunakan **expo-image-picker**
- ✅ Menyimpan data login, profil, dan progres menggunakan **AsyncStorage**
- ✅ Bottom Tab Navigation (Home, Progress, Profile)

---

# 🛠️ Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Framework | React Native + Expo SDK 54 |
| Bahasa | JavaScript (ES6) |
| Navigation | React Navigation (Native Stack + Bottom Tab) |
| Storage | AsyncStorage |
| Device Feature | expo-image-picker |
| HTTP Client | Axios |
| Icons | Expo Vector Icons |
| Build | EAS Build |

---

# 📂 Struktur Project

```text
UAS-Elearning/
│
├── App.js
├── app.json
├── eas.json
├── package.json
│
├── src/
│   ├── navigation/
│   │     └── AppNavigator.js
│   │
│   ├── screens/
│   │     ├── LoginScreen.js
│   │     ├── RegisterScreen.js
│   │     ├── HomeScreen.js
│   │     ├── DetailScreen.js
│   │     ├── ProgressScreen.js
│   │     └── ProfileScreen.js
│   │
│   ├── components/
│   ├── services/
│   └── constants/
│
├── assets/
│   ├── icon.png
│   ├── splash-icon.png
│   ├── adaptive-icon.png
│   └── screenshots/
│         ├── home.png
│         ├── progress.png
│         └── profile.png
│
└── README.md
```

---

# 🚀 Cara Menjalankan

```bash
git clone https://github.com/USERNAME/NAMA_REPOSITORY.git

cd NAMA_REPOSITORY

npm install

npx expo start
```

Selanjutnya scan QR Code menggunakan aplikasi **Expo Go** pada perangkat Android.

---

# 📦 Download APK

> APK hasil build dapat diunduh melalui:

```
https://LINK_APK_DISINI
```

---

# 🌐 Expo Snack

> Jika tersedia:

```
https://snack.expo.dev/
```

---

# 👨‍💻 Developer

**Nama** : Lolo Diko Manik

**NIM** : 243303621222

**Program Studi** : Sistem Informasi

**Universitas** : Universitas Prima Indonesia

**Mata Kuliah** : Pemrograman Mobile (TI-MOBILE-01)

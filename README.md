# README – Geo Project (Praktikum Geolocator Dasar)

## Deskripsi

Aplikasi Flutter ini menggunakan **Geolocator** dan **Geocoding** untuk menampilkan lokasi pengguna (latitude, longitude) serta alamat berdasarkan koordinat GPS.
Fitur utama:

* Dapatkan lokasi saat ini
* Konversi koordinat ke alamat
* Pelacakan lokasi real-time
* Hentikan pelacakan

## File Utama

* **main.dart**: berisi logika aplikasi dan tampilan
* **AndroidManifest.xml**: berisi izin lokasi

## Penjelasan Singkat main.dart

* **_getPermissionAndLocation()** → memeriksa izin lokasi dan GPS.
* **_getAddressFromLatLng()** → mengubah koordinat menjadi alamat.
* **_handleGetLocation()** → menampilkan lokasi & alamat sekali.
* **_handleStartTracking()** → melacak posisi real-time (update tiap 10 meter).
* **_handleStopTracking()** → menghentikan pelacakan.

UI menampilkan koordinat, alamat, pesan error, dan tiga tombol (dapatkan lokasi, mulai lacak, hentikan lacak).

## AndroidManifest.xml

Tambahkan izin di luar tag `<application>`:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

## Dependensi

```yaml
geolocator: ^9.0.2
geocoding: ^2.0.5
```

Jalankan:

```
flutter pub get
```

## Cara Menjalankan

1. Aktifkan GPS dan izin lokasi.
2. Jalankan `flutter run`.
3. Tekan:

   * “Dapatkan Lokasi Sekarang” → tampilkan lokasi & alamat
   * “Mulai Lacak” → mulai pelacakan real-time
   * “Henti Lacak” → hentikan pelacakan

## Hasil

Menampilkan:

```
Lat: -8.2191
Lng: 114.3691
Alamat: Jalan Diponegoro, Banyuwangi, Jawa Timur, Indonesia
```

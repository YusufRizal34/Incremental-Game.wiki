# Technical Design Document
## [Incremental Game]

# Content version history
| Time | Ver | Author | Changes |
|---|---|---|---|
|12-09-2020|0.0|Rizal|Base Game|
|03-10-2020|0.1|Rizal|Save local data|
|03-10-2020|0.1|Rizal|Save cloud data|

## 1 Introduction
Incremental Game adalah sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Pada game ini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

### 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game tap-tap agar dimainkan di sela-sela aktivitas para player.

Tujuan dari game ini adalah mengumpulkan gold, mengunlock dan mengupgrade resource. Player hanya harus mengtap untuk mendapatkan gold sebanyak-banyaknya dan gold ini nantinya dapat digunakan untuk mengupgrade level atau mengunlock resource baru yang bertujuan untuk mendapatkan gold lebih banyak. Selain itu player juga akan mengunlock achievement saat mengunlock resource baru dalam game.

### 1.2 Project Scope
Pada game ini diimplementasikan fitur-fitur berikut :
* Tap objek
* Upgrade Resouces
* Unlock Resources
* Achievement

## 2 Technical Overview
## 2.1 Target System Requirement
Platform/OS: Android 4.4
RAM: 512MB

### Tools Used
| Users | Tool | Use |
|---|---|---|
|Prog|Unity|Ver 2020.3.19f1|
|Prog|Java SDK|jdk_v1.8 and jre_v1.8|
|Prog|Firebase SDK|firebase_unity_sdk_8.3.0|

## Engines & Middleware
Game ini dibuat menggunakan Unity2D game engine.

## File Format
||||
|---|---|---|
|Assets|.png|Image used in game|
|Code script|.cs|Game script|

## File Format
|||
|---|---|
|Platform|Android Mobile|
|Programming Language|C#|

# 3 Technical Feature
## 3.1 Tap
Pada game, fitur ini adalah fitur paling basic dimana suatu area ditap untuk mendapatkan currentcy berupa gold.
#### 3.1.1	Implementation 1 – Gameobject Image
Membuat tap area menggunakan gameobject Image yang alphanya dikurangi menjadi 1 sehingga warnanya tidak akan terlihat. Untuk Rect transform menggunakan stretch atas bawah sehingga dapat menyesuaikan ukuran layar secara vertical. Panjang area tap berukuran sisa dari panjang area resouces.
#### 3.1.2 Selected Implementation
Gameobject Image akan digunakan sebagai tap area karena memiliki pengaturan ukuran yang responsive.

# 4 Technical Design
## 4.1 Class Diagaram
![](https://ibb.co/SQ1T960)
![](https://drive.google.com/file/d/1e7X7UftlmEJ5y_M-vdQdvgD9NItHPPOS/view?usp=sharing)
## 4.2 Activity Diagram
![](https://ibb.co/MRqbb2M)

# Administrative Data
## 5.1 Server
|Item|Value|Note|
|---|---|---|
|Host IP|-||
|Domain Name|-||
|Username|-||
|Password|-||

## 5.2 Database
|Item|Value|Note|
|---|---|---|
|Host IP|-||
|Domain Name|-||
|Server Username|-||
|Server Password|-||
|DB Username|-||
|DB Password|-||

## 5.3 Other
|Item|Value|Note|
|---|---|---|
|Google store account|rizalpati34@gmail.com||
|Apple Developer id|-||
|Username|Yusuf Rizal||
|Password|12345||

# 6 Reusable Codes
## 6.1 Object Pools Module
### 6.1.1 Description
Modul ini digunakan untuk mengimplementasikan konsep object pooling. Pada saat player melakukan tap yang sangat banyak maka text jumlah gold akan diinisiasi akan sangat banyak. Maka dari itu, object pooling ini berfungsi untuk mendisable objek text yang telah diinisiasi tanpa harus mendestroy objek tersebut agar performance tidak menjadi berat.

### 6.1.2 How to Use
Bila terdapat objek text baru yang memerlukan object pooling, tambahkan class TapText sebagai attribute ke dalam class tersebut. Pada class tersebut otomatis akan mendisable objek dalam kurun waktu tertentu dengan default waktu 0.5 detik.
# Content Version History
| Time | Ver | Author | Changes |
| ------ | ------ | ------ | ------ |
| 03/10/2021 | 0.0 | DanyZaky | Initial Document | 
| 03/10/2021 | 0.1 | DanyZaky | Penambahan fitur: save/load user progress (local) | 
| 03/10/2021 | 0.2 | DanyZaky | Penambahan fitur: save/load user progress (cloud) & setup firebase analytics | 

# 1 Introduction
Incremental Game merupakan permainan jaka panjang dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya dari tingkat rendah ke tingkat yang lebih tinggi. 
## 1.1	Purpose & Objective
Incremental Game ditargetkan pada pemain yang sedang ingin meluangkan waktunya jika mereka telah menyelesaikan pekerjaannya.
Target utama dalam game ini adalah untuk mengumpulkan uang sebanyak mungkin guna menaikkan level resource serta melakukan unlock ke resource yang lebih tinggi untuk bisa mendapatkan gold yang lebih banyak lagi.
## 1.2	Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut: 
- Tap Screen
- Resource
- Achievement

# 2 Technical Overview

## 2.1	Target System Requirements
Platform/OS: PC (Windows)
RAM: 1GB
## 2.2	Tools Used
| Users | Tool | Use |
| ------ | ------ | ------ |
| Prog | Unity | Ver 2018.3.3f1 |
| Prog | Java SDK | Jdk_v1.8.0 and jre_v1.8.0 |
| Prog | Firebase | google-services.json |
| Prog | Firebase Unity SDK | FirebaseAnalytics and FirebaseStorage Package |
## 2.3	Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine.
## 2.4	File Format
| Category | Format | Notes |
| ------ | ------ | ------ |
| Assets | .png | Image used in game |
| Code Script | .cs | Game Script |
## 2.5	Technical Code
| Category | Notes |
| ------ | ------ |
| Platform | Android Mobile |
| Programming Language | C# |

# 3 Technical Feature

## 3.1	Tap Screen
Melakukan tap pada screen tap area untuk menambahkan gold
### 3.1.1	Implementation 1 – Rect Transform
Gameobject tapArea menggunakan komponen rect tranform sebagai area tap, 
### 3.1.2	Implementation 2 – Text
Gameobject tapArea menggunakan komponen text sebagai animasi jumlah text yang ditambahkan
### 3.1.3  Selected Implementation
Rect tranform dari unity digunakan untuk membuat sebuah area dari canvas dan text dari unity digunakan untuk menampilkan text dari gameobject tersebut

## 3.2	Resource
Resource berupa level yang berisi komponen button untuk melakukan upgrade serta unlock resource
### 3.2.1	Implementation 1 – Button
Gameobject resource berisi komponen button sebagai fungsi untuk melakukan upgrade dan unlock
### 3.2.2	Selected Implementation
Button dari unity digunakan sebagai tombol trigger untuk menaikkan level atau unlock resource

## 3.3	Achievement
Jika pemain melakukan unlock pada resource tertentu maka akan muncul achievement terkait resource yang terunlock
### 3.1.1	Implementation – Boolean, Enum
Pada gameobject resource akan ada boolean false dan jika sudah melakukan unlock makan boolean tersebut akan true. Dan juga enum untuk mengetahui jenis resource apa yang harus muncul achievementnya terhadap value dari jenis resource
### 3.1.2	Selected Implementation
Tipe data boolean berfungsi sebagai kondisi iya atau tidak sedangkan enum digunakan untuk implementasi pengecekan achievement mana yang harus ditampilkan terhadap value


# 4 Technical Design
## 4.1	Class Diagram
![class diagram](https://github.com/DanyZaky/Agate-ImplementasiFirebase/blob/main/class%20incre.jpg)
## 4.2	Activity Diagram
![activity diagram](https://github.com/DanyZaky/Agate-ImplementasiFirebase/blob/main/act%20incre.jpg)

# 5 Administrative Data
## 5.1 Server
| Item | Value |
| ------ | ------ |
| Host IP | 192.168.100.100 |
| Domain Name | https://console.firebase.google.com |
## 5.2 Storage
| Item | Value |
| ------ | ------ |
| Host IP | 192.168.100.100 |
| Domain Name | gs://incremental-game-dz.appspot.com |
## 5.3 Other
| Item | Value |
| ------ | ------ |
| Project ID | incremental-game-dz |
| Project Number | 349528082398 |
| App ID | 1:349528082398:android:0ada91e86a38b3a6b9bf4f |
| Package Name | com.dz.incrementalgame |
---
title: Cilësimet e përditësimit
titleTemplate: Cilësimet - Udhëzuesit
description: Cilësimet e përditësimit të YTDLnis.
---

# Cilësimet e përditësimit

<nav to="update">

## yt-dlp

yt-dlp duhet përditësuar shpesh për t'u mbajtur në hap me faqet e internetit. Ky ekran tregon versionin e instaluar dhe të lejon të kontrollosh dhe instalosh përditësime.

### Kanali i përditësimit të yt-dlp
- **Stable** (parazgjedhur), zgjidhe këtë nëse nuk e përdor shumë aplikacionin ose nëse nuk shkarkon nga shumë faqe.
- **Nightly**, ka stabilitet të balancuar dhe rekomandohet për shumicën e përdoruesve. Përmban shumicën e rregullimeve që versioni stable shpesh nuk i ka.
- **Master**, më pak i qëndrueshmi, por vjen me rregullimet dhe/ose shtesat më të fundit krahasuar me versionin nightly. Rekomandohet vetëm për përdoruesit e avancuar ose kur është e nevojshme.

Lexo më shumë [këtu](https://github.com/yt-dlp/yt-dlp#:~:text=There%20are%20currently,master-builds.).

### Kanalet e personalizuara
Përditëso nga repository-t e tua të versioneve të yt-dlp, për shembull një fork. Shto një duke i dhënë një emër dhe repository-n në GitHub, pastaj zgjidhe si kanal.

### Përditëso automatikisht yt-dlp
Rekomandohet ta mbash të aktivizuar, pasi yt-dlp duhet përditësuar mjaft shpesh që të vazhdojë të funksionojë!

### Përditëso yt-dlp gjatë shkarkimit
Shton `-U` te komanda e yt-dlp për ta përditësuar në versionin më të fundit para shkarkimit.

## Aplikacioni

### Kanali i përditësimit të aplikacionit
- **Stable** (parazgjedhje), versionet zyrtare.
- **Beta**, versione paraprake që vijnë para një versioni stable. Mund të kenë defekte.
- **Nightly**, një build me ndryshimet më të fundit në repository. Më pak i qëndrueshmi, vetëm për të provuar herët rregullimet dhe veçoritë e reja.

Ndryshimi i kanalit kontrollon menjëherë për përditësime. Kanali shfaqet vetëm te build-et që përditësohen vetë, build-et e dyqaneve si F-Droid përditësohen nga dyqani i tyre.

### Kontrollo për përditësime
Njofton për versione të reja të aplikacionit kur ai hapet. Të dhënat merren nga repository-ja zyrtare në GitHub. Përditësimet shkarkohen me një shirit progresi dhe instalohen me metodën që zgjodhe më poshtë.

### Ndryshimet
Hap faqen e versioneve në GitHub, me ndryshimet e çdo versioni.

## Në sfond

### Kontrollo për përditësime në sfond
Ekzekutohet rreth një herë në ditë kur je online, edhe kur aplikacioni është i mbyllur. Aktiv si parazgjedhje.

### Konfiguro kontrollet në sfond
Zgjidh çfarë kërkon kontrolli në sfond: njoftimin për përditësim të aplikacionit, njoftimet për përditësime të paketave dhe përditësimet e yt-dlp. Këtë mund ta vendosësh edhe te ekrani i mirëseardhjes kur e hap aplikacionin për herë të parë.

## Paketat

Menaxho Python, FFmpeg, JS runtimes dhe aria2c pa e përditësuar aplikacionin. Shih [Paketat](/sq/docs/guides/packages).

## Metoda e instalimit të APK
Hap një zgjedhës me të gjitha mënyrat si aplikacioni mund të instalojë APK: `System` (instaluesi i integruar i Android), `Shizuku` (instalon në sfond, Shizuku duhet të jetë aktiv), dhe aplikacionet instaluese që gjenden në pajisjen tënde. Shih [Paketat](/sq/docs/guides/packages#apk-installation-method).

## Formati

### Renditja e formateve
Si renditen formatet në listën e formateve: `File size`, `Container`, `Codec` ose `ID`.

### Filtri i formateve
`All`, `Suggested` ose `Smallest format (per resolution)`.

### Përditëso formatet
Merr formatet sapo shfaqet karta e shkarkimit.

Shih [Formatet](/sq/docs/guides/formats).

## Rivendos
Rivendos çdo preferencë në këtë ekran.

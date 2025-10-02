# Lab2Web
Ahmad Ibnu Abdillah

TI.24.A.5

312410489

Pemrograman Web
# Kode dan Setiap Perubahan
``` html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CSS Dasar</title>
</head>
<body>
<header>
<h1>CSS Internal dan <i>Inline CSS</i></h1>
</header>
<nav>
<a href="lab2_css_dasar.html">CSS Dasar</a>
<a href="lab2_css_eksternal.html">CSS Eksternal</a>
<a href="lab1_tag_dasar.html">HTML Dasar</a>
</nav>
<!-- CSS ID Selector -->
<div id="intro">
<h1>Hello World</h1>
<p>Kami sedang belajar HTML dan CSS dasar, pada mata kuliah <b>Pemrograman
Web</b> di <i>Universitas Pelita Bangsa</i>. Pelajaran pertama yang kami dapat
adalah membuat tampilan web sederhana dalam rangka mengenal tag-tag dasar HTML
dan CSS.</p>
<!-- CSS Class Selector -->
<a class="button btn-primary" href="#intro">Informasi selengkapnya.</a>
</div>
</body>
</html>
```
![Foto](https://github.com/AhmadIbnuAbdillah/img2/blob/6cf64b8583cba178a0d55ce4819ea9fc76c6255a/Screenshot%202025-10-01%20104246.png)
```css
<head>
<title>CSS Dasar</title>
<style>
body {
font-family:'Open Sans', sans-serif;
}
header {
min-height: 80px;
border-bottom:1px solid #77CCEF;
}
h1 {
font-size: 24px;
color: #0F189F;
text-align: center;
padding: 20px 10px;
}
h1 i {
color:#6d6a6b;
}
</style>
</head>
```
![Foto](https://github.com/AhmadIbnuAbdillah/img2/blob/6cf64b8583cba178a0d55ce4819ea9fc76c6255a/Screenshot%202025-10-01%20104403.png)
```html
<p style="text-align: center; color: #ccd8e4;">
```
![Foto](https://github.com/AhmadIbnuAbdillah/img2/blob/6cf64b8583cba178a0d55ce4819ea9fc76c6255a/Screenshot%202025-10-01%20104530.png)
```css
nav {
background: #20A759;
color:#fff;
padding: 10px;
}
nav a {
color: #fff;
text-decoration: none;
padding:10px 20px;
}
nav .active,
nav a:hover {
background: #0B6B3A;
}
```
```html
<head>
<!-- menyisipkan css eksternal -->
<link rel="stylesheet" href="style_eksternal.css" type="text/css">
</head>
```
![Foto](https://github.com/AhmadIbnuAbdillah/img2/blob/6cf64b8583cba178a0d55ce4819ea9fc76c6255a/Screenshot%202025-10-01%20104912.png)
```css
  /* ID Selector */
#intro {
background: #418fb1;
border: 1px solid #099249;
min-height: 100px;
padding: 10px;
}
#intro h1 {
text-align: left;
border: 0;
color: #fff;
}
/* Class Selector */
.button {
padding: 15px 20px;
background: #bebcbd;
color: #fff;
display: inline-block;
margin: 10px;
text-decoration: none;
}
.btn-primary {
background: #E42A42;
}
```
![Foto](https://github.com/AhmadIbnuAbdillah/img2/blob/6cf64b8583cba178a0d55ce4819ea9fc76c6255a/Screenshot%202025-10-01%20105157.png)
# Soal No.1
 ```css
  body {
  background-color: #f4f4f4;
  font-family: Arial, sans-serif;
}

h1 {
  text-shadow: 2px 2px 5px gray;
  letter-spacing: 2px;
}

p {
  line-height: 1.8;
  color: darkslategray;
}
   ```
Properti yang ditambahkan: text-shadow, letter-spacing, line-height.
# Soal No.2
```html
h1 {...} → berlaku untuk semua elemen <h1> pada halaman.

#intro h1 {...} → berlaku hanya untuk elemen <h1> yang berada di dalam elemen dengan id="intro".
```
# Soal No.3
Prioritas CSS: Inline > Internal > Eksternal.

Browser akan memilih deklarasi dengan prioritas tertinggi.
# Soal No.4
Prioritas: ID > Class > Elemen.

Jika keduanya ada, deklarasi CSS dari ID yang akan ditampilkan.
```html
<p id="paragraf-1" class="text-paragraf">Teks Contoh</p>
```
```css
#paragraf-1 { color: red; }
.text-paragraf { color: blue; }
```
Hasilnya teks berwarna merah karena ID lebih spesifik dibanding Class.

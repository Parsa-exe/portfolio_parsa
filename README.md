# Parsa Ahmadi — Portfolio

وب‌سایت شخصی و نمونه‌کار پارسا احمدی (توسعه‌دهنده وردپرس و طراح وب).
Personal portfolio website — static, pure HTML + CSS, no build step.

## ساختار پوشه‌ها / Structure

```
parsa-portfolio/
├── index.html                  ← صفحه اصلی (ساختار HTML و متن‌ها)
├── README.md
└── assets/
    ├── css/
    │   └── style.css           ← تمام استایل‌ها (رنگ‌ها در :root بالای فایل)
    ├── js/
    │   └── main.js             ← فعلاً خالی؛ سایت نیازی به جاوااسکریپت ندارد
    └── img/
        ├── portrait.webp           ← عکس پرتره بخش اصلی
        ├── project-amata.webp      ← تصویر پروژه Amata Gallery
        ├── project-bahar.webp      ← تصویر پروژه Bahar Gallery
        ├── project-cafe-menu.webp  ← تصویر پروژه Cafe Digital Menu
        └── original/               ← اسکرین‌شات‌های اصلی (PNG، فقط برای نگهداری)
```

## اجرا / Run

فایل `index.html` را مستقیم در مرورگر باز کنید، یا روی هر هاست استاتیک
(GitHub Pages، DirectAdmin و …) کل پوشه را آپلود کنید.

> اتصال اینترنت لازم است چون فونت **Vazirmatn** از Google Fonts بارگذاری می‌شود.

## تغییرات رایج / Common edits

| می‌خواهم… | کجا؟ |
|---|---|
| رنگ‌های سایت را عوض کنم | `assets/css/style.css` ← متغیرهای `:root` (`--accent` رنگ اصلی) |
| پروژه جدید اضافه کنم | `index.html` ← داخل `<div class="projects">` یک `<article class="project">` کپی کنید |
| تصویر پروژه را عوض کنم | فایل جدید را در `assets/img/` بگذارید و `src` همان کارت را تغییر دهید |
| ایمیل / لینک تماس را عوض کنم | `index.html` ← بخش `id="contact"` |
| متن معرفی و مهارت‌ها | `index.html` ← بخش‌های `about` و `skills` |

## نکات تصاویر

- تصاویر پروژه‌ها نسبت ۲:۱ دارند و با `object-fit: cover` نمایش داده می‌شوند.
- فرمت WebP برای سرعت بهتر استفاده شده؛ نسخه PNG اصلی در `assets/img/original/` هست.

## لینک‌ها

- وب‌سایت: https://www.parsahmadi.ir/
- نمونه‌کارها: Amata Gallery، Bahar Gallery، Cafe Digital Menu

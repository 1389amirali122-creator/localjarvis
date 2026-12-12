# 🚀 راهنمای build با GitHub Actions (آسان‌ترین راه)

<div dir="rtl">

این راهنما به شما نشان می‌دهد چگونه بدون نیاز به PC یا نصب هیچ‌چیز، APK را با GitHub Actions build کنید.

## پیش‌نیاز

- یک حساب GitHub رایگان (اگر ندارید، در ۱ دقیقه بسازید: https://github.com/signup)

## مراحل

### مرحله ۱: ساخت repository جدید

1. به https://github.com/new بروید
2. در فیلد **Repository name** بنویسید: `localjarvis`
3. گزینه **Public** را انتخاب کنید (مهم — برای Actions رایگان)
4. تیک **Add a README file** را بزنید
5. روی **Create repository** کلیک کنید

### مرحله ۲: آپلود فایل‌های پروژه

#### روش آسان (با مرورگر):

1. فایل ZIP پروژه را دانلود و extract کنید
2. در صفحه repo خود، روی **Add file → Upload files** کلیک کنید
3. **تمام فایل‌ها و پوشه‌ها** را drag & drop کنید
   - ⚠️ مهم: پوشه `.github` را هم آپلود کنید (مخفی است — در file manager گزینه "show hidden files" را فعال کنید)
4. در پایین صفحه، روی **Commit changes** کلیک کنید

#### روش حرفه‌ای‌تر (با git):

```bash
git clone https://github.com/YOUR_USERNAME/localjarvis.git
cd localjarvis
# کپی تمام فایل‌های پروژه به این پوشه
git add .
git commit -m "Initial commit"
git push
```

### مرحله ۳: انتظار برای build

1. به صفحه repo خود بروید
2. روی تب **Actions** کلیک کنید
3. یک build در حال اجرا می‌بینید (به نام "Build APK")
4. ۵-۱۰ دقیقه صبر کنید (GitHub Actions رایگان است)
5. وقتی build کامل شد (✅ سبز)، روی آن کلیک کنید

### مرحله ۴: دانلود APK

1. در صفحه build، به پایین اسکرول کنید
2. بخش **Artifacts** را پیدا کنید
3. روی **LocalJarvis-debug-apk** کلیک کنید
4. فایل APK دانلود می‌شود! 🎉

### مرحله ۵: نصب روی گوشی

1. فایل APK را روی گوشی کپی کنید
2. روی آن کلیک کنید → **Install**
3. اگر هشدار "Unknown sources" داد، اجازه دهید
4. اپ **LocalJarvis** آماده استفاده! 🚀

## مشکلات رایج

### Build failed?
- تب Actions را باز کنید
- روی build ناموفق کلیک کنید
- خطا را در log ببینید
- اگر مشکل dependencies است، ۱۰ دقیقه صبر کنید و دوباره تلاش کنید (retry)

### پوشه `.github` آپلود نشده?
- GitHub بعضی وقت‌ها پوشه‌های مخفی را آپلود نمی‌کند
- فایل‌های داخل `.github/workflows/build.yml` را دستی ایجاد کنید:
  1. در repo، **Add file → Create new file**
  2. نام: `.github/workflows/build.yml`
  3. محتوای فایل `build.yml` از پروژه را کپی کنید
  4. **Commit changes**

### می‌خواهید دوباره build کنید?
- تب Actions → روی build قبلی کلیک کنید → **Re-run jobs**

## مزایای این روش

- ✅ کاملاً رایگان
- ✅ نیازی به PC ندارید
- ✅ نیازی به نصب Android Studio یا SDK ندارید
- ✅ Build در ۵-۱۰ دقیقه کامل می‌شود
- ✅ APK برای ۹۰ روز ذخیره می‌شود
- ✅ هر بار که کد را تغییر دهید، build خودکار انجام می‌شود

## نکته

اگر می‌خواهید کد را تغییر دهید و build جدید بگیرید:
1. فایل را در GitHub ویرایش کنید
2. **Commit changes**
3. build خودکار شروع می‌شود
4. APK جدید را از Actions دانلود کنید

</div>

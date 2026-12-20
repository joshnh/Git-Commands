دستورهای گیت
============

## نسخه‌های ترجمه‌شده
- [English version (original)](README.md)
- [Versão em português](READMEpt.md)
- [Versión en español](READMEes.md)
- [Türkçe versiyon](READMEtr.md)
- [Azərbaycanca versiya](READMEaz.md)
- [বাংলা সংস্করণ](READMEbn.md)
- [हिन्दी अनुवाद](READMEhi.md)
- [العربية](READMEar.md)
- [Deutsch](READMEger.md)
- [Українська](READMEua.md)
- [मराठी](READMEmr.md)
- [فارسی](READMEfa.md)

___

_فهرستی از دستورهای گیت که بیشتر از آن‌ها استفاده می‌کنم_

*اگر به نام‌های مستعار گیت (Git aliases) من علاقه‌مند هستید، نگاهی به فایل `.bash_profile` من بیندازید که اینجا قرار دارد: https://github.com/joshnh/bash_profile/blob/master/.bash_profile*

--

### دریافت و ایجاد پروژه‌ها

| دستور | توضیح |
| ------- | ----------- |
| `git init` | ایجاد و راه‌اندازی یک مخزن محلی گیت |
| `git clone ssh://git@github.com/[username]/[repository-name].git` | ساخت نسخه‌ای محلی از یک مخزن راه دور |

### اسنپ‌شات‌گیری پایه

| دستور | توضیح |
| ------- | ----------- |
| `git status` | بررسی وضعیت مخزن |
| `git add [file-name.txt]` | افزودن یک فایل به ناحیه آماده‌سازی (staging area) |
| `git add -A` | افزودن همه فایل‌های جدید و تغییرکرده به ناحیه آماده‌سازی |
| `git commit -m "[commit message]"` | ثبت (کامیت) تغییرات |
| `git rm -r [file-name.txt]` | حذف یک فایل (یا پوشه) |
| `git remote -v` | مشاهده مخزن راه دورِ فایل یا دایرکتوری‌ای که هم‌اکنون روی آن کار می‌کنید |

### انشعاب و ادغام

| دستور | توضیح |
| ------- | ----------- |
| `git branch` | فهرست شاخه‌ها (ستاره نشان‌دهنده شاخه فعلی است) |
| `git branch -a` | فهرست همه شاخه‌ها (محلی و راه دور) |
| `git branch [branch name]` | ساخت یک شاخه جدید |
| `git branch -d [branch name]` | حذف یک شاخه |
| `git push origin --delete [branch name]` | حذف یک شاخه راه دور |
| `git checkout -b [branch name]` | ساخت یک شاخه جدید و جابه‌جایی به آن |
| `git checkout -b [branch name] origin/[branch name]` | کلون کردن یک شاخه راه دور و جابه‌جایی به آن |
| `git branch -m [old branch name] [new branch name]` | تغییر نام یک شاخه محلی |
| `git checkout [branch name]` | جابه‌جایی به یک شاخه |
| `git checkout -` | جابه‌جایی به شاخه‌ای که پیش‌تر روی آن بودید |
| `git checkout -- [file-name.txt]` | دور ریختن تغییرات یک فایل |
| `git merge [branch name]` | ادغام یک شاخه در شاخه فعال |
| `git merge [source branch] [target branch]` | ادغام یک شاخه در شاخه مقصد |
| `git stash` | ذخیره موقت تغییرات در دایرکتوری کاری دارای تغییرات ثبت‌نشده |
| `git stash clear` | حذف همه موارد ذخیره‌شده در stash |
| `git stash pop` | اعمال آخرین stash روی دایرکتوری کاری |

### به اشتراک‌گذاری و به‌روزرسانی پروژه‌ها

| دستور | توضیح |
| ------- | ----------- |
| `git push origin [branch name]` | ارسال (push) یک شاخه به مخزن راه دور |
| `git push -u origin [branch name]` | ارسال تغییرات به مخزن راه دور (و به‌خاطر سپردن شاخه) |
| `git push` | ارسال تغییرات به مخزن راه دور (شاخه به‌خاطر سپرده‌شده) |
| `git push origin --delete [branch name]` | حذف یک شاخه راه دور |
| `git pull` | به‌روزرسانی مخزن محلی تا جدیدترین کامیت |
| `git pull origin [branch name]` | دریافت (pull) تغییرات از مخزن راه دور |
| `git remote add origin ssh://git@github.com/[username]/[repository-name].git` | افزودن یک مخزن راه دور |
| `git remote set-url origin ssh://git@github.com/[username]/[repository-name].git` | تنظیم شاخه مبدأ (origin) مخزن روی SSH |

### بررسی و مقایسه

| دستور | توضیح |
| ------- | ----------- |
| `git log` | مشاهده تغییرات |
| `git log --summary` | مشاهده تغییرات (با جزئیات) |
| `git log --oneline` | مشاهده تغییرات (به‌طور خلاصه) |
| `git diff [source branch] [target branch]` | پیش‌نمایش تغییرات پیش از ادغام |

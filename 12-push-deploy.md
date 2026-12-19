# فصل ۱۲ — push و دپلوی: از لپ‌تاپ تا سرور واقعی

> 🎯 **هدف این فصل:** دایره رو کامل می‌کنیم! ایمیج تمیز و آماده‌ای که ساختی رو آپلود (**push**) می‌کنی روی رجیستری (**Docker Hub** یا **GHCR**)، بعد می‌ری روی یک سرور واقعی لینوکسی (**VPS**)، فقط با دو خط دستور می‌کشی پایین (**pull**) و روشنش می‌کنی — به همراه نکات تحریم‌شکن سرور، نظافت دیسک و چک‌لیست امنیت پروداکشن!

---

## ۱۲.۱ — چرخه‌ی انتشار ایمیج: build ⟵ push ⟵ pull ⟵ run

دقیقاً عین منتشر کردن یه پکیج توی `npm`: تو یک‌بار ایمیج رو روی لپ‌تاپ (یا توی GitHub Actions) می‌پزی و می‌فرستی توی انبار (**Registry**)، و از اون به بعد هر سروری توی دنیا می‌تونه دانلود و اجراش کنه:

```mermaid
flowchart LR
    L["لپ‌تاپ تو (یا CI)<br/>docker build"] -->|"docker push<br/>آپلود به انبار"| H["Registry<br/>Docker Hub / GHCR"]
    H -->|"docker pull<br/>دانلود روی سرور"| S["سرور VPS لینوکسی<br/>docker run / compose up"]
```

---

## ۱۲.۲ — آپلود روی Docker Hub

برای اینکه بتونی ایمیجت رو بفرستی توی اکانت Docker Hub خودت، اسمش حتماً باید به شکل **`USERNAME/project:tag`** باشه (دقیقاً مثل آدرس اکانت گیت‌هاب!):

```bash
$ docker login                                  # ورود با نام کاربری و پسورد Docker Hub

$ docker build -t USERNAME/myapi:1.0 .          # ساخت ایمیج با اسم استاندارد رجیستری
$ docker tag myapi:1.0 USERNAME/myapi:1.0       # یا زدن برچسب جدید روی ایمیج قبلی (بدون بیلد مجدد!)

$ docker push USERNAME/myapi:1.0                # آپلود ایمیج روی Docker Hub 🚀
```

> 💡 **تگ‌گذاری حرفه‌ای (نسخه + `latest`):** عادت خیلی خوب اینه که هم تگ دقیق نسخه رو `push` کنی (`USERNAME/myapi:1.0`) و هم تگ `latest` رو آپدیت کنی (`docker tag USERNAME/myapi:1.0 USERNAME/myapi:latest`). با دستور `docker tag` هیچ بیلد جدیدی انجام نمی‌شه؛ فقط یه برچسب اسم جدید می‌چسبه روی همون لایه‌ها و push دومی در حد ۱ ثانیه طول می‌کشه!

حالا روی **هر سیستم یا سروری توی دنیا** فقط کافیه بزنی:

```bash
$ docker run -d -p 3000:3000 USERNAME/myapi:1.0
```

---

## ۱۲.۳ — گزینه‌ی مدرن و محبوب شرکت‌ها: GHCR (رجیستری گیت‌هاب)

اگه کدت روی **GitHub** هست، **GHCR** (**GitHub Container Registry** — رجیستری داخلی خود گیت‌هاب با آدرس `ghcr.io`) یه انتخاب فوق‌العاده تمیز و یکپارچه‌ست — هم برای مخازن خصوصی رایگان‌تره، هم مستقیم به **GitHub Actions** وصل می‌شه:

```bash
$ echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
$ docker tag myapi:1.0 ghcr.io/USERNAME/myapi:1.0
$ docker push ghcr.io/USERNAME/myapi:1.0
```

توی پروژه‌های حرفه‌ای، حتی از لپ‌تاپ خودت هم `push` نمی‌کنی — هر وقت توی گیت‌هاب یه تگ نسخه (`v1.0.0`) یا `push` به `main` می‌زنی، **GitHub Actions** خودکار ایمیج رو بیلد می‌کنه و می‌ندازه توی `ghcr.io`!

---

## ۱۲.۴ — دپلوی واقعی روی سرور لینوکسی (VPS)

یه **VPS** (سرور مجازی لینوکسی — مثل اوبونتو روی سرور ابری) خریدی؟ با `ssh` برو توش و توی ۳ دقیقه سایتت رو بیار بالا:

```bash
# روی سرور — فقط یک بار برای نصب داکر:
$ ssh root@203.0.113.10
$ curl -fsSL https://get.docker.com | sh
$ docker --version

# دپلوی ایمیج خودت:
$ docker pull ghcr.io/USERNAME/myapi:1.0
$ docker run -d --name api \
    -p 80:3000 \
    --restart unless-stopped \
    -e DATABASE_URL="..." \
    ghcr.io/USERNAME/myapi:1.0

$ curl http://203.0.113.10        # 🎉 سایتت با آی‌پی سرور اومد بالا!
```

دو تا فلگ مهم توی دپلوی واقعی:
- **`--restart unless-stopped`:** اگه نصف شب برق دیتاسنتر رفت یا سرور ریبوت شد یا اپ کرش کرد، داکر خودش دوباره کانتینر رو روشن می‌کنه!
- **`-p 80:3000`:** پورت استاندارد وب (۸۰) سرور رو وصل می‌کنه به پورت ۳۰۰۰ کانتینر (توی سایت‌های واقعی معمولاً یه **Nginx** یا **Caddy** جلوی سرور می‌ذارن برای گواهی SSL و `https://`).

> 🇮🇷 **نکته تحریم و میرور برای سرور ایران و لپ‌تاپ:** اگه روی سرور یا سیستم ایران موقع `docker pull` یا `docker build` به خطای `403` یا تایم‌اوت خوردی، از DNS تحریم‌شکن (`shecan.ir` یا `403.online`) یا میرور ابرآروان (`https://docker.arvancloud.ir`) استفاده کن. روی VPS لینوکسی فایل `/etc/docker/daemon.json` رو باز کن و این رو بذار توش (توی Docker Desktop هم توی Settings → Docker Engine):
> ```json
> {
>   "registry-mirrors": ["https://docker.arvancloud.ir"]
> }
> ```
> و بعد سرویس داکر رو روی سرور ری‌استارت کن: `sudo systemctl restart docker`.

### آپدیت کردن به نسخه جدید روی سرور:

```bash
$ docker pull ghcr.io/USERNAME/myapi:1.1
$ docker stop api && docker rm api
$ docker run -d --name api -p 80:3000 --restart unless-stopped \
    -e DATABASE_URL="..." ghcr.io/USERNAME/myapi:1.1
```

### اگه پروژه با Compose هست چطور؟ (راحت‌ترین راه!)

اگه فایل `compose.yaml` داری، روی سرور دیگه اصلاً لازم نیست دستورهای طولانی `docker run` بزنی:

```bash
$ git clone https://github.com/USERNAME/myproj.git && cd myproj
$ nano .env                        # تنظیم متغیرها و پسوردهای واقعی پروداکشن
$ docker compose up -d --build
```

فقط یادت نره برای دیتابیس پروداکشن هم حتماً **Volume** بذاری و **بکاپ‌گیری منظم** (فصل ۹) رو جدی بگیری!

---

## ۱۲.۵ — بهداشت سرور: جلوگیری از پر شدن هارد (`prune`) 🧹

بعد از چند بار آپدیت و بیلد روی سرور، ایمیج‌های قدیمی و کش‌های بلااستفاده کم‌کم دیسک رو پر می‌کنن و یه روز می‌بینی ارور `no space left on device` میده! ماهی یه بار این دو تا رو بزن:

```bash
$ docker system df                 # گزارش دقیق مصرف دیسک داکر
$ docker system prune              # حذف کانتینرهای متوقف + شبکه‌های بی‌استفاده + کش بیلد
$ docker system prune -a           # ⚠️ همراه با حذف همه ایمیج‌هایی که الان کانتینری روشون نیست (با احتیاط!)
```

---

## ۱۲.۶ — چک‌لیست امنیت قبل از انتشار پروداکشن 🔒

قبل از اینکه دکمه‌ی انتشار رو بزنی، این ۷ تیک رو حتماً بزن:

- [ ] **رازها توی `env`، نه توی `Dockerfile`:** هیچ‌وقت `ENV API_SECRET=...` رو ننویس توی Dockerfile؛ همیشه از `-e` یا `.env` امن سرور استفاده کن.
- [ ] فایل `.env` حتماً توی هر دوی **`.gitignore`** و **`.dockerignore`** باشه تا نه توی گیت بره، نه قایمکی بیفته توی ایمیج!
- [ ] توی سرور همیشه از **تگ نسخه دقیق** (مثل `:1.0`) استفاده کن، نه `:latest`.
- [ ] برای دیتابیس توی پروداکشن **`ports:` باز نذار** (فقط از شبکه داخلی Compose با `@db:5432` بهش وصل شو — فصل ۱۰).
- [ ] کانتینر رو با کاربر غیرِ ریشه (**Non-root User**) اجرا کن: توی ایمیج‌های `node:alpine` قبل از `CMD` فقط بذار **`USER node`** تا حتی اگه برنامه‌ات باگ امنیتی داشت، هکر دسترسی `root` داخل کانتینر نگیره!
- [ ] ایمیج پایه رو گاهی دوباره `pull` و ری‌بیلد کن تا آپدیت‌های امنیتی لینوکس بیان روش.
- [ ] پورت مدیریتی داکر (مثل ۲۳۷۵) رو هیچ‌وقت روی اینترنت باز نذار.

---

## ✅ جمع‌بندی فصل

- چرخه انتشار: `build -t owner/name:tag` ← `push` به Docker Hub یا GHCR ← روی سرور `pull` ← `run --restart unless-stopped`.
- با `docker tag` می‌تونی بدون بیلد مجدد، تگ‌های جدید (مثل `latest` و نسخه) به ایمیج بزنی.
- توی سرورهای ایران، تنظیم `registry-mirrors` توی `/etc/docker/daemon.json` یا DNS تحریم‌شکن مشکل دانلود رو حل می‌کنه.
- `docker system df` و `docker system prune` جلوی پر شدن دیسک سرور رو می‌گیرن.
- امنیت پایه: رازها فقط در env، دیتابیس بدون پورت عمومی، و اجرای اپ با `USER node`.

## 📝 تمرین فصل ۱۲

1. یک ایمیج رو با هر دو تگ نسخه (`USERNAME/myapi:1.0`) و `USERNAME/myapi:latest` بساز (یا `tag` بزن) و روی اکانت Docker Hub (یا GHCR) خودت `push` کن.
2. ایمیج رو از سیستم خودت پاک کن (`docker rmi ...`) و دوباره `docker run` رو با اسم رجیستریت بزن تا ببینی چطور از رجیستری خودت دانلود و اجرا می‌شه!
3. *(اگه VPS داری ⭐)* ایمیج رو روی سرور `pull` و `run` کن و با `curl` به آی‌پی سرور جوابش رو بگیر.
4. دستور `docker system df` رو بزن، عددها رو یادداشت کن؛ بعد `docker system prune` بزن و دوباره `df` بگیر — چقدر فضا آزاد شد؟
5. چک‌لیست بخش ۱۲.۶ رو روی فایل `Dockerfile` فصل ۶ یا ۷ پیاده کن (به‌خصوص اضافه کردن `USER node` قبل از `CMD`).

<details><summary>جواب‌ها</summary>

1. 
```bash
docker build -t USERNAME/myapi:1.0 -t USERNAME/myapi:latest .
docker push USERNAME/myapi:1.0
docker push USERNAME/myapi:latest
```
دو تا تگ = دو تا `push`؛ دومی تقریباً آنی تموم می‌شه چون لایه‌ها قبلاً آپلود شدن و فقط یه برچسب جدید ثبت می‌شه!
2. 
```bash
docker rmi USERNAME/myapi:1.0 USERNAME/myapi:latest
docker run -d -p 3000:3000 --name test-pull USERNAME/myapi:1.0
# از روی Docker Hub خودت دانلود و اجرا می‌شه!
docker rm -f test-pull
```
5. توی Dockerfile بعد از `COPY` و قبل از `EXPOSE`/`CMD` اضافه می‌کنی `USER node`؛ حالا وقتی داخل کانتینر `whoami` بزنی به جای `root` می‌گه `node`.

</details>

➡️ **فصل بعد:** برگه‌تقلب طلایی! چیت‌شیت همه‌ی دستورات، فرهنگ اصطلاحات عامیانه دولوپرها (Dev Slang)، ۱۲ ارور معروف و نقشه راه بعد از این دوره!

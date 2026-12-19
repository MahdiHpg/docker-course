# فصل ۹ — Volumes: داده ماندگار و توسعه‌ی زنده

> 🎯 **هدف این فصل:** دو تا دردسر بزرگ رو یک‌جا حل می‌کنیم: (۱) دیتای دیتابیس با حذف کانتینر می‌پره — **Named Volume** نجاتش می‌ده؛ (۲) توی کدنویسی، زدن `docker build` بعد از هر ویرایش خیلی کُنده — **Bind Mount** حلش می‌کنه تا تغییراتت رو همون لحظه زنده ببینی!

---

## ۹.۱ — کانتینرها فراموش‌کار و یکبارمصرف‌ان (**Ephemeral**)

یادت هست توی فصل ۳ گفتیم کانتینرها مثل لیوان یکبارمصرف‌ان؟ توی دنیای داکر به این ویژگی می‌گن **Ephemeral** (موقت / فانی — یعنی هر چی توی دل خود کانتینر بنویسی، با پاک شدن کانتینر دود می‌شه می‌ره هوا!). ببین با چشم خودت:

```bash
$ docker run -d --name db1 -e POSTGRES_PASSWORD=1 postgres:18
# فرض کن صد تا کاربر و سفارش توش ثبت کردی...
$ docker rm -f db1           # حذف کانتینر
$ docker run -d --name db2 -e POSTGRES_PASSWORD=1 postgres:18
# دیتابیس عین روز اول خالیه! همه چیز پرید! 😱
```

علتش اینه که داده‌ها توی لایه‌ی نوشتنی موقتِ خودِ کانتینر بودن. راه نجات؟ **Volume** (ولوم / فلش مموری مجازی بیرون کانتینر)!

فرض کن کانتینر مثل یه **لپ‌تاپ موقته** و **Volume** مثل یه **فلش مموری جدا**! حتی اگه لپ‌تاپ رو بشکنی و بندازی دور (`docker rm`)، فلش مموری سالم روی میز می‌مونه؛ یه کانتینر جدید میاری و فلش رو می‌زنی بهش، همه‌ی اطلاعاتت سر جاشه!

```mermaid
flowchart LR
    subgraph NV["۱. Named Volume (فلش مموری برای دیتابیس 📦)"]
        C1["کانتینر db قدیمی<br/>(حذف می‌شود)"] -->|mount| V["Volume: pgdata<br/>(تحت مدیریت داکر، ماندگار)"]
        C2["کانتینر db جدید"] -->|همان mount| V
    end
    subgraph BM["۲. Bind Mount (پنجره زنده به پوشه لپ‌تاپ 🪟)"]
        HOST["پوشه ./src روی لپ‌تاپ تو"] <-->|"سینک لحظه‌ای دوطرفه"| C3["/app/src داخل کانتینر"]
    end
```

---

## ۹.۲ — Named Volume: فلش مموری امن برای دیتابیس

**Named Volume** (ولوم اسم‌دار) یه فضای ذخیره‌سازیه که خود داکر یه گوشه امن روی هاردت مدیریتش می‌کنه و یه اسم تمیز (مثل `pgdata`) بهش می‌ده:

```bash
$ docker volume ls                     # لیست همه‌ی ولوم‌های سیستم
$ docker volume create pgdata          # ساخت دستی (البته با run/compose خودش ساخته می‌شه)
$ docker volume rm pgdata              # حذف دائمی (⚠️ همه‌ی داده‌ها می‌رن!)
$ docker volume inspect pgdata         # دقیقاً کجای دیسک ذخیره شده؟
```

حالا ببین چطور موقع `docker run` وصلش می‌کنیم:

```bash
$ docker run -d --name db \
  -e POSTGRES_PASSWORD=1 \
  -v pgdata:/var/lib/postgresql \
  postgres:18
#    ↑ اسم ولوم        ↑ مسیر داخل کانتینر (حتماً همین برای postgres:18!)
```

فرمول `-v` ساده و خوش‌حفظه: **`-v اسم_ولوم:مسیر_داخل_کانتینر`**.  
حالا حتی اگه کانتینر `db` رو با `docker rm -f db` منفجر کنی، ولوم `pgdata` سر جاشه! یه کانتینر تازه با همون `-v pgdata:/var/lib/postgresql` بالا بیار، همه‌ی جدول‌ها و رکوردهایت دست‌نخورده برمی‌گردن.

توی `compose.yaml` هم دقیقاً مثل فصل ۸ می‌نویسیم:

```yaml
services:
  db:
    image: postgres:18
    volumes:
      - pgdata:/var/lib/postgresql

volumes:
  pgdata:        # ← باید اسم ولوم رو اینجا ته فایل هم معرفی کنی
```

> 🟡 **تاکید دوباره برای `postgres:18`:** توی Postgres 18 مسیر داده دیگه `/var/lib/postgresql/data` نیست، بلکه **`/var/lib/postgresql`** هست. همیشه همین مسیر رو بزن تا داده‌ها گم نشن!

---

## ۹.۳ — Bind Mount: پنجره زنده از لپ‌تاپ به کانتینر 🪟

**Bind Mount** (اتصال زنده پوشه — یعنی همون پوشه واقعی لپ‌تاپت مستقیم توی کانتینر هم بازه!) یه فرق بزرگ با Named Volume داره: به جای یه اسم ساده، **مسیر واقعی روی سیستم خودت** رو می‌دی:

```bash
$ docker run -d --name web -p 8080:80 \
  -v "$(pwd)/site":/usr/share/nginx/html \
  nginx
```

الان پوشه‌ی `site` روی لپ‌تاپت مستقیم آینه‌ی پوشه سایت داخل کانتینر شده! امتحانش کن:

```bash
$ mkdir -p site
$ echo "<h1>سلام از وب‌سرور زنده داکر!</h1>" > ./site/index.html
$ curl http://localhost:8080
<h1>سلام از وب‌سرور زنده داکر!</h1>     # بدون rebuild، بدون ری‌استارت! ⚡
```

---

## ۹.۴ — استفاده از Bind Mount در Compose برای کدنویسی روزمره ⭐

توی محیط **Development** (توسعه) نمی‌خوای سر هر تغییر توی کد `docker compose up --build` بزنی! این الگوی استاندارد کار با کد زنده‌ست:

```yaml
services:
  api:
    build: .
    volumes:
      - ./src:/app/src          # پوشه سورس لپ‌تاپت ⟷ داخل کانتینر
    environment:
      NODE_ENV: development
```

اگه توی `CMD` کانتینر توسعه بزنی `node --watch server.js` (یا `nodemon`)، به محض اینکه فایل رو توی **VS Code** ذخیره کنی، همون ثانیه داخل کانتینر هم تغییر می‌کنه و سرور خودکار ریلود می‌شه! **حس و حال Hot-reload معمولی، ولی کاملاً ایزوله داخل کانتینر!**

| ویژگی | Named Volume | Bind Mount |
|---|---|---|
| فرمت `-v` | `اسم:مسیر_کانتینر` (`pgdata:/var/...`) | `مسیر_لپ‌تاپ:مسیر_کانتینر` (`./src:/app/src`) |
| صاحبش کیه؟ | موتور داکر مدیریتش می‌کنه | پوشه واقعی توی فایل‌های خودت |
| بهترین کاربرد | **دیتابیس** و داده‌های ماندگار پروداکشن | **سورس کد** موقع برنامه‌نویسی و تست زنده |
| قابل حمل بودن | ۱۰۰٪ مستقل از مسیر سیستم‌عامل تو | وابسته به مسیر پوشه‌ها روی لپ‌تاپ |

---

## ۹.۵ — بکاپ از Volume: چون داده مهم بدون بکاپ ریسکه!

چطور از محتوای یک Named Volume فایل پشتیبان بگیریم؟ با یه ترفند قشنگ: یه کانتینر `alpine` موقت (`--rm`) می‌سازیم، هم به ولوم وصلش می‌کنیم و هم به پوشه فعلی لپ‌تاپ، و با `tar` زیپش می‌کنیم!

```bash
# بکاپ گرفتن از pgdata توی فایل pgdata-backup.tar.gz:
$ docker run --rm -v pgdata:/data -v "$PWD":/backup alpine \
  tar czf /backup/pgdata-backup.tar.gz /data

# برگرداندن بکاپ توی یک ولوم:
$ docker run --rm -v pgdata:/data -v "$PWD":/backup alpine \
  tar xzf /backup/pgdata-backup.tar.gz -C /
```

---

## ۹.۶ — ۴ قانون طلایی ماندگاری داده

1. **دیتابیس بدون Volume = بمب ساعتی!** همیشه برای دیتابیس Named Volume بذار.
2. **موقع کد زدن = Bind Mount**؛ ولی **برای سرور پروداکشن = کد کپی‌شده داخل ایمیج** (`COPY` توی Dockerfile فصل ۷).
3. `docker compose down` به ولوم‌ها دست نمی‌زنه و دیتات امنه؛ ولی `docker compose down -v` کل ولوم‌ها رو می‌پاکه! قبل از زدنش دو بار فکر کن.
4. با `docker system df` ببین ولوم‌ها چقدر جا گرفتن و با `docker volume prune` ولوم‌های بی‌صاحب و اضافه رو پاک کن.

---

## ✅ جمع‌بندی فصل

- کانتینر ذاتاً **Ephemeral** (موقت) هست؛ با `rm` فایل‌های لایه‌اش می‌رن. **Volume** مثل فلش مموری بیرون کانتینر زنده می‌مونه.
- **Named Volume** (`-v pgdata:/var/lib/postgresql`) برای دیتابیس و داده‌های اصلی.
- **Bind Mount** (`-v ./src:/app/src`) برای اتصال زنده پوشه‌ی کد حین توسعه و Hot-reload.
- بکاپ‌گیری از ولوم‌ها با یه کانتینر یکبارمصرف `alpine` و `tar` در چند ثانیه انجام می‌شه.

## 📝 تمرین فصل ۹

1. یک `postgres:18` با Named Volume به اسم `pgdata` بالا بیار (مسیر `/var/lib/postgresql` یادت نره!)، با `psql` یه جدول بساز و ۲ تا عدد بریز توش؛ بعد کانتینر رو با `docker rm -f` بترکون! حالا دوباره یه کانتینر جدید با همون ولوم بالا بیار — داده‌ها هنوز هستن؟
2. تست Bind Mount با nginx: یه پوشه با ۲–۳ تا فایل HTML بساز و به `/usr/share/nginx/html` مانت کن؛ توی ادیتور متنش رو عوض کن و توی مرورگر رفرش بزن تا تغییر فوری رو ببینی.
3. از ولوم `pgdata` تمرین ۱ با ترفند `alpine` یه فایل بکاپ `tar.gz` بگیر و با `ls -lh` حجمش رو ببین.
4. به سرویس `api` توی `compose.yaml` فصل ۸ یه Bind Mount اضافه کن تا پوشه کد رو زنده مانت کنه.
5. با `docker system df` ببین الان `Local Volumes` چقدر از هاردت رو گرفته.

<details><summary>جواب‌ها</summary>

1. 
```bash
docker run -d --name pg -e POSTGRES_PASSWORD=1 -v pgdata:/var/lib/postgresql postgres:18
sleep 3
docker exec -it pg psql -U postgres -c "CREATE TABLE t1(x int); INSERT INTO t1 VALUES (10),(20);"
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=1 -v pgdata:/var/lib/postgresql postgres:18
sleep 3
docker exec -it pg psql -U postgres -c "SELECT * FROM t1;"   # هنوز 10 و 20 سر جاشونن! ✅
docker rm -f pg
```
2. 
```bash
mkdir my-site
echo "<h1>Hello V1</h1>" > my-site/index.html
docker run -d --name live-web -p 8080:80 -v "$(pwd)/my-site":/usr/share/nginx/html nginx
# مرورگر: localhost:8080 -> بعد index.html رو ویرایش کن و دوباره رفرش بزن!
docker rm -f live-web
```
3. `docker run --rm -v pgdata:/data -v "$PWD":/backup alpine tar czf /backup/pgdata-backup.tar.gz /data`

</details>

➡️ **فصل بعد:** راز شبکه‌ی کانتینرها — چطور دو تا کانتینر بدون پورت و IP با اسم همدیگه حرف می‌زنن و چرا `localhost` داخل کانتینر دامه!

# فصل ۸ — Docker Compose: کل استک با یک دستور ⭐

> 🎯 **هدف این فصل:** هیچ پروژه واقعی‌ای تک‌نفره نیست — معمولاً یه **API/اپ** داری کنار یه **دیتابیس** و شاید یه **Redis**. توی این فصل یاد می‌گیری به‌جای حفظ کردن ۱۰ تا دستور طولانی، کل ارکستر رو توی یه فایل به اسم `compose.yaml` بچینی و با **یک دستور** (`docker compose up -d`) همه‌چیز رو هم‌زمان بالا بیاری!

---

## ۸.۱ — مشکل: تایپ کردن ۱۰ تا دستور پشت سر هم هر روز صبح!

بدون **Docker Compose** (داکر کامپوز — رهبر ارکستر کانتینرها)، برای بالا آوردن یه پروژه‌ی ساده باید هر بار این خط‌های دراز رو بزنی:

```bash
docker network create mynet
docker run -d --name db --network mynet -e POSTGRES_PASSWORD=1234 -p 5432:5432 postgres:18
docker run -d --name redis --network mynet -p 6379:6379 redis:7-alpine
docker run -d --name api --network mynet -p 3000:3000 myapi:1.0
```

اگه یکی از فلگ‌ها یادت بره یا همکارت ندونه دقیقاً چی رو با چه پورتی بالا بیاره، پروژه قفل می‌شه!

**راه‌حل حرفه‌ای‌ها:** همه‌ی این کانتینرها و تنظیماتشون رو می‌نویسی توی یه فایل ساده به اسم **`compose.yaml`** (که می‌ره توی Git تا کل تیم دقیقاً همون رو داشته باشن!) و فقط می‌زنی:

```bash
docker compose up -d      # 🚀 کل پروژه با یک دستور بالا اومد!
```

```mermaid
flowchart TB
    YAML["compose.yaml + .env<br/>(نقشه‌ی کل استک در Git)"] -->|"docker compose up -d"| ORCH["Docker Compose (رهبر ارکستر)"]
    ORCH --> API["سرویس api<br/>(از Dockerfile میاد :3000)"]
    ORCH --> DB["سرویس db<br/>(postgres:18 :5432)"]
    API -->|"شبکه داخلی خودکار @db:5432"| DB
    DB -->|"ذخیره امن"| VOL["Volume: pgdata<br/>(/var/lib/postgresql)"]
```

---

## ۸.۲ — اولین `compose.yaml` تو

توی ریشه پروژه (کنار `Dockerfile`) یه فایل بساز به اسم **`compose.yaml`** (فرمت رسمی و جدید داکر همین `compose.yaml` هست):

```yaml
services:
  api:
    build: .                  # از Dockerfile همین پوشه ایمیج بساز
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db

  db:
    image: postgres:18        # ایمیج آماده از Docker Hub بگیر
    environment:
      POSTGRES_PASSWORD: mysecretpass
      POSTGRES_DB: shop
    ports:
      - "5432:5432"
```

> 💡 **یه نکته برای فایل YAML:** فرمت **YAML** (یَمِل) به **فاصله و تورفتگی (Indentation)** خیلی حساسه! همیشه ۲ تا Space بزن و هیچ‌وقت Tab قاطیش نکن.

ببین هر بخش چه معنی‌ای داره:

| کلید توی YAML | معنیش چیه؟ |
|---|---|
| `services:` | لیست کانتینرها؛ به هر کانتینر توی Compose می‌گیم یه **Service** (سرویس) |
| `build: .` | یعنی ایمیجش رو از `Dockerfile` همین پوشه بپز |
| `image: postgres:18` | یعنی ایمیج آماده رو دانلود کن |
| `ports: - "3000:3000"` | همون فلگ `-p 3000:3000` فصل ۳ |
| `environment:` | همون فلگ‌های `-e` برای متغیرهای محیطی |
| `depends_on:` | ترتیب روشن شدن: اول `db` رو روشن کن، بعد `api` رو |

---

## ۸.۳ — چهار دستور طلایی روزمره

```bash
$ docker compose up -d        # بالا آوردن همه سرویس‌ها (اگه بیلد لازم باشه خودش می‌سازه!)
$ docker compose ps           # وضعیت همه‌ی سرویس‌های این پروژه
$ docker compose logs -f api  # لاگ زنده فقط برای سرویس api (بدون اسم = همه سرویس‌ها!)
$ docker compose down         # خاموش و حذف کانتینرها و شبکه (داده‌های Volume دست‌نخورده می‌مونن!)
```

اگه کد سورس `api` رو عوض کردی و می‌خوای ایمیجش دوباره پخته بشه، فقط یه `--build` تنگش بذار:

```bash
$ docker compose up -d --build
```

> 💡 **راحتی کار:** همه دستورات فصل ۵ هم اینجا با پیشوند `docker compose` و **اسم سرویس** کار می‌کنن:  
> مثلاً `docker compose restart db` یا `docker compose exec api sh`!

---

## ۸.۴ — پروژه واقعی: اتصال API به دیتابیس Postgres 18

بیا اپ `myapi` فصل ۶ رو واقعی‌ترش کنیم و وصلش کنیم به دیتابیس Postgres! توی پوشه `myapi` پکیج `pg` رو نصب کن (`npm i pg`) و `server.js` رو اینطوری آپدیت کن:

```js
const express = require("express");
const { Pool } = require("pg");
const app = express();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,   // از environment کانتینر خونده می‌شه!
});

app.get("/", async (req, res) => {
  const { rows } = await pool.query("SELECT version()");
  res.json({ db: rows[0].version.slice(0, 35) });
});

app.listen(3000, () => console.log("API آماده است روی 3000"));
```

و حالا `compose.yaml` کامل:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://postgres:mysecretpass@db:5432/shop   # ← دقت کن: @db نه @localhost!
    depends_on:
      - db

  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: mysecretpass
      POSTGRES_DB: shop
    volumes:
      - pgdata:/var/lib/postgresql   # نگهداری ماندگار داده‌ها (فصل ۹ کامل توضیح می‌دیم!)

volumes:
  pgdata:
```

> 🟡 **هشدار فوق‌العاده مهم برای `postgres:18`:**  
> توی ایمیج رسمی **PostgreSQL 18** به بعد، مسیر پیش‌فرض ذخیره داده‌ها تغییر کرده و دیگه توی `/var/lib/postgresql/data` قدیمی نیست — داده‌ها رفتن توی مسیر **`/var/lib/postgresql`** (و زیرپوشه‌ی نسخه‌دار `/var/lib/postgresql/18/docker`). پس روی Postgres 18 اگه عادت قدیمی `/var/lib/postgresql/data` رو بزنی، داده‌هات با حذف کانتینر می‌پرن! همیشه بنویس:  
> **`- pgdata:/var/lib/postgresql`** ✅

بزن بریم اجرا و تست:

```bash
$ docker compose up -d --build
$ curl http://localhost:3000
{"db":"PostgreSQL 18.4 (Debian 12..."}
```

همین الان API تو داخل یک کانتینر با موفقیت با دیتابیس داخل کانتینر دیگه حرف زد! 🎉 (توی فصل ۱۰ راز اون `@db:5432` رو کامل می‌فهمی!)

---

## ۸.۵ — فایل `.env` در Compose (امنیت رازها ⭐)

حواست هست بالا پسورد دیتابیس رو نوشتیم وسط `compose.yaml`؟ این فایل قراره بره روی GitHub! پسوردت نباید بره توی Git!

الگوی استاندارد شرکت‌ها: یه فایل **`.env`** کنار `compose.yaml` می‌سازی (که توی `.gitignore` هست و هرگز پوش نمی‌شه):

**`.env`:**
```
POSTGRES_PASSWORD=mysecretpass
```

**`compose.yaml`:**
```yaml
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

**Compose** به طور خودکار فایل `.env` کنار خودش رو می‌خونه و `${POSTGRES_PASSWORD}` رو جایگزین می‌کنه!  
*(عادت حرفه‌ای: همیشه یه فایل `.env.example` با مقدارهای الکی مثل `POSTGRES_PASSWORD=changeme` توی گیت بذار تا همکارت بدونه چه متغیرهایی باید توی `.env` خودِش بسازه.)*

---

## ۸.۶ — دستورهای کمکی که خیلی به کارت میان

```bash
$ docker compose up -d --build db      # بالا آوردن یا ری‌بیلد فقط یک سرویس خاص
$ docker compose exec db psql -U postgres   # باز کردن کنسول Postgres بدون نصب روی سیستم خودت
$ docker compose restart api           # ری‌استارت فقط یک سرویس
$ docker compose down -v               # ⚠️ خطرناک! همه‌چیز + Volume ها رو پاک می‌کنه (دیتابیس خالی می‌شه!)
$ docker compose config                # پیش‌نمایش YAML نهایی بعد از جایگزینی .env — عالی برای چک خطا
```

---

## ✅ جمع‌بندی فصل

- **`compose.yaml`** کل سرویس‌های پروژه رو یک‌جا و خوانا تعریف می‌کنه و با `docker compose up -d` همه بالا میان.
- برای بازسازی بعد از تغییر کد: `docker compose up -d --build`.
- با `postgres:18` حتماً ولیوم رو به **`/var/lib/postgresql`** وصل کن.
- `docker compose down` ایمنه (داده‌های Volume می‌مونن)، ولی `down -v` کل داده‌های دیتابیس رو می‌پاکه!
- رازها و پسوردها همیشه توی `.env` (خارج از گیت)، و ارجاع بهشون توی YAML با `${VAR}`.

## 📝 تمرین فصل ۸

1. استک `api + db` بخش ۸.۴ رو توی پوشه `myapi` بساز و با `docker compose up -d --build` بالا بیار؛ بعد با `curl http://localhost:3000` پاسخ Postgres رو ببین.
2. دستورهای `docker compose ps` و `docker compose logs -f api` رو اجرا کن و ببین چطور خروجی‌ها مرتب با اسم سرویس نمایش داده می‌شن.
3. با `docker compose exec db psql -U postgres -d shop` مستقیم وصل شو به کنسول دیتابیس و `\l` رو بزن تا لیست دیتابیس‌ها رو ببینی (برای خروج از psql بزن `\q`).
4. پروژه رو `docker compose down` کن و دوباره `up -d` بزن — آیا دیتابیس و سایت هنوز جواب می‌دن؟
5. پسورد دیتابیس رو ببر توی فایل `.env` و با `docker compose config` چک کن که Compose مقدارش رو درست جایگزین کرده باشه.

<details><summary>جواب‌ها</summary>

1. با `curl http://localhost:3000` (ممکنه ۲–۳ ثانیه طول بکشه تا Postgres آماده شه) خروجی JSON با نسخه PostgreSQL 18 برمی‌گرده.
2. `logs -f api` فقط لاگ سرویس `api` رو می‌ده؛ اگه اسم سرویس رو نذاری همه‌ی سرویس‌ها رو رنگی و کنار هم نشون می‌ده که برای دیباگ زمان بالا اومدن فوق‌العاده‌ست.
3. دستور `\l` لیست دیتابیس‌ها از جمله `shop` رو نشون می‌ده؛ بدون اینکه هیچ ابزاری روی ویندوزت نصب کرده باشی!
4. بله! `down` کانتینرها رو پاک می‌کنه ولی با `pgdata` کاری نداره. وقتی دوباره `up` می‌زنی همه‌چیز سر جاش برمی‌گرده.
5. توی خروجی `docker compose config` می‌بینی `${POSTGRES_PASSWORD}` تبدیل شده به مقدار داخل `.env`.

</details>

➡️ **فصل بعد:** حافظه و ماندگاری! **Volume** چیه، چه فرقی با **Bind Mount** داره و چطور موقع کد زدن بدون rebuild تغییرات رو لحظه‌ای ببینیم!

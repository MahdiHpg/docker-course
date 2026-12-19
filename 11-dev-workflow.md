# فصل ۱۱ — 🚀 داکر در کار روزمره: استک کامل Next.js + Postgres + Prisma

> 🎯 **هدف این فصل:** این همون سناریوی واقعی هر روز توی شرکت‌هاست: دیتابیس و سرویس‌های جانبی داخل کانتینر داکر، و فریم‌ورک وبت (**Next.js**) روی سیستم خودت با **Hot-reload** فوق‌سریع — وصل‌شده به هم با **Prisma** و `compose.yaml` آماده برای کل تیم!

---

## ۱۱.۱ — الگوی محبوب تیم‌های وب: دیتابیس داکری، اپ لوکال

یه سوال خیلی رایج: «موقعی که دارم روی یه پروژه **Next.js** یا **React/Express** کد می‌زنم، باید حتماً خودِ Next.js رو هم بندازم توی کانتینر؟»

جواب بیشتر مهندس‌های حرفه‌ای: **نه! توی حالت توسعه (Dev)، اپ رو روی لپ‌تاپت با `npm run dev` ران کن** تا از سرعت نورِ Hot-reload لذت ببری؛ ولی **دیتابیس (Postgres) و Redis و سرویس‌های سنگین رو بذار توی کانتینر داکر!** اینطوری:
- ویندوزت پر از سرویس‌های سنگین دیتابیس نمی‌شه
- کل تیم دقیقاً روی **یک نسخه‌ی یکسان** از دیتابیس کار می‌کنن
- با یک دستور `docker compose up -d` سر ۵ ثانیه محیط کار آماده‌ست!

```mermaid
flowchart LR
    V["ادیتور تو (VS Code)<br/>npm run dev :3000"] --> N["برنامه Next.js روی لپ‌تاپ<br/>(Hot-reload سریع ⚡)"]
    N -->|"DATABASE_URL<br/>@localhost:5432"| P["Postgres 18<br/>(کانتینر داکر + Volume ماندگار)"]
```

---

## ۱۱.۲ — راه‌اندازی استک کامل در ۵ دقیقه

توی ریشه پروژه‌ی Next.js (یا هر پروژه دیگه)، فایل **`compose.yaml`** رو بساز:

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: myshop
    ports:
      - "127.0.0.1:5432:5432"     # فقط دسترسی امن از خود لپ‌تاپت
    volumes:
      - pgdata:/var/lib/postgresql

volumes:
  pgdata:
```

> 🟡 **هشدار مهم برای `postgres:18`:** توی ایمیج رسمی **PostgreSQL 18**، محل ذخیره‌سازی داده به زیرپوشه‌ی نسخه‌دار داخل `/var/lib/postgresql` منتقل شده؛ پس حتماً ولوم رو به **`/var/lib/postgresql`** مانت کن (نه `/var/lib/postgresql/data` قدیمی)، وگرنه داده‌هات با حذف کانتینر می‌پرن!

حالا توی فایل **`.env`** پروژه، آدرس دیتابیس رو بذار (دقت کن چون Next.js روی لپ‌تاپته نه توی کانتینر، هاستش می‌شه `localhost`!):

```
DATABASE_URL="postgresql://postgres:devpass@localhost:5432/myshop"
```

بزن بریم بالا بیاریمش و **Prisma** رو وصل کنیم:

```bash
$ docker compose up -d
$ sleep 3 && docker compose logs --tail 5 db   # صبر کن تا ببینی آماده اتصال شده

$ npx prisma migrate dev                       # ساخت جدول‌ها مستقیم روی دیتابیس داکری!
$ npm run dev                                  # اجرای Next.js — وصل به Postgres 18 🎉
```

فکرش رو بکن! از این به بعد هر برنامه‌نویس تازه‌ای که پروژه رو از Git کلون کنه، به جای اینکه ۲ ساعت درگیر نصب Postgres و ساخت یوزر و تنظیم پسورد بشه، فقط می‌زنه `docker compose up -d` و `npx prisma migrate dev` و کار رو شروع می‌کنه!

> 🔑 **قانون تیمی:** همیشه فایل `compose.yaml` و یه فایل نمونه **`.env.example`** (بدون پسوردهای واقعی!) رو توی Git کامیت کن تا **Onboarding** (آماده‌سازی محیط برای همکار جدید) توی ۲ دقیقه انجام بشه.

---

## ۱۱.۳ — چرخه کار روزمره‌ات از صبح تا شب

| کاری که می‌خوای بکنی | دستور جادویی |
|---|---|
| شروع کار صبح | `docker compose up -d` |
| ریست کامل و تمیز کردن کل دیتابیس تست | `docker compose down -v && docker compose up -d` و بعد `npx prisma migrate dev` |
| دیدن لاگ‌ها و کوئری‌های دیتابیس | `docker compose logs -f db` |
| ورود به کنسول `psql` (حتی بدون نصب Postgres روی ویندوز!) | `docker compose exec db psql -U postgres -d myshop` |
| چک کردن وضعیت سرویس‌ها | `docker compose ps` |
| پایان کار شب (توقف سریع بدون حذف کانتینر) | `docker compose stop` |

به اون دستور `exec db psql` خوب نگاه کن — لازم نیست حتی یک ابزار اضافی روی ویندوزت نصب کنی؛ کل ابزارهای دیتابیس داخل خود کانتینر آماده نشستن!

---

## ۱۱.۴ — ۳ گیر کلاسیک که حتماً سر راهت سبز می‌شن (و علاجشون!)

**۱) ارور `P1001: Can't reach database server` توی Prisma:**  
فوری بعد از `docker compose up -d` زدی `prisma migrate dev` و خطا خورد؟ طبیعیه! Postgres ۲–۳ ثانیه زمان می‌بره تا پورت ۵۴۳۲ رو باز کنه. اول با `docker compose logs db` چک کن یا از **`healthcheck`** استفاده کن (بخش بعدی رو ببین!).

**۲) ارور `Port 5432 is already allocated`:**  
یعنی از قدیم یه Postgres دیگه روی ویندوزت نصبه و داره روی پورت ۵۴۳۲ گوش می‌ده! دو تا راه سریع داری:  
- یا اون سرویس قدیمی ویندوز رو متوقف کن (توی `services.msc`)،  
- یا توی `compose.yaml` پورت بیرونی داکر رو عوض کن به `"127.0.0.1:5433:5432"` و توی `.env` بنویس `@localhost:5433`! *(برای پیدا کردن اینکه چه برنامه‌ای پورت رو گرفته توی ویندوز بزن `netstat -ano | findstr 5432`).*

**۳) قاطی کردن `localhost` و `db`:**  
حواست باشه: اگه Next.js روی **لپ‌تاپته** ⟵ `localhost`؛ اگه روزی کل Next.js رو هم انداختی **توی کانتینر** (مثل پروداکشن) ⟵ اسم سرویس یعنی `db`!

---

## ۱۱.۵ — پروژه پایانی فصل: استک حرفه‌ای ۳ سرویسه با Healthcheck و Adminer ⭐

بیا فایل `compose.yaml` رو یه لول ببریم بالاتر! این استک علاوه بر **Postgres 18**، یه **Redis** و یه **Adminer** (یه پنل وب سبک و آماده برای دیدن جدول‌های دیتابیس توی مرورگر!) و **Healthcheck** هم داره:

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - pgdata:/var/lib/postgresql
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine

  adminer:
    image: adminer
    ports:
      - "8081:8080"
    depends_on:
      db:
        condition: service_healthy   # ⭐ تا db واقعاً آماده نشه، adminer صبر می‌کنه!

volumes:
  pgdata:
```

چیزهای خفن و جدید این فایل:

| قابلیت | چیکار می‌کنه؟ |
|---|---|
| `healthcheck` | داکر هر ۵ ثانیه نبض `db` رو با `pg_isready` می‌گیره ببینه **واقعاً** آماده کوئریه یا نه |
| `condition: service_healthy` | به `depends_on` می‌گه فقط به روشن شدن اکتفا نکن؛ صبر کن تا `db` **سالم (Healthy)** بشه! |
| `adminer` | مرورگر رو باز کن روی `localhost:8081` — یه داشبورد خوشگل برای دیدن جدول‌های Postgres داری! |
| `${DB_PASSWORD}` | مقادیر حساس از فایل `.env` کناری خونده می‌شن |

بزن `docker compose up -d` — الان با سه خط دستور یه استک کامل شرکتی روی لپ‌تاپت داری! 😎

---

## ✅ جمع‌بندی فصل

- الگوی محبوب توسعه: دیتابیس/ردیس داخل داکر، خود اپ (Next.js) روی لپ‌تاپ با Hot-reload.
- چرخه ورود به هر پروژه تیمی: `git clone` ← `docker compose up -d` ← `prisma migrate` ← `npm run dev`.
- برای `postgres:18` همیشه ولوم رو روی `/var/lib/postgresql` بذار.
- **`healthcheck`** + `service_healthy` یعنی داکر صبر می‌کنه تا دیتابیس **واقعاً** آماده بشه.

## 📝 تمرین فصل ۱۱

1. استک بخش ۱۱.۵ رو با یه فایل `.env` (`DB_PASSWORD=devpass` و `DB_NAME=myshop`) بالا بیار و با `docker compose ps` ستون **STATUS** رو ببین تا `healthy` بشه.
2. مرورگر رو باز کن روی `http://localhost:8081` (Adminer) و وارد دیتابیس شو: توی فیلد **Server** چی باید بنویسی؟ `localhost` یا `db`؟ چرا؟
3. یه جدول تستی با Adminer (یا `exec db psql`) بساز؛ بعد `docker compose down` و دوباره `up -d` بزن و ببین داده‌ات هنوز سر جاشه.
4. ریست کامل محیط توسعه رو تمرین کن: `docker compose down -v && docker compose up -d` — حالا چک کن که دیتابیس عین روز اول خالی و تمیز شده!
5. فایل‌های `compose.yaml` و `.env.example` رو بذار کنار یه پروژه واقعی خودت تا برای گیت و تیم آماده بشه.

<details><summary>جواب‌ها</summary>

1. توی `docker compose ps` اول وضعیت `db` به شکل `(health: starting)` دیده می‌شه و چند ثانیه بعد سبز و `(healthy)` می‌شه و همون لحظه `adminer` استارت می‌خوره!
2. چون **Adminer خودش داخل یه کانتینره** و با `db` توی یه شبکه مشترک Compose نشسته، توی فیلد Server باید بنویسی **`db`** (اسم سرویس)، username=`postgres`، password=`devpass`، Database=`myshop`! از روی لپ‌تاپ خودت برای ابزارهایی مثل Prisma یا DBeaver می‌زنی `localhost:5432`.
3. با `down` خالی، ولوم `pgdata` می‌مونه و جدول هنوز هست.
4. با اضافه کردن `-v` به `down`، ولوم `pgdata` پاک می‌شه و در `up` بعدی یه دیتابیس کاملاً آکبند ساخته می‌شه.

</details>

➡️ **فصل بعد:** وقت دپلوی واقعیه! ایمیجی که ساختی رو بفرست روی رجیستری (**Docker Hub** یا **GHCR**) و روی یه **سرور واقعی لینوکسی (VPS)** بیارش بالا! 🚀

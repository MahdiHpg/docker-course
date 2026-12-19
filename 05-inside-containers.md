# فصل ۵ — داخل کانتینر: exec، متغیرها و دیباگ واقعی

> 🎯 **هدف این فصل:** یاد بگیری دریچه‌ی کانتینر رو باز کنی و بری توش! شل بگیری، فایل‌های داخلش رو ببینی، متغیرهای محیطی رو چک کنی و مثل یک مهندس باتجربه بفهمی چرا یه کانتینر کرش کرده.

---

## ۵.۱ — باز کردن دریچه زیردریایی: `docker exec -it`

یه کانتینر رو مثل **یه زیردریایی در حال حرکت** تصور کن: داره کار خودش رو می‌کنه، ولی گاهی لازم داری دریچه‌اش رو باز کنی، بری داخل اتاق فرمانش و ببینی چه خبره! دستور **`docker exec`** (اجرای دستور داخل کانتینر زنده) دقیقاً همین دریچه‌ست:

```bash
$ docker run -d --name web nginx

$ docker exec -it web bash
root@a1b2c3d4:/#         ← 🎉 الان رسماً داخل لینوکسِ توی کانتینری!
```

بیا این دو تا حرف جادویی **`-it`** رو بشکافیم:
- **`-i`** (**Interactive** — تعاملی): یعنی سیمِ کیبوردت رو وصل نگه دار تا بتونی تایپ کنی!
- **`-t`** (**TTY** — ترمینال مجازی): یعنی یه ظاهر ترمینال قشنگ و رنگی با خط فرمان درست برات بسازه.

به قول دولوپرها، همیشه مثل دوقلوهای به هم چسبیده می‌زنی **`exec -it`** تا مستقیم یه **Shell** (شل / خط فرمان لینوکس) بگیری و بری داخل.

```mermaid
flowchart LR
    T["ترمینال لپ‌تاپ تو<br/>(میزبان)"] -->|"docker exec -it web bash"| SH["شل داخل کانتینر<br/>root@a1b2c3d4:/#"]
    T -->|"docker logs web"| LOG["خروجی stdout / stderr"]
    T <-->|"docker cp (کپی دوطرفه)"| FS["فایل‌سیستم کانتینر"]
    subgraph C["جزیره کانتینر web"]
        SH
        PID["PID 1: nginx (پروسه اصلی زنده)"]
        FS
    end
```

حالا که رفتی توی زیردریایی، یه چرخی بزن:

```bash
root@a1b2c3d4:/# ls                 # فایل‌سیستم لینوکس داخل کانتینر
bin   dev   etc   usr   var   ...

root@a1b2c3d4:/# cat /etc/os-release   # توزیع لینوکس این ایمیج چیه؟
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"

root@a1b2c3d4:/# ps aux             # پروسه‌های این کانتینر — فقط خودش!
USER  PID %CPU COMMAND
root    1  0.0  nginx: master process

root@a1b2c3d4:/# exit               # خروج — کانتینر همچنان زنده می‌مونه ✅
```

> 🔑 **دو تا لحظه‌ی «آهاااا!»:**  
> ۱. وقتی داخل کانتینر می‌زنی `ps aux`، اصلاً پروسه‌های ویندوز یا لپ‌تاپت رو نمی‌بینی! فقط خود `nginx` به عنوان **PID 1** (پروسه‌ی شماره‌ی ۱ — مغز و قلب کانتینر!) اینجاست. این همون ایزوله‌سازی واقعیه.  
> ۲. کانتینر **تا وقتی پروسه شماره‌ی ۱ اون زنده باشه، زنده‌ست!** پس وقتی از `bash` می‌زنی `exit`، فقط خودت از دریچه اومدی بیرون؛ `nginx` هنوز سر جاش داره کار می‌کنه!

---

## ۵.۲ — سرک کشیدن سریع بدون ورود

برای یه کار کوچیک (مثل خوندن یه فایل کانفیگ) لازم نیست کل مسیر بری تو و `exit` بزنی؛ همون بیرون یک دستور بفرست داخل:

```bash
$ docker exec web cat /etc/nginx/nginx.conf      # خوندن فایل کانفیگ
$ docker exec web ls /usr/share/nginx/html       # دیدن فایل‌های سایت
$ docker exec web env | grep -i nginx            # چک کردن متغیرهای محیطی
```

---

## ۵.۳ — جعبه ابزار دیباگ: چرا کانتینرم بالا نمیاد؟ 🚑

این ۴ مرحله، فرمول نجات توی شرکت‌هاست — هر وقت کسی گفت «کانتینرم ترکید!»، بدون هول شدن دقیقاً به همین ترتیب پیش برو:

```bash
$ docker ps -a                      # ۱) کانتینر هست؟ وضعیتش چیه؟
# مثلاً دیدی: Exited (1) — یعنی برنامه با Exit Code 1 (کد خطا) کرش کرده!

$ docker logs --tail 50 my-app     # ۲) لاگ — ۹۰٪ جواب دقیقاً همین‌جاست!

$ docker exec -it my-app sh        # ۳) اگه هنوز روشنه، برو داخل دستی تست کن
# (اگه کانتینر همون لحظه می‌میره و نمی‌شه exec زد، با ایمیجش یه شل موقت بگیر:)
$ docker run -it --rm --entrypoint sh node:22-alpine

$ docker inspect my-app            # ۴) شناسنامه کامل: پورت‌ها، env، مانت‌ها و IP
```

> ⚠️ **نکته طلایی `sh` به جای `bash`:** یادته توی فصل ۴ گفتیم ایمیج‌های `alpine` فوق‌العاده سبک‌ان؟ برای همین سبکی، `bash` روشون نصب نیست — فقط `sh` دارن! پس اگه زدی `docker exec -it x bash` و ارور `executable file not found` داد، نترس؛ یعنی ایمیجت Alpine هست و باید بزنی **`sh`**.

---

## ۵.۴ — `docker inspect`: شناسنامه و پرونده‌ی پزشکی کانتینر

خروجی `docker inspect` یه فایل JSON مفصل با همه‌ی اطلاعات مخفی کانتینره. برای اینکه توش گم نشی، با `--format` دقیقاً همون چیزی رو بکش بیرون که می‌خوای:

```bash
$ docker inspect my-web | grep -A 5 "PortBindings"
$ docker inspect --format '{{.Config.Image}}' my-web     # خروجی: nginx
$ docker inspect --format '{{.State.Status}}' my-web     # خروجی: running
```

---

## ۵.۵ — انتقال فایل بین لپ‌تاپ و کانتینر (`docker cp`)

گاهی وسط دیباگ می‌خوای یه فایل لاگ رو از کانتینر بکشی بیرون یا سریع یه صفحه تستی بفرستی توش:

```bash
$ docker cp my-web:/usr/share/nginx/html/index.html ./      # از کانتینر ⟵ به لپ‌تاپ
$ docker cp ./new-page.html my-web:/usr/share/nginx/html/   # از لپ‌تاپ ⟵ به کانتینر
```

> ⚠️ **یادت بمونه:** `docker cp` مثل چسب‌زخم موقته! تغییری که با `cp` توی کانتینر می‌دی فقط توی همون کانتینر زنده‌ست و اگه کانتینر `rm` شه می‌پره. راه حرفه‌ای نگهداری داده **Volume** (فصل ۹) و راه تغییر کد توی ایمیج **Dockerfile** (فصل ۶) هست.

---

## ۵.۶ — متغیرهای محیطی (Environment Variables) از نگاه داخل

بیا ببینیم اون `-e` که توی فصل ۳ دادیم، داخل کانتینر چطور دیده می‌شه:

```bash
$ docker run -d --name db -e POSTGRES_PASSWORD=secret -e APP_MODE=dev postgres:18

$ docker exec db env | grep -E "POSTGRES|APP_MODE"
POSTGRES_PASSWORD=secret
APP_MODE=dev
```

همون‌طور که می‌بینی، چیزی که از بیرون با `-e` می‌فرستی، مستقیم می‌شینه توی `process.env` برنامه‌ی داخل کانتینر. (توی فصل ۸ می‌بینیم چطور اینا رو با Compose و فایل `.env` خیلی تمیزتر مدیریت کنیم.)

---

## ✅ جمع‌بندی فصل

- **`docker exec -it <name> bash`** = باز کردن دریچه و ورود به شل کانتینر (برای Alpine بزن **`sh`**).
- کانتینر فقط پروسه‌های خودش رو می‌بینه و تا وقتی **PID 1** (پروسه اصلی) زنده باشه، روشن می‌مونه.
- فرمول طلایی ۴ مرحله‌ای دیباگ: `ps -a` ← `logs` ← `exec` ← `inspect`.
- **`docker cp`** برای انتقال سریع فایل حین دیباگه (تغییرش با حذف کانتینر می‌پره).
- متغیرهای `-e` مستقیم می‌رن داخل محیط (`env`) برنامه‌ی توی کانتینر.

## 📝 تمرین فصل ۵

1. `nginx` رو اجرا کن، با `exec -it ... bash` برو داخلش، نسخه دبیانش رو بخون (`cat /etc/os-release`)، ورژن nginx رو ببین (`nginx -v`) و با `exit` بیا بیرون (چک کن کانتینر هنوز روشنه!).
2. بدون ورود به شل، فقط با یک خط `docker exec` فایل `/etc/nginx/nginx.conf` رو بخون و با `grep` کلمه‌ی `worker_processes` رو توش پیدا کن.
3. یه کانتینر با دو تا متغیر محیطی بساز (`-e GREETING="Salam" -e ENV_NAME=test`) و با `docker exec ... env` از داخلش ببینشون.
4. *(چالش دیباگ ⭐)* یه کانتینر بساز که همون لحظه کرش کنه:
   `docker run --name crasher alpine sh -c "echo boom; exit 1"`  
   حالا چرخه‌ی ۴ مرحله‌ای دیباگ رو روش برو: وضعیت و کد خطاش توی `ps -a` چیه؟ توی `logs` چی گفته؟ بعدش پاکش کن.
5. فایل `/usr/share/nginx/html/index.html` رو از کانتینر `nginx` کپی کن روی سیستم خودت و محتواش رو بخون.

<details><summary>جواب‌ها</summary>

1. 
```bash
docker run -d --name my-web nginx
docker exec -it my-web bash
cat /etc/os-release
nginx -v
exit
docker ps   # هنوز Up هست!
```
2. `docker exec my-web grep worker_processes /etc/nginx/nginx.conf`
3. 
```bash
docker run -d --name test-env -e GREETING="Salam" -e ENV_NAME=test nginx
docker exec test-env env | grep -E "GREETING|ENV_NAME"
docker rm -f test-env
```
4. 
```bash
docker run --name crasher alpine sh -c "echo boom; exit 1"
docker ps -a --filter name=crasher     # وضعیت: Exited (1) ← یعنی Exit Code 1
docker logs crasher                    # خروجی: boom
docker rm crasher
```
5. `docker cp my-web:/usr/share/nginx/html/index.html ./` و بعد `cat index.html` (و در آخر `docker rm -f my-web`).

</details>

➡️ **فصل بعد:** دست به کار می‌شیم! اولین **Dockerfile** رو خط به خط می‌نویسیم و پروژه‌ی Node خودمون رو تبدیل به ایمیج می‌کنیم!

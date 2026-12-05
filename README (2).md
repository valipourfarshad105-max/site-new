# افراز پلیمر | کاتالوگ قطعات خودرو

وب‌سایت استاتیک فارسی برای معرفی و جست‌وجوی محصولات و قطعات خودرو. رابط کاربری به زبان فارسی و راست‌چین (`fa-IR` / `RTL`) است و برای هر محصول صفحهٔ معرفی جداگانه دارد.

> **نوع پروژه:** کاتالوگ ایستا با HTML، CSS و JavaScript ساده. این مخزن در وضعیت فعلی فروشگاه اینترنتی کامل نیست؛ سبد خرید، پرداخت آنلاین، پنل مدیریت، پایگاه‌داده و به‌روزرسانی خودکار قیمت یا موجودی ندارد. پیوندهای سفارش در صفحات به تماس تلفنی هدایت می‌شوند.

## امکانات

- نمایش محصولات و دسته‌بندی آن‌ها در صفحهٔ اصلی.
- جست‌وجو در عنوان و توضیحات محصولات.
- فیلتر محصولات بر اساس دسته‌بندی.
- منوی واکنش‌گرا برای نمایش در موبایل.
- صفحهٔ مستقل برای هر محصول، همراه با اطلاعات معرفی، پرسش‌های متداول و راه‌های تماس.
- استفاده از HTML/CSS و JavaScript سمت مرورگر؛ برای اجرای پروژه نیازی به نصب بسته‌های npm نیست.

## محصولات

| محصول | صفحهٔ معرفی |
|---|---|
| دوشاخ استارت پراید | [`products/doshakh-start-pride/doshakh-start-pride.html`](products/doshakh-start-pride/doshakh-start-pride.html) |
| دوشاخ استارت پژو جدید | [`products/doshakh-start-peugeot-new/doshakh-start-peugeot-new.html`](products/doshakh-start-peugeot-new/doshakh-start-peugeot-new.html) |
| دوشاخ استارت پژو قدیم | [`products/doshakh-start-peugeot-old/doshakh-start-peugeot-old.html`](products/doshakh-start-peugeot-old/doshakh-start-peugeot-old.html) |
| کلید لادری پراید | [`products/kelid-ladari-pride/kelid-ladari-pride.html`](products/kelid-ladari-pride/kelid-ladari-pride.html) |
| کلید لادری سمند | [`products/kelid-laddri-samand/kelid-laddri-samand.html`](products/kelid-laddri-samand/kelid-laddri-samand.html) |
| کلید لادری تیبا | [`products/kelid-ladari-tiba/kelid-ladari-tiba.html`](products/kelid-ladari-tiba/kelid-ladari-tiba.html) |
| مهره استپ ترمز پژو | [`products/mohre-stop-tormoz-peugeot/mohre-stop-tormoz-peugeot.html`](products/mohre-stop-tormoz-peugeot/mohre-stop-tormoz-peugeot.html) |
| اورینگ ترموستات پراید یورو ۴ | [`products/o-ring-thermostat-pride/o-ring-thermostat-pride.html`](products/o-ring-thermostat-pride/o-ring-thermostat-pride.html) |
| بوش ته دینام پژو | [`products/bosh-tahe-dinam-peugeot/bosh-tahe-dinam-peugeot.html`](products/bosh-tahe-dinam-peugeot/bosh-tahe-dinam-peugeot.html) |
| دوراهی آب منیفولد پراید | [`products/dorahimanifold-pride/dorahimanifold-pride.html`](products/dorahimanifold-pride/dorahimanifold-pride.html) |
| شاه‌فیوز پراید | [`products/shah-fiooz-pride/shah-fiooz-pride.html`](products/shah-fiooz-pride/shah-fiooz-pride.html) |
| شیلنگ منبع انبساط پژو ۲۰۶ | [`products/shilang-manbae-enbesat-206/shilang-manbae-enbesat-206.html`](products/shilang-manbae-enbesat-206/shilang-manbae-enbesat-206.html) |
| در منبع آب اضافه تیبا | [`products/dar-ab-ezafeh-tiba/dar-ab-ezafeh-tiba.html`](products/dar-ab-ezafeh-tiba/dar-ab-ezafeh-tiba.html) |
| بوش شانه‌ای جعبه فرمان پژو | [`products/bosh-shanei-farman-peugeot/bosh-shanei-farman-peugeot.html`](products/bosh-shanei-farman-peugeot/bosh-shanei-farman-peugeot.html) |
| در منبع روغن هیدرولیک پراید یورو ۴ | [`products/dar-roghan-hydraulic-pride/dar-roghan-hydraulic-pride.html`](products/dar-roghan-hydraulic-pride/dar-roghan-hydraulic-pride.html) |
| بست شیلنگ بخاری پژو ۴۰۵ | [`products/bast-shilang-bokhari-peugeot/bast-shilang-bokhari-peugeot.html`](products/bast-shilang-bokhari-peugeot/bast-shilang-bokhari-peugeot.html) |

## ساختار پروژه

```text
.
├── index.html                 # صفحهٔ اصلی، جست‌وجو و فیلتر محصولات
├── images/                    # تصاویر برند/صفحهٔ اصلی، آیکون و فایل‌های گرافیکی
├── products/
│   ├── <product-slug>/        # پوشهٔ هر محصول
│   │   ├── <product-slug>.html
│   │   ├── <product-slug>.png  # تصویر بندانگشتی
│   │   └── <product-slug>2.png # تصویر اصلی محصول
│   └── ...
└── README.md
```

## اجرای محلی

به نصب dependency یا مرحلهٔ build نیاز نیست. از ریشهٔ مخزن یک وب‌سرور ساده اجرا کنید:

```bash
git clone https://github.com/valipourfarshad105-max/site-new.git
cd site-new
python3 -m http.server 8000
```

سپس این نشانی را در مرورگر باز کنید:

```text
http://localhost:8000/
```

می‌توان `index.html` را مستقیماً نیز باز کرد، اما اجرای وب‌سرور محلی برای بررسی مسیرها و رفتار صفحات پیشنهاد می‌شود. جست‌وجو و فیلتر صفحهٔ اصلی به JavaScript مرورگر نیاز دارند.

## انتشار با GitHub Pages

صفحهٔ ورودی `index.html` در ریشهٔ فعلی مخزن قرار دارد؛ بنابراین می‌توان از انتشار شاخه‌ای استفاده کرد:

1. در GitHub مخزن را باز کنید و به **Settings → Pages** بروید.
2. در بخش **Build and deployment** گزینهٔ **Deploy from a branch** را انتخاب کنید.
3. شاخهٔ `main` و پوشهٔ `/(root)` را انتخاب و ذخیره کنید.
4. پس از پایان انتشار، نشانی‌ای را که GitHub Pages در همان صفحه نمایش می‌دهد باز کنید.

> **نکتهٔ مسیر:** در انتشار به‌صورت Project Pages، سایت معمولاً زیر مسیری مانند `/site-new/` قرار می‌گیرد. پیش از انتشار نهایی، مسیرهای ریشه‌محور (`/`) و نشانی‌های canonical را برای همان دامنه/مسیر تنظیم کنید. اگر از دامنهٔ اختصاصی استفاده می‌کنید، دامنهٔ canonical صفحهٔ اصلی و صفحات محصول باید با هم هماهنگ باشند.

## افزودن یا ویرایش محصول

اطلاعات فهرست در چند بخش صفحهٔ اصلی تکرار شده است؛ هنگام افزودن یا تغییر محصول، این بخش‌ها را با هم هماهنگ نگه دارید:

1. برای محصول پوشه‌ای در `products/<product-slug>/` بسازید و صفحهٔ HTML و تصاویر آن را اضافه کنید.
2. محصول را به آرایهٔ `products` در `index.html` اضافه کنید. مقدارهای `id`، `title`، `description`، `url` و `image` را مطابق فایل‌های واقعی وارد کنید.
3. اگر محصول دستهٔ جداگانه دارد، گزینهٔ متناظر را در فهرست دسته‌بندی‌های صفحهٔ اصلی اضافه کنید؛ `data-category` باید با `id` محصول هماهنگ باشد.
4. در صورت نگه‌داشتن نسخهٔ `<noscript>`، آن را نیز به‌روزرسانی کنید.
5. اطلاعات `ItemList` و داده‌های ساختاریافتهٔ JSON-LD، عنوان، توضیحات، تصویر اشتراک‌گذاری و پیوندهای داخلی را بازبینی کنید.
6. قیمت، واحد فروش (هر عدد یا هر بسته)، تعداد بسته، موجودی، SKU، جنس و سازگاری خودرو را از منبع معتبر تأیید کنید؛ دادهٔ یک محصول را برای محصول دیگر کپی نکنید.
7. پیوند صفحه و تصاویر را با اجرای وب‌سرور محلی بررسی کنید.

## وابستگی‌ها

- **سمت کاربر:** HTML، CSS و JavaScript ساده.
- **ابزار build:** وجود ندارد.
- **منابع خارجی:** بعضی صفحات محصول فونت Vazir و Font Awesome را از CDN بارگذاری می‌کنند. در صورت نیاز به اجرای کاملاً آفلاین، این منابع باید محلی شوند.

## محدودیت‌ها و موارد نیازمند بررسی

این موارد در نسخهٔ فعلی کد مشاهده شده‌اند و بهتر است پیش از انتشار نهایی بررسی شوند:

- مسیر تصویر بنر صفحهٔ اصلی به فایل WebP اشاره می‌کند، در حالی که فایل موجود PNG است؛ نشانی Open Graph نیز باید با فایل واقعی هماهنگ شود.
- بعضی فایل‌های favicon و manifest که در صفحات محصول ارجاع شده‌اند در مخزن وجود ندارند.
- در JSON-LD صفحهٔ اصلی و پنج صفحهٔ محصول خطای قالب‌بندی وجود دارد؛ داده‌های ساختاریافته باید اعتبارسنجی شوند.
- دامنهٔ canonical صفحهٔ اصلی با دامنهٔ canonical صفحات محصول متفاوت است.
- قیمت، تاریخ اعتبار پیشنهاد، SKU و دادهٔ نظرها نیازمند تطبیق با اطلاعات واقعی فروش هستند.
- لینک‌های «وبلاگ» و «دانلود کاتالوگ» در منوی صفحهٔ اصلی در حال حاضر مقصد متناظر ندارند.
- نسخهٔ بدون JavaScript فقط بخشی از محصولات را دارد و CSS فعلی کارت‌های آن را پنهان می‌کند؛ برای دسترس‌پذیری و کشف همهٔ محصولات باید اصلاح شود.

## مجوز و حقوق محتوا

در مخزن فعلی فایل `LICENSE` وجود ندارد؛ بنابراین مجوز بازنشر کد، تصاویر، لوگو یا محتوای برند از روی این مخزن مشخص نیست. پیش از استفاده یا بازنشر خارج از این پروژه، مجوز صاحب اثر را بررسی کنید. اگر انتشار متن‌باز مدنظر است، فایل مجوز مناسب را اضافه کنید.

<div align="center">
  <img src="./logo.png" alt="لوگوی راهنمای مسیر یادگیری" width="140" />
  <h1>🧭 راهنمای مسیر یادگیری مهندسی کامپیوتر</h1>
  <p><strong>Learning Path Finder — انجمن علمی مهندسی کامپیوتر دانشگاه قم</strong></p>

  <p>
    سامانه تعاملی پیوند دروس چارت دانشگاهی مهندسی کامپیوتر به مهارت‌های بازار کار، منابع استاندارد و پروژه‌های عملی رزومه‌ساز
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JS" />
    <img src="https://img.shields.io/badge/RTL-Persian-0d9488?style=flat-square" alt="RTL Persian" />
    <img src="https://img.shields.io/badge/Dark_Mode-Supported-102a43?style=flat-square" alt="Dark Mode" />
  </p>
</div>

---

## 📖 درباره پروژه

بسیاری از دانشجویان مهندسی کامپیوتر — به‌ویژه ورودی‌های جدید — در ابتدای مسیر نمی‌دانند دروس تئوری و چارت دانشگاهی دقیقاً در کدام شاخه صنعتی کاربرد دارند و از چه منابعی باید برای ورود به بازار کار استفاده کنند.

**راهنمای مسیر یادگیری** یک اپلیکیشن وب سبک، سریع و بدون نیاز به بیلد (Zero-Build) است که توسط **انجمن علمی مهندسی کامپیوتر دانشگاه قم** تدوین شده و بر اساس **گرایش مورد علاقه** و **سطح فعلی دانشجو**، نقشه راه گام‌به‌گام سه‌فازی می‌سازد.

---

## ✨ ویژگی‌ها

- **ویزارد تعاملی دو مرحله‌ای:** انتخاب از میان ۷ گرایش اصلی مهندسی کامپیوتر و ۳ سطح دانش (از نوورودی تا آماده بازار کار).
- **تطبیق هوشمند با سطح دانشجو:** در سطوح بالاتر، فازهای مقدماتی به‌عنوان مرور/پیش‌نیاز فشرده می‌شوند و تمرکز روی فاز تخصصی قرار می‌گیرد.
- **ساختار سه‌ستونه در هر فاز:**
  1. 🎓 **درس‌های مرتبط دانشکده** (به همراه دلیل کاربرد هر درس در آن شاخه)
  2. 📚 **منابع و مهارت‌های کلیدی** (دوره‌ها، کتاب‌ها و ابزارهای مرجع)
  3. 💻 **پروژه‌های پیشنهادی عملی** (ایده‌های رزومه‌ساز و سطح‌بندی‌شده برای گیت‌هاب)
- **پیگیری زنده پیشرفت (Live Progress):** چک‌لیست تعاملی برای هر آیتم، نوار پیشرفت کل و هر فاز به‌صورت مجزا، با ذخیره‌سازی خودکار در `localStorage`.
- **جستجو و فیلتر آنی:** جستجو در نام دروس، ابزارها و پروژه‌ها به همراه فیلتر دسته‌بندی.
- **حالت تاریک و روشن (Dark / Light Mode):** پشتیبانی از تشخیص خودکار تم سیستم‌عامل، جلوگیری از پرش تصویر (Anti-FOUC) و ذخیره انتخاب کاربر.
- **چاپ و خروجی PDF استاندارد:** استایل اختصاصی `@media print` با هدر رسمی، لوگو و نمایش وضعیت پیشرفت با ظاهر روشن و خوانا (حتی در صورت فعال بودن دارک مود).

---

## 🗺️ گرایش‌های تحت پوشش

| گرایش | عنوان انگلیسی | محورهای کلیدی |
| :--- | :--- | :--- |
| هوش مصنوعی و یادگیری ماشین | AI & Machine Learning | Python, PyTorch, Scikit-Learn, Transformers, RAG, MLOps |
| توسعه وب فول‌استک | Full-Stack Web Development | HTML/CSS, TypeScript, React, Next.js, Node.js/Django, PostgreSQL, Docker |
| امنیت سایبری و شبکه | Cybersecurity & Networks | Linux, Networking, Wireshark, OWASP, Burp Suite, SIEM, Cryptography |
| برنامه‌نویسی موبایل | Mobile App Development | Flutter/Kotlin, State Management, REST API, SQLite/Room, Clean Architecture |
| علم داده و کلان‌داده | Data Science & Big Data | Statistics, Pandas, Analytical SQL, Power BI, Apache Spark, Airflow, Kafka |
| مهندسی نرم‌افزار و دواپس | Software Engineering & DevOps | Linux, Git, Docker, CI/CD, Nginx, Kubernetes, Terraform, Prometheus |
| سیستم‌های نهفته و سخت‌افزار | Embedded Systems & IoT | C, AVR/Arduino, STM32 (ARM), ESP32/MQTT, FPGA (Verilog), FreeRTOS |

---

## 📁 ساختار پروژه

```text
.
├── index.html      # فایل اصلی شامل ساختار، استایل، منطق برنامه و دیتابیس مسیرها
├── logo.png        # لوگوی سامانه (استفاده در هدر، فوتر، چاپ و Apple Touch Icon)
├── favicon.ico     # آیکون تب مرورگر و تصویر جایگزین (Fallback)
└── README.md       # مستندات پروژه
```

---

## 🚀 نحوه اجرا

این پروژه هیچ وابستگی سمت سرور یا ابزار بیلد ندارد و به‌صورت مستقیم در مرورگر اجرا می‌شود:

1. مخزن را کلون کنید:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. فایل `index.html` را مستقیماً در مرورگر باز کنید یا برای اجرای محلی با یک سرور سبک:
   ```bash
   npx serve .
   ```

---

## 🛠️ شخصی‌سازی و افزودن محتوا

تمام اطلاعات گرایش‌ها و سطوح به‌صورت ساختاریافته درون `index.html` تعریف شده‌اند:

- **`ROADMAP_DATABASE`:** برای افزودن گرایش جدید، ویرایش دروس چارت دانشگاهی، به‌روزرسانی منابع یا اضافه کردن پروژه‌های عملی.
- **`LEVELS_DATA`:** برای ویرایش عناوین و توضیحات سطوح سه‌گانه دانشجو.
- **کلیدهای `localStorage`:**
  - `ce_learning_path_progress_v1`: ذخیره تیک‌های پیشرفت، آخرین گرایش و سطح انتخابی
  - `ce_learning_path_theme`: ذخیره وضعیت تم روشن/تاریک

---

## 🤝 مشارکت در توسعه

اگر پیشنهادی برای بهبود منابع، اضافه کردن گرایش جدید (مثل بازی‌سازی یا بلاک‌چین) یا ارتقای رابط کاربری دارید، خوشحال می‌شویم با ثبت **Issue** یا ارسال **Pull Request** در توسعه پروژه مشارکت کنید.

---

## 🌐 ارتباط با انجمن

- وب‌سایت رسمی: [ceqom.ir](https://ceqom.ir/)
- کانال تلگرام: [@CE_QomUni](https://t.me/CE_QomUni)

---

<div align="center">
  ساخته‌شده با 💙 توسط <strong>انجمن علمی مهندسی کامپیوتر دانشگاه قم</strong>
</div>

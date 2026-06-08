# 🏪 RoboVAI PRO POS
### نظام كاشير ذكي + إدارة مخزون — مصمم للسوق المصري والخليجي

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-pos.robovai.tech-blue?style=for-the-badge)](https://pos.robovai.tech)
[![WMS Live](https://img.shields.io/badge/📦_WMS_Live-pos.robovai.tech/wms-green?style=for-the-badge)](https://pos.robovai.tech/wms/)
[![RoboVAI](https://img.shields.io/badge/By-RoboVAI_Solutions-orange?style=for-the-badge)](https://robovai.tech)
[![Arabic](https://img.shields.io/badge/Language-Arabic_RTL_First-red?style=for-the-badge)](#)
[![Offline](https://img.shields.io/badge/Mode-Offline_100%25-purple?style=for-the-badge)](#)

---

## 🎯 ما هو RoboVAI PRO POS؟

منصة متكاملة لنقاط البيع وإدارة المخزون، تتكوّن من منتجَين مستقلَّين قابلَين للتكامل:

| المكوّن | التقنية | المنصة | النشر |
|---------|---------|--------|-------|
| **SmartPOS WPF** | C# .NET 8 · WPF · EF Core · SQLite | Windows Desktop | مُثبِّت `.exe` اكتفائي |
| **Smart Inventory Pro WMS** | Vanilla JS PWA · Firebase · Dexie.js | أي متصفح (PWA) | GitHub Pages |

---

## ✨ المميزات الرئيسية

### 🖥️ SmartPOS WPF (كاشير سطح المكتب)
- ✅ **Offline 100%** — لا يحتاج إنترنت أبداً
- ✅ نقطة بيع (POS) سريعة — فاتورة في أقل من 3 ثواني
- ✅ سكانر الباركود (USB + كاميرا عبر OpenCvSharp4)
- ✅ إدارة طاولات البلايستيشن والكافيه (Session Management)
- ✅ تقفيل الوردية (Z-Report)
- ✅ إدارة الموردين والحسابات
- ✅ واجهة عربية RTL كاملة (MaterialDesign)
- ✅ رسوم بيانية (LiveCharts + SkiaSharp)
- ✅ نسخة Platinum + نسخ مُخصَّصة للعملاء

### 📦 Smart Inventory Pro WMS (إدارة المخزون — PWA)
- ✅ يعمل من أي جهاز أو متصفح
- ✅ مزامنة Firebase Firestore للفرق
- ✅ تتبع المخزون، الموردين، أوامر الشراء
- ✅ تصدير PDF + Excel
- ✅ توليد باركود (JsBarcode)
- ✅ لوحة تحكم بالرسوم البيانية (Chart.js)
- ✅ إدارة المستخدمين بالأدوار

### 🔗 تكامل الجهازَين
- مصادقة QR بين WPF و WMS (HMAC-SHA256)
- مدير WMS يولّد QR → كاشير WPF يمسحه → تسجيل دخول فوري

---

## 🛠️ التقنيات المستخدمة

**SmartPOS WPF:**
```
.NET 8 · WPF · EntityFramework Core · SQLite
MaterialDesign 5.3.2 · CommunityToolkit.Mvvm
LiveCharts (SkiaSharp) · OpenCvSharp4 · QRCoder
InnoSetup v6.7.1 (installer)
```

**Smart Inventory Pro WMS:**
```
Vite 6.4.2 · Vanilla JS (ES Modules)
Firebase 12 (Firestore + Auth) · Dexie.js 4 (IndexedDB)
Chart.js 4 · jsPDF 3 · xlsx 0.18
Deployed: GitHub Pages
```

---

## 🖼️ Screenshots

> Visit **[pos.robovai.tech](https://pos.robovai.tech)** for full screenshots and live demo.

| Dashboard | POS Screen | Inventory | Sessions |
|-----------|-----------|-----------|---------|
| ![Dashboard](https://pos.robovai.tech/assets/images/01-dashboard.png) | ![POS](https://pos.robovai.tech/assets/images/03-pos.jpeg) | ![Inventory](https://pos.robovai.tech/assets/images/09-inventory.png) | ![Sessions](https://pos.robovai.tech/assets/images/04-sessions.png) |

---

## 💰 نموذج العمل التجاري

| الباقة | السعر | التفاصيل |
|--------|-------|---------|
| نصف سنوي | 3,999 ج.م | ترخيص 6 شهور |
| **الذهبي (الأكثر طلباً)** | **6,999 ج.م** | **سنة كاملة + تحديثات + دعم فوري** |
| مدى الحياة | 19,999 ج.م | رخصة تمليك لجهاز واحد |

> التخصيص متاح! نبرمج أي ميزة تحتاجها تفصيل.

---

## 🏢 من نحن

**RoboVAI Solutions** — شركة برمجيات مصرية متخصصة في حلول ERP والذكاء الاصطناعي للشركات الصغيرة والمتوسطة.

- 🌐 **الموقع:** [robovai.tech](https://robovai.tech)
- 📱 **واتساب:** [+20 112 189 1913](https://wa.me/201121891913)
- 📍 **المقر:** مدينة 6 أكتوبر، مصر 🇪🇬

---

## 🔗 روابط مهمة

- 🌐 [Landing Page — pos.robovai.tech](https://pos.robovai.tech)
- 📦 [WMS System — pos.robovai.tech/wms](https://pos.robovai.tech/wms/)
- 📖 [User Guide](https://pos.robovai.tech/user-guide.html)
- 💬 [Contact on WhatsApp](https://wa.me/201121891913)

---

*صُنع بكل حب وفخر في مصر 🇪🇬 من © 2026 RoboVAI Solutions*

# Stremio WebOS 25 Application

تطبيق Stremio مخصص لأجهزة WebOS 25 التلفاز الذكية.

## 📋 الميزات

- 🎬 تصفح المحتوى (أفلام، مسلسلات)
- 🔍 البحث والفلترة
- 📊 نظام Addons (موافق مع Stremio)
- 🎮 دعم Remote Control WebOS
- 📱 واجهة محسّنة للشاشات الكبيرة

## 🚀 البدء السريع

### المتطلبات

- Node.js 14+
- npm أو yarn

### التثبيت

```bash
cd webos-app
npm install
```

### التطوير

```bash
npm start
```

سيفتح التطبيق على `http://localhost:3000`

### البناء للإنتاج

```bash
npm run build
```

### حزم التطبيق (IPK)

```bash
npm run package
```

## 📁 البنية

```
webos-app/
├── public/
│   ├── appinfo.json           # معلومات تطبيق WebOS
│   ├── index.html
│   └── js/
│       ├── webos-meta.js      # WebOS APIs
│       └── webos-wrapper.js   # WebOS lifecycle
├── src/
│   ├── components/            # مكونات React
│   ├── screens/              # الشاشات الرئيسية
│   ├── services/             # خدمات (API, Storage)
│   └── App.js
├── package.json
└── appinfo.json
```

## 🎮 التحكم بـ Remote

| الزر | الإجراء |
|------|--------|
| ◄ ► ▲ ▼ | التنقل |
| ✓ Enter | التفعيل |
| Back | العودة |

## 🔌 Integration مع stremio-core

التطبيق مصمم للتكامل مع:
- Stremio Addon System
- stremio-core types والـ logic

## 📝 الملاحظات

- التطبيق مُحسّن لدقة 1920x1080 وأعلى
- يدعم الاتجاهات LTR و RTL (العربية)

## 📄 الترخيص

MIT

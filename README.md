# مسودات ناجز - Legal Case Management System

نظام إدارة شامل للدعاوى والملفات القانونية بواجهة ويب حديثة.

## الميزات

- **إنشاء وإدارة الدعاوى**: دعم الدعاوى المدنية والجنائية والتجارية والعمل
- **جدول زمني للأحداث**: تتبع الأحداث المهمة مع تواريخها
- **إدارة الأدلة**: رفع وتنظيم الملفات والصور والفيديوهات والمستندات
- **الأساس القانوني**: توثيق المواد القانونية والأحكام
- **واجهة عربية**: دعم كامل للغة العربية

## البنية التحتية

- **Frontend**: React 18 + Axios
- **Backend**: Node.js + Express
- **Database**: PostgreSQL 15
- **Containerization**: Docker + Docker Compose

## المتطلبات

- Docker و Docker Compose مثبتة على نظامك

## التشغيل

أنشئ ملف `.env` في مجلد المشروع الرئيسي، وضع فيه كلمة مرور قوية وفريدة لقاعدة البيانات:

```dotenv
DB_PASSWORD=replace-with-a-long-random-password
```

لا ترفع ملف `.env` إلى Git؛ الملف مستثنى في `.gitignore`.

ثم شغّل:

```bash
docker compose up --pull always
```

الخدمات مربوطة بواجهة loopback على جهازك فقط:

- Frontend: http://localhost:3001
- Backend API: http://localhost:5001
- Database: localhost:5432

## الاستخدام

1. افتح http://localhost:3001 في المتصفح
2. انقر على "إنشاء دعوى جديدة"
3. املأ البيانات:
   - عنوان الدعوى
   - نوع الدعوى
   - الوصف
   - من قام بالإنشاء
4. انقر على "حفظ"
5. انقر على أي دعوى لعرض التفاصيل والبيانات

## الهيكل

```
masodat-najz/
├── server/               # Backend (Node.js/Express)
│   ├── index.js
│   ├── package.json
│   └── .env
├── client/               # Frontend (React)
│   ├── src/
│   ├── public/
│   └── package.json
├── docker-compose.yml
├── Dockerfile.server
├── Dockerfile.client
└── README.md
```

## المطورون

تم الإنشاء بواسطة Gordon - Docker AI Assistant

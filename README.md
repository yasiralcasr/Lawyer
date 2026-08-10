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

```bash
# من المجلد الرئيسي للمشروع
docker compose up --pull always
```

bashالتطبيق سيكون متاحاً على:

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- Database: localhost:5432

## الاستخدام

1. افتح http://localhost:3000 في المتصفح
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

language## المطورون

تم الإنشاء بواسطة Gordon - Docker AI Assistant

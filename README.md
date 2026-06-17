# Smart Clinic v2.0 — نظام إدارة العيادات الذكي

## تشغيل الـ Frontend (فوري بدون سيرفر)
افتح clinic-ultimate.html في Chrome مباشرة.

## تشغيل الـ Backend (Node.js)
```bash
npm install
cp .env.example .env
npm run dev
```

## بيانات الدخول
- admin / admin123
- doctor / doctor123
- reception / reception123

## هيكل المشروع
```
smart-clinic/
├── backend/
│   ├── controllers/  (10 controllers)
│   ├── services/     (7 services)
│   ├── models/       (7 models)
│   ├── routes/       (10 route files)
│   ├── middleware/   (6 middleware)
│   ├── validators/   (3 validators)
│   ├── helpers/      (4 helpers)
│   ├── utils/        (4 utils)
│   └── config/       (3 config files)
├── frontend/assets/css/
├── docs/API.md
├── .env.example
└── package.json
```

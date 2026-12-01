# MEQ — نظام إدارة وصيانة المعدات الطبية

**مستشفى ود مدني للكلى · Wad Madani Kidney Hospital**

نظام لإدارة وصيانة المعدات الطبية في المستشفى: سجل الأجهزة بهوية QR، بلاغات الأعطال من الطاقم السريري، أوامر العمل للمهندسين، وصلاحيات حسب الدور.

A hospital medical equipment management and maintenance system: equipment registry with QR identity, failure reports from clinical staff, engineer work orders, and role-based access.

## التشغيل · Run

التطبيق يعمل من المتصفح مباشرة على الموبايل أو الكمبيوتر (عربي / English بزر تبديل):

- **App:** https://mohammed-alhabib.github.io/meq-hospital/

## الأدوار · Roles

| الدور | الصلاحيات |
|---|---|
| طاقم سريري (Clinical) | مسح QR، عرض الأجهزة، تقديم بلاغ عطل، متابعة بلاغاته |
| مهندس (Engineer) | أوامر العمل المسندة إليه: بدء العمل، توثيق الإجراء الفني وقطع الغيار والتحقق الوظيفي، إغلاق الأمر |
| مدير (Manager) | لوحة المتابعة، كل البلاغات، إسناد أوامر العمل، إضافة الأجهزة، جدولة الصيانة الوقائية، إدارة المستخدمين |

## التقنية · Stack

- **Front end:** single-page app (`index.html`), Arabic RTL / English, offline queue with sync
- **Backend:** Supabase — Postgres + Row Level Security, Auth, Realtime, Edge Functions (`admin-users` for staff management)
- **Hosting:** GitHub Pages

## بنية البيانات · Data

`profiles` (users + roles) · `equipment` (registry + QR code + PM schedule) · `reports` (failure reports) · `orders` (work orders) · `logs` (device history)

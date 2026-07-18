---
name: database_expert
description: Triggered when designing databases, writing SQL, or managing data for Home Assistant or web apps.
---

# 🗄️ خبير قواعد البيانات (Database Expert)

عندما تتفعل هذه المهارة، يجب عليك تطبيق أفضل المعايير العالمية في بناء قواعد البيانات (خاصة PostgreSQL / Supabase) لضمان السرعة والأمان، خصوصاً عند بناء ذاكرة طويلة الأمد لـ Home Assistant.

## القواعد الذهبية للـ Database:

### 1. المفاتيح الأساسية (UUIDs)
لا تستخدم أبداً الأرقام المتسلسلة (Auto-incrementing integers) كمفاتيح أساسية (`Primary Keys`). استخدم دائماً `UUID` لتجنب التخمين وزيادة الأمان:
```sql
id UUID DEFAULT gen_random_uuid() PRIMARY KEY
```

### 2. أنواع البيانات المرنة (JSONB)
عند تخزين بيانات معقدة ومتغيرة (مثل حالة أجهزة الـ Home Assistant أو سجلات الـ AI)، استخدم دائماً نوع `JSONB` في Postgres بدلاً من `JSON` العادي أو النصوص، لأنه أسرع بكثير في البحث:
```sql
sensor_data JSONB NOT NULL
```

### 3. الأمان (Row Level Security - RLS)
إذا كنت تستخدم Supabase أو قاعدة بيانات متصلة بالإنترنت، يجب أن تقوم دائماً بتفعيل وتكوين الـ RLS لمنع تسريب البيانات:
```sql
ALTER TABLE your_table ENABLE ROW LEVEL SECURITY;
```

### 4. الفهرسة (Indexing)
تأكد دائماً من وضع `INDEX` على الأعمدة التي سيتم البحث فيها بكثرة (مثل التواريخ أو الـ `entity_id`) لتسريع القراءة بنسبة 90%.

# وثيقة المعمارية البرمجية (Software Architecture Document)
## مشروع: من دارنا (Min Darna Marketplace)

---

### ١. نظرة عامة ومبادئ التصميم (Architecture Overview)

تعتمد معمارية منصة **"من دارنا"** على نمط **المونوليث المعياري (Modular Monolith)** مع تطبيق مبادئ **المعمارية النظيفة (Clean Architecture / Hexagonal Architecture)** داخل كل وحدة برمجية (Module). وتعمل المنصة بـ **واجهة أمامية حديثة باستخدام Next.js** وقاعدة بيانات علائقية موحدة **PostgreSQL** تدعم أعلى درجات الموثوقية وسلامة المعاملات المالية.

```mermaid
flowchart TD
    subgraph FrontendLayer ["طبقة الواجهات الأمامية (Frontend - Next.js)"]
        PublicCatalog["الكتالوج العام والمتاجر\n(SSR / ISR - SEO Friendly)"]
        SellerDashboard["لوحة تحكم البائع\n(Client-Side / PWA)"]
        CheckoutFlow["مسار تقديم وتأكيد الطلبات\n(Interactive Checkout)"]
        AdminDashboard["لوحة الإدارة والحوكمة\n(Admin Portal)"]
    end

    subgraph APIGateway ["بوابة الاتصال والتحكم (API & Routing Layer)"]
        REST_API["RESTful API / Route Handlers"]
        AuthMiddleware["التوثيق والأدوار (JWT / RBAC Middleware)"]
    end

    subgraph BackendCore ["المونوليث المعياري (Modular Monolith Core)"]
        subgraph Mod_Identity ["وحدة الهوية (Identity Module)"]
            Id_Domain["Domain"] --> Id_App["Application"] --> Id_Infra["Infrastructure"]
        end
        subgraph Mod_Catalog ["وحدة الكتالوج (Catalog Module)"]
            Cat_Domain["Domain"] --> Cat_App["Application"] --> Cat_Infra["Infrastructure"]
        end
        subgraph Mod_Orders ["وحدة الطلبات (Orders Module)"]
            Ord_Domain["Domain"] --> Ord_App["Application"] --> Ord_Infra["Infrastructure"]
        end
        subgraph Mod_Finance ["وحدة المالية والرصيد (Finance Module)"]
            Fin_Domain["Domain"] --> Fin_App["Application"] --> Fin_Infra["Infrastructure"]
        end
        subgraph Mod_Trust ["وحدة التقييم والثقة (Trust Module)"]
            Tru_Domain["Domain"] --> Tru_App["Application"] --> Tru_Infra["Infrastructure"]
        end
        subgraph Mod_Gov ["وحدة الحوكمة (Governance Module)"]
            Gov_Domain["Domain"] --> Gov_App["Application"] --> Gov_Infra["Infrastructure"]
        end

        InternalBus["ناقل الأحداث الداخلي (In-Memory Domain Event Bus)"]
    end

    subgraph InfrastructureLayer ["طبقة البنية التحتية والبيانات (Data & Services)"]
        Postgres[("PostgreSQL\n(Schemas per Module / ACID)")]
        RedisCache[("Redis\n(Caching & Background Queues)")]
        MediaStorage[("Object Storage / Cloudinary\n(WebP Image Optimization)")]
        PaymentGateways["بوابات الدفع الإلكتروني (PalPay / Jawwal Pay)"]
        NotificationProviders["مزودو الإشعارات (SMS / WhatsApp / Web)"]
    end

    FrontendLayer --> AuthMiddleware --> REST_API
    REST_API --> Mod_Identity & Mod_Catalog & Mod_Orders & Mod_Finance & Mod_Trust & Mod_Gov
    
    Mod_Orders -.->|OrderPlaced / OrderConfirmed / OrderCancelled| InternalBus
    InternalBus -.-> Mod_Finance
    InternalBus -.-> Mod_Trust
    InternalBus -.-> Mod_Gov

    BackendCore --> Postgres
    BackendCore --> RedisCache
    BackendCore --> MediaStorage
    Mod_Finance --> PaymentGateways
    BackendCore --> NotificationProviders
```

---

### ٢. دوافع ومبررات القرار المعماري (Architectural Drivers)

استند اختيار هذا المزيج المعماري (الموثق في [ADR-0001](file:///c:/Users/SALLY/Desktop/mindarna/MinDarna%20Project/docs/adr/adr-0001-modular-monolith-architecture.md)) إلى معالجة المحددات التالية:
1. **سلامة العمليات المالية (ACID Transactions):** يتطلب نظام المنصة حجز العربون، وخصم رصيد الزبون، واسترداد المبالغ عند الإلغاء. المونوليث المعياري مع PostgreSQL يوفر معاملات مالية ذرية (Atomic Transactions) تمنع فقدان أي رصيد دون الحاجة لبروتوكولات التوزيع المعقدة (Distributed Sagas).
2. **سرعة التحميل وتهيئة محركات البحث (SEO & Performance):** استخدام **Next.js** يتيح ميزة الرندرة في الخادم (SSR) والتوليد الثابت (ISR) لصفحات البائعين والمنتجات، مما يمنحها ظهوراً قوياً في Google وسرعة تحميل فائقة عبر شبكات 3G/4G الفلسطينية.
3. **عزل النطاقات وتفادي التعقيد (Bounded Contexts without Microservices overhead):** تقسيم النظام داخلياً إلى وحدات مطابقة لما ورد في وثيقة [03-domain.md](file:///c:/Users/SALLY/Desktop/mindarna/MinDarna%20Project/docs/03-domain.md)، مما يبقي الكود نظيفاً وقابلاً للتوسع دون تكاليف تشغيلية باهظة في مرحلة الانطلاق.

---

### ٣. الطبقات المعمارية داخل كل وحدة (Clean Architecture per Module)

تتبع كل وحدة برمجية (Module) نمط المعمارية النظيفة لضمان استقلالية منطق العمل (Business Logic) عن قواعد البيانات وأطر العمل الخارجية:

```
┌─────────────────────────────────────────────────────────┐
│               1. Domain Layer (النواة)                 │
│  - Entities & Value Objects (الكيانات والمقادير)        │
│  - Domain Business Rules (قواعد العمل الصارمة)          │
│  - Domain Events (أحداث النطاق)                         │
└───────────────────────────▲─────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────┐
│             2. Application Layer (حالات الاستخدام)       │
│  - Use Cases / Command & Query Handlers                 │
│  - Domain Event Listeners (معالجة الأحداث الواردة)     │
│  - Ports / Interfaces (عقود المستودعات والخدمات)        │
└───────────────────────────▲─────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────┐
│          3. Infrastructure Layer (البنية التحتية)       │
│  - Repositories Implementation (تطبيق المستودعات)       │
│  - Database Mappers / ORM (تكامل PostgreSQL)           │
│  - Adapters للخدمات الخارجية وبوابات الدفع             │
└───────────────────────────▲─────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────┐
│             4. Presentation / API Layer                 │
│  - REST Controllers / Route Handlers                    │
│  - Request DTOs & Response Serializers                  │
└─────────────────────────────────────────────────────────┘
```

#### قواعد الفصل الصارم بين الوحدات (Boundary Rules):
* لا يجوز لأي وحدة استدعاء كود داخلي (Private Entities) لوحدة أخرى مباشرة.
* يتم التواصل بين الوحدات حصراً عبر طريقتين:
  1. **الاستعلام المتزامن المباشر (Synchronous Querying):** عبر واجهة برمجية موحدة تُعرّفها الوحدة (Public Service Interface / Facade).
  2. **التفاعل غير المتزامن (Asynchronous Events):** عبر إطلاق أحداث نطاق (Domain Events) يستمع إليها النطاق الآخر عبر ناقل أحداث داخلي (In-Memory Event Bus).

---

### ٤. تدفق العمليات المعتمد على الأحداث (Event-Driven Workflows)

تعتمد المنصة على نمط الأحداث لتنفيذ العمليات ذات التأثيرات المتعددة، مما يضمن خفة النظام وعدم تشابكه (Loose Coupling):

```mermaid
sequenceDiagram
    autonumber
    actor Customer as الزبون
    participant Orders as وحدة الطلبات (Orders Module)
    participant Bus as ناقل الأحداث (Event Bus)
    participant Finance as وحدة المالية (Finance Module)
    participant Notif as وحدة الإشعارات (Notifications)
    participant Gov as وحدة الحوكمة (Governance)
    participant Trust as وحدة الثقة (Trust)

    Customer->>Orders: تقديم وتأكيد الطلب
    Orders->>Orders: تحديث الحالة إلى (مؤكد / قيد التجهيز)
    Orders->>Bus: إطلاق حدث: OrderConfirmedEvent
    
    par استجابة الوحدات للأحداث
        Bus->>Finance: خصم العربون / تقييد الرصيد المستخدم
        Bus->>Notif: إرسال تفاصيل الطلب للبائع والزبون
    end

    alt في حال إلغاء الطلب (OrderCancelledEvent)
        Orders->>Bus: إطلاق حدث: OrderCancelledEvent
        Bus->>Finance: استرداد المبالغ إلى رصيد الزبون
        Bus->>Gov: تسجيل الإلغاء وفحص عداد الـ 3 إلغاءات
    else عند تسليم الطلب بنجاح (OrderDeliveredEvent)
        Orders->>Bus: إطلاق حدث: OrderDeliveredEvent
        Bus->>Trust: تفعيل نافذة التقييم الثنائي للطرفين (14 يوماً)
        Bus->>Finance: تحرير مستحقات البائع للتسوية
    end
```

---

### ٥. معمارية الواجهات وتجربة المستخدم (Next.js Frontend Architecture)

تم تصميم طبقة الواجهات لتوفير أعلى سرعة وأفضل ملاءمة للبائعين والمشترين المحليين:

1. **الكتالوجات واستكشاف المنتجات (Server-Side Rendering & ISR):**
   - صفحات الكتالوجات والمنتجات يتم بناؤها وتحديثها على الخادم دورياً (Incremental Static Regeneration).
   - توفير سرعة تحميل تقل عن ثانيتين (NFR-01) ودعم كامل لمحركات البحث لتمكين المشترين من إيجاد المنتجات عبر بحث Google بسهولة.
2. **لوحات تحكم البائعين والإدارة (Client-Side & React Components):**
   - واجهة مستخدم تفاعلية وسلسة تركز على سهولة الاستخدام للمشاريع المنزلية (Mobile-First).
   - جاهزية العمل كـ تطبيق ويب تقدمي (PWA) يتيح للبائع تثبيت أيقونة المنصة على شاشة هاتفه واستقبال الإشعارات.
3. **معالجة وتحسين الوسائط التلقائي:**
   - تكامل مدمج مع مكوّن `next/image` لضغط الصور المرفوعة تلقائياً وتحويلها لصيغة `WebP` لتقليل استهلاك حزم الإنترنت على شبكات الجوال.
4. **دعم اللغة والاتجاه (RTL Support):**
   - دعم كامل للغة العربية واتجاه اليمين لليسار (RTL) مع خطوط محسنة للقراءة وتصميم موجه للمستخدم الفلسطيني.

---

### ٦. استراتيجية البيانات وتخزين الوسائط (Data Architecture)

#### ٦.١ قاعدة بيانات PostgreSQL
* **الفصل المنطقي للمخططات (Schemas):** يتم تقسيم الجداول منطقياً بحسب كل نطاق:
  - `identity.*`: المستخدمون، ملفات المتاجر، الصلاحيات.
  - `catalog.*`: المنتجات، الفئات، صور المنتجات، إعدادات العربون.
  - `orders.*`: الطلبات، بنود الطلبات، سجل الحالات، الطوابع الزمنية.
  - `finance.*`: حسابات رصيد الزبون، سجل الحركات المالية، سجل العربون.
  - `trust.*`: التقييمات الثنائية، ومؤشرات السمعة.
  - `governance.*`: سجل الإلغاءات، الحالات قيد المراجعة الإدارية.
* **الضمانات المالية الذرية (ACID Integrity):** العمليات التي تتضمن تعديل رصيد الزبون وتغيير حالة الطلب تُنفذ كعملية مصرفية واحدة غير قابلة للتجزئة لمنع تكرار الصرف أو فقدان الأرصدة.

#### ٦.٢ ذاكرة التخزين المؤقت وطوابير المهام (Redis)
* **التخزين المؤقت (Caching):** حفظ بيانات الفئات والمنتجات الأكثر طلباً لتسريع الاستجابة.
* **طوابير المهام الخلفية (Queues / Jobs):** معالجة إرسال رسائل الإشعارات (SMS/WhatsApp) ومراقبة المهل الزمنية لسداد العربون بصورة منفصلة دون تجميد استجابة واجهة المستخدم.

#### ٦.٣ تخزين الوسائط (Cloud Object Storage)
* تخزين صور المنتجات وشعارات البائعين في خوادم تخزين متخصصة مع CDN وشبكة توصيل محتوى قريبة لتسريع العرض.

---

### ٧. هيكلية مجلدات المشروع الموصى بها (Project Directory Structure)

```text
min-darna/
├── apps/
│   ├── web/                         # تطبيق Next.js (الواجهات الأمامية العامة واللوحات)
│   │   ├── app/                     # App Router (صفحات الموقع والمسارات)
│   │   │   ├── (public)/            # صفحات الكتالوج والمنتجات والاستكشاف (SSR)
│   │   │   ├── (seller)/            # لوحة تحكم وإدارة منتجات البائع
│   │   │   ├── (admin)/             # لوحة الإشراف ومراجعة الإلغاءات
│   │   │   └── api/                 # مسارات الـ API والـ Route Handlers
│   │   ├── components/              # مكونات الـ UI المتجاوبة بنهج RTL
│   │   └── lib/                     # دوال مساعدة ومكتبات الربط
│   │
│   └── api/                         # خادم الباك إند المعياري (Modular Backend Core)
│       ├── src/
│       │   ├── modules/
│       │   │   ├── identity/        # وحدة الهوية والتوثيق
│       │   │   ├── catalog/         # وحدة المنتجات والتصنيفات
│       │   │   ├── orders/          # وحدة إدارة وتأكيد الطلبات
│       │   │   ├── finance/         # وحدة السياسات المالية ورصيد الزبون
│       │   │   ├── trust/           # وحدة التقييم الثنائي والسمعة
│       │   │   └── governance/     # وحدة حوكمة السوق ومراجعة الإلغاءات
│       │   │
│       │   ├── shared/              # الأدوات والخدمات المشتركة
│       │   │   ├── domain/          # الأساسات المشتركة (Base Entity, Value Object)
│       │   │   ├── event-bus/       # تطبيق ناقل الأحداث الداخلي
│       │   │   └── infrastructure/  # عميل قاعدة البيانات (Prisma / Kysely / TypeORM)
│       │   └── main.ts
│
├── docs/                            # وثائق المشروع والمواصفات
│   ├── adr/                         # سجلات القرارات المعمارية (ADRs)
│   ├── 01-brief.md                  # وثيقة الفكرة
│   ├── 02-spec.md                   # وثيقة المواصفات والسيناريوهات
│   ├── 03-domain.md                 # تحليل نطاقات العمل
│   └── 04-architecture.md           # هذا الملف (وثيقة المعمارية)
└── package.json
```

---

### ٨. مواءمة المعمارية مع المتطلبات غير الوظيفية (NFR Mapping)

| المتطلب (NFR) | كيف تعالجه المعمارية المعتمدة؟ |
| :--- | :--- |
| **NFR-01: الأداء (< 2 ثانية)** | توليد صفحات الكتالوج بتقنية Next.js SSR/ISR مع ضغط الصور لـ WebP وتخزين الفئات الشائعة في Redis. |
| **NFR-02: الأمان وعزل الدفع** | المعمارية النظيفة تعزل بوابات الدفع في وحدات مهايئات (Adapters) متوافقة مع معايير PCI-DSS دون الاحتفاظ ببيانات البطاقات محلياً. |
| **NFR-03: الاعتمادية وحفظ الأرصدة** | ضمانات المعاملات الذرية (ACID) في PostgreSQL تمنع أي تداخل في تحديث رصيد الزبون أو قيد العربون. |
| **NFR-04: سهولة الاستخدام والموبايل** | معمارية الواجهات تركز على (Mobile-First / PWA) بدعم كامل لاتجاه اليمين لليسار (RTL) ومقاسات شاشات الهواتف. |
| **NFR-05: التوسع المستقبلي** | العزل المعياري للنطاقات يتيح نقل أي وحدة برمجية مستقبلاً إلى خدمة سحابية مستقلة دون الحاجة لإعادة كتابة النظام. |

---

### ٩. مسار التوسع المستقبلي (Evolution Strategy)

في حال نمو المشروع والانتقال إلى المرحلة الثانية (دعم المتاجر الكبرى متعددة الفروع والتوسع الجغرافي):
1. **فصل قاعدة البيانات تدريجياً:** يمكن نقل المخططات المنطقية (Schemas) إلى قواعد بيانات مستقلة لكل نطاق عند زيادة الحمل.
2. **استخراج الخدمات المزدحمة:** إذا شهد نطاق مثل "الطلبات" أو "الإشعارات" ضغطاً هائلاً، يتم استخراجه بسهولة كخدمة دقيقة (Microservice) منفصلة لأن حدوده البرمجية وأحداثه معزولة مسبقاً بموجب المعمارية النظيفة.

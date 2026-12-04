# الدليل الشامل والمقارنة المعمارية لمنظومة الهوية والمصادقة والتفويض
## (Identity vs Authentication vs Authorization) في معمارية أوغاريت (Ugarit ADA Architecture)

> [!IMPORTANT]
> **المرجعية المعمارية:**
> تم إعداد هذا التوثيق لفك الالتباس التام بين المجالات الثلاثة الحيوية في منظومة أوغاريت:
> 1. **الهوية (Identity):** من أنت؟ وما هي بياناتك وبيانات كياناتك؟
> 2. **المصادقة (Authentication):** هل أنت حقاً هذا الشخص؟ إثبات الهوية وإدارة الجلسات وكلمات المرور.
> 3. **التفويض (Authorization):** ماذا يُسمح لك بفعله وأين؟ الأدوار والصلاحيات والسياق التشغيلي.
>
> **القاعدة الذهبية للقدرات والميزات (Capabilities vs Features Rule):**
> - **القدرة (Capability):** عملية ذرية حصرية من **خطوة واحدة فقط (Atomic Single-Step)** تؤثر على موديل/جدول واحد حصراً عبر مستودعه (`Repository`).
> - **الميزة (Feature):** مسار تدفق مركب (**Workflow Flow**) يجمع وينسق بين عدة قدرات عبر محرك التدفق التبادلي (`$this->flow(...)`) داخل معاملة قاعدة بيانات ذرية واحدة (`Single Transaction`).

---

## 1. جدول المقارنة والمسؤوليات (Core Responsibility Matrix)

| البعد المعماري | 1. موديول الهوية (`identity`) | 2. موديول المصادقة (`authentication`) | 3. موديول التفويض (`authorization`) |
| :--- | :--- | :--- | :--- |
| **السؤال الجوهري** | **من أنت؟ (Who are you?)** | **أثبت هويتك! (Prove who you are!)** | **ماذا يحق لك فعله؟ (What can you do?)** |
| **المسؤولية المركزية** | ملكية بيانات الكيان الواقعي (`Entity`)، حساب المستخدم (`User`)، المتاجر (`Stores`)، قنوات الاتصال (`Contacts`)، والممثلين (`Actors`). | تدفقات تسجيل الدخول، تسجيل حساب جديد، فحص وتشفير كلمات المرور (`Argon2id`)، الجلسات، التوكنات، وسجلات التدقيق الأمني. | تعريف الأدوار (`Roles`)، الصلاحيات الذرية (`Permissions`)، ربط الأدوار بالصلاحيات، وإسناد الأدوار للممثلين ضمن سياق (`Context`). |
| **مكان كلمة المرور؟** | **لا يعرف أي شيء عن كلمات المرور.** | **يمتلك جدول `passwords` وجدول `credentials` بالكامل.** | **لا علاقة له بكلمات المرور نهائياً.** |
| **الفاعل الرئيسي** | `Entity` (جذر الكيان) و `User` و `Actor`. | `User` (كمعرف مصادقة وجلسة) و `Credential`. | `Actor` (الممثل التشغيلي في سياق محدد). |
| **الاعتمادية (Requires)** | يعتمد فقط على موديول `taxonomy` (لتصنيف أنواع الكيانات والاتصال). | يعتمد على `identity` (للوصول إلى موديل المستخدم والكيان). | يعتمد على `identity` (لربط الأدوار والصلاحيات بالممثل `actor`). |
| **دعم الترجمة (I18n)** | مترجم في: `actors` (`display_name`, `bio`). | **غير مترجم** (جداول أمنية وتشغيلية بحتة). | مترجم في: `roles` و `permissions` (`display_name`, `description`). |

---

## 2. المخطط البياني لقواعد البيانات (Database Schemas & ERD)

```mermaid
erDiagram
    %% Identity Domain
    types ||--o{ entities : "classifies"
    types ||--o{ contacts : "classifies"
    types ||--o{ actors : "classifies"
    
    entities ||--|| users : "identifies (entity_id PK)"
    entities ||--o{ contacts : "owns channels"
    entities ||--o{ stores : "identifies (entity_id PK)"
    entities ||--o{ actors : "acts through"
    entities ||--o{ actors : "context scope"

    %% Authentication Domain
    users ||--o{ passwords : "owns (entity_id FK)"
    users ||--o{ credentials : "owns (entity_id FK)"
    users ||--o{ login_audits : "audited for"
    users ||--o{ sessions : "active sessions"

    %% Authorization Domain
    roles ||--o{ role_permissions : "contains"
    permissions ||--o{ role_permissions : "granted to"
    actors ||--o{ actor_roles : "assigned"
    roles ||--o{ actor_roles : "granted to actor"
    entities ||--o{ actor_roles : "context scope"
    actors ||--o{ actor_permissions : "direct override"
    permissions ||--o{ actor_permissions : "granted/denied"
    entities ||--o{ actor_permissions : "context scope"
```

---

### تفصيل جداول موديول الهوية (`identity` Schema)

#### 1. جدول `entities` (جذر الكيانات الموحد):
يمثل الكيان الحقيقي سواء كان شخصاً طبيعياً أو منشأة أو متجراً، وهو العمود الفقري لكافة الحسابات.
- `id` (PK, BigInt)
- `entity_type_id` (FK -> `types.id` من التاكسونومي: فرد، مؤسسة، متجر)
- `status` (string: `active`, `suspended`, `pending`, `deactivated`)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 2. جدول `users` (حسابات الأفراد والمستخدمين):
يرث مباشرة من الكيان (`entity_id` هو المفتاح الأساسي والأجنبي معاً). **لا يحتوي على بريد أو هاتف أو كلمة مرور بشكل مباشر لتحقيق أقصى درجات النقاء المعماري**.
- `entity_id` (PK & FK -> `entities.id`, CascadeOnDelete)
- `username` (string, Unique)
- `remember_token` (string, Nullable)
- `two_factor_secret` (text, Nullable)
- `two_factor_recovery_codes` (text, Nullable)
- `two_factor_confirmed_at` (timestamp, Nullable)
- `created_at`, `updated_at`

#### 3. جدول `contacts` (قنوات الاتصال المتعددة للكيان):
يخزن وسائل الاتصال للكيان مثل البريد الإلكتروني، رقم الهاتف، الموقع، مع دعم التعدد والتوثيق.
- `id` (PK, BigInt)
- `entity_id` (FK -> `entities.id`, CascadeOnDelete)
- `contact_type_id` (FK -> `types.id`: بريد إلكتروني، هاتف، جوال)
- `contact_value` (string - مثل البريد أو رقم الهاتف)
- `is_primary` (boolean: القناة الأساسية للدخول والمراسلات)
- `is_verified` (boolean: تم التحقق منها)
- *Unique Constraint:* `['contact_type_id', 'contact_value']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 4. جدول `stores` (المتاجر والمؤسسات):
- `entity_id` (PK & FK -> `entities.id`, CascadeOnDelete)
- `slug` (string, Unique)
- `commercial_name` (string)
- `domain` (string, Nullable)
- `currency` (char(3), default 'USD')
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 5. جدول `actors` و `actor_translations` (الممثلون التشغيليون):
يمثل شخصية الكيان التشغيلية داخل سياق محدد (مثلاً: معاذ هو موظف في متجر X، وعميل في متجر Y).
- `id` (PK, BigInt)
- `entity_id` (FK -> `entities.id`)
- `context_id` (FK -> `entities.id`, Nullable: مثل المتجر أو الفرع)
- `actor_type_id` (FK -> `types.id`: مدير، كاشير، بائع، عميل)
- `is_active` (boolean, default true)
- `display_name` (Translatable string)
- `bio` (Translatable string, Nullable)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

---

### تفصيل جداول موديول المصادقة (`authentication` Schema)

#### 1. جدول `passwords` (سجل كلمات المرور الآمن):
مفصول تماماً عن المستخدم لحفظ تاريخ كلمات المرور، إدارة القفل الأمني، وحساب المحاولات الفاشلة.
- `id` (PK, BigInt)
- `user_id` (FK -> `users.entity_id`, CascadeOnDelete)
- `hash` (string - مشفرة بخوارزمية Argon2id)
- `algorithm` (string, default 'argon2id')
- `is_current` (boolean, default true, Index)
- `status` (string: `active`, `expired`, `revoked`, `temporary`)
- `failed_attempts` (integer, default 0)
- `locked_until` (dateTime, Nullable - للقفل الزمني عند تكرار الفشل)
- `expires_at` (dateTime, Nullable)
- `password_changed_at` (dateTime, Nullable)
- *Index:* `['user_id', 'is_current']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 2. جدول `credentials` (الاعتمادات ومصادر الدخول):
لتسجيل مصادر الدخول المختلفة (كلمة مرور، OAuth مثل جوجل/جيت هاب، Passkeys، مفاتيح API).
- `id` (PK, BigInt)
- `user_id` (FK -> `users.entity_id`, CascadeOnDelete)
- `credential_type_id` (FK -> `types.id`: password, google, apple, webauthn)
- `identifier` (string: مثل البريد أو المعرف الخارجي)
- `secret` (string, Nullable)
- `is_active` (boolean, default true)
- `expires_at`, `last_used_at` (dateTime, Nullable)
- *Unique Constraint:* `['user_id', 'credential_type_id', 'identifier']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 3. جدول `password_reset_tokens` (رموز استعادة كلمة المرور):
- `email` (PK, string)
- `token` (string)
- `created_at` (timestamp)

#### 4. جدول `sessions` (جلسات المستخدمين النشطة):
- `id` (PK, string)
- `user_id` (FK -> `users.entity_id`, Nullable, Index)
- `ip_address` (string(45), Nullable)
- `user_agent` (text, Nullable)
- `payload` (longText)
- `last_activity` (integer, Index)

#### 5. جدول `login_audits` (سجل التدقيق الأمني لمحاولات الدخول):
- `id` (PK, BigInt)
- `user_id` (FK -> `users.entity_id`, Nullable, NullOnDelete)
- `identifier` (string, Index: اسم المستخدم أو البريد المدخل)
- `ip_address` (string(45), Nullable)
- `user_agent` (text, Nullable)
- `status` (string, Index: `success`, `failed`, `locked`, `2fa_required`)
- `failure_reason` (string, Nullable)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 6. جدول `personal_access_tokens` (توكنات API):
- `id` (PK, BigInt)
- `tokenable_type`, `tokenable_id` (Morph columns, Index)
- `name` (string)
- `token` (string, Unique)
- `abilities` (text, Nullable)
- `last_used_at`, `expires_at` (dateTime, Nullable)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

---

### تفصيل جداول موديول التفويض (`authorization` Schema)

#### 1. جدول `roles` و `role_translations` (الأدوار):
- `id` (PK, BigInt)
- `name` (string, Unique - المعرف الداخلي مثل `admin`, `cashier`, `store-manager`)
- `slug` (string, Unique)
- `scope` (string: `global`, `store`, `organization`)
- `is_system` (boolean: أدوار نظام محكمة لا تقبل الحذف)
- `display_name` (Translatable string)
- `description` (Translatable text, Nullable)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 2. جدول `permissions` و `permission_translations` (الصلاحيات الذرية):
- `id` (PK, BigInt)
- `name` (string, Unique - مثل `identity.user.create`, `catalog.product.edit`)
- `artifact` (string, Index - اسم الأرتيفاكت المالك للمورد)
- `resource` (string, Index - المورد مثل `user`, `product`, `invoice`)
- `action` (string, Index - الإجراء مثل `create`, `read`, `update`, `delete`, `export`)
- `display_name` (Translatable string)
- `description` (Translatable text, Nullable)
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 3. جدول `role_permissions` (ربط الصلاحيات بالأدوار):
- `id` (PK, BigInt)
- `role_id` (FK -> `roles.id`, CascadeOnDelete)
- `permission_id` (FK -> `permissions.id`, CascadeOnDelete)
- *Unique Constraint:* `['role_id', 'permission_id']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 4. جدول `actor_roles` (إسناد الأدوار للممثل في سياق محدد):
يربط الممثل (`Actor`) بدور محدد (`Role`) ضمن سياق (`Context` مثل متجر معين).
- `id` (PK, BigInt)
- `actor_id` (FK -> `actors.id`, CascadeOnDelete)
- `role_id` (FK -> `roles.id`, CascadeOnDelete)
- `context_id` (FK -> `entities.id`, Nullable, NullOnDelete - سياق المتجر أو الفرع)
- `expires_at` (dateTime, Nullable - صلاحية زمنية للدور)
- *Unique Constraint:* `['actor_id', 'role_id', 'context_id']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

#### 5. جدول `actor_permissions` (تخصيص واستثناء الصلاحيات المباشرة للممثل):
يسمح بمنح أو حجب صريح لصلاحية معينة لممثل بذاته، متجاوزاً صلاحيات دوره.
- `id` (PK, BigInt)
- `actor_id` (FK -> `actors.id`, CascadeOnDelete)
- `permission_id` (FK -> `permissions.id`, CascadeOnDelete)
- `context_id` (FK -> `entities.id`, Nullable, NullOnDelete)
- `is_granted` (boolean, default true - `true` لمنح استثنائي، و `false` لمنع وحجب صريح)
- `expires_at` (dateTime, Nullable)
- *Unique Constraint:* `['actor_id', 'permission_id', 'context_id']`
- `deleted_at` (SoftDeletes)
- `created_at`, `updated_at`

---

## 3. القدرات الذرية (Capabilities: Atomic Single-Step Operations)

> [!NOTE]
> **قاعدة القدرات في أوغاريت:**
> كل قدرة هي كلاس مستقل يرث من `Capability`، يستقبل بارسل وحيد (`Parcel`)، يملك مسؤولية واحدة حصرية تؤثر على جدول واحد عبر المستودع (`RepositoryInterface`)، ويعيد غلاف نتيجة (`Outcome`). لا تحتوي القدرة على أي فلو أو خطوات فرعية مركبة.

### أ. قدرات موديول الهوية (`identity`)

| الموديل / المجال | اسم القدرة (Capability) | مدخلات البارسل (`Parcel`) | العملية الذرية الحصرية المنفذة |
| :--- | :--- | :--- | :--- |
| **Entity** | `SaveEntityCapability` | `SaveEntityParcel` | إنشاء أو تحديث سجل واحد في جدول `entities`. |
| | `ShowEntityCapability` | `ShowEntityParcel` | جلب سجل كيان واحد عبر معرفه `id`. |
| | `IndexEntitiesCapability` | `IndexEntitiesParcel` | جلب قائمة مصفحة من الكيانات. |
| | `DestroyEntityCapability` | `DestroyEntityParcel` | حذف ناعم (Soft Delete) لسجل كيان. |
| **User** | `SaveUserCapability` | `SaveUserParcel` | إنشاء أو تحديث حساب مستخدم في جدول `users` بربطه بـ `entity_id`. |
| | `ShowUserCapability` | `ShowUserParcel` | جلب بيانات مستخدم واحد. |
| | `IndexUsersCapability` | `IndexUsersParcel` | جلب قائمة مصفحة من المستخدمين. |
| | `DestroyUserCapability` | `DestroyUserParcel` | حذف ناعم لسجل المستخدم. |
| **Contact** | `SaveContactCapability` | `SaveContactParcel` | إضافة أو تعديل قناة اتصال واحدة (إيميل أو هاتف) في جدول `contacts`. |
| | `ShowContactCapability` | `ShowContactParcel` | جلب تفاصيل قناة اتصال واحدة. |
| | `IndexContactsCapability` | `IndexContactsParcel` | استعراض قنوات اتصال كيان محدد. |
| | `DestroyContactCapability` | `DestroyContactParcel` | إزالة قناة اتصال محددة. |
| **Store** | `SaveStoreCapability` | `SaveStoreParcel` | حفظ بيانات متجر في جدول `stores`. |
| | `ShowStoreCapability` | `ShowStoreParcel` | جلب متجر عبر `entity_id` أو `slug`. |
| | `IndexStoresCapability` | `IndexStoresParcel` | استعراض المتاجر. |
| | `DestroyStoreCapability` | `DestroyStoreParcel` | حذف ناعم لمتجر. |
| **Actor** | `SaveActorCapability` | `SaveActorParcel` | حفظ أعمدة الممثل الأساسية (`entity_id`, `context_id`, `actor_type_id`). |
| | `ShowActorCapability` | `ShowActorParcel` | جلب سجل ممثل محدد. |
| | `IndexActorsCapability` | `IndexActorsParcel` | استعراض قائمة الممثلين. |
| | `DestroyActorCapability` | `DestroyActorParcel` | حذف ناعم لممثل. |
| **Actor Translations** | `SaveActorTranslationCapability` | `SaveActorTranslationParcel` | حفظ ترجمة لغة واحدة لـ `display_name` أو `bio` في جدول الترجمات. |
| | `DestroyActorTranslationCapability` | `DestroyActorTranslationParcel` | حذف ترجمة لغة محددة للممثل. |

---

### ب. قدرات موديول المصادقة (`authentication`)

| المجال / الموديل | اسم القدرة (Capability) | مدخلات البارسل (`Parcel`) | العملية الذرية الحصرية المنفذة |
| :--- | :--- | :--- | :--- |
| **Auth / Core** | `FindUserByIdentifierCapability` | `FindUserParcel` | البحث عن مستخدم عبر اسم المستخدم أو البريد المؤكد. |
| | `VerifyUserPasswordCapability` | `VerifyPasswordParcel` | فحص مطابقة كلمة المرور مع الهاش، وتدقيق القفل والمحاولات الفاشلة. |
| | `SaveUserPasswordCapability` | `SaveUserPasswordParcel` | تشفير كلمة المرور وتخزينها كسجل حالي نشط في جدول `passwords`. |
| | `UpdateUserPasswordCapability` | `UpdateUserPasswordParcel` | تغيير كلمة المرور للمستخدم وأرشفة الكلمة السابقة. |
| | `GeneratePasswordResetTokenCapability`| `GenerateTokenParcel` | توليد وحفظ توكن استعادة كلمة المرور في `password_reset_tokens`. |
| | `ApplyPasswordResetCapability` | `ApplyPasswordResetParcel` | تطبيق استعادة كلمة المرور والتحقق من صلاحية التوكن. |
| | `InvalidateUserSessionCapability`| `InvalidateSessionParcel` | إنهاء جلسة المستخدم الحالية وحذفها من جدول `sessions`. |
| | `RecordLoginAuditCapability` | `SaveLoginAuditParcel` | تسجيل عملية دخول أمنية ذرية في `login_audits` (نجاح أو فشل). |
| **Credential** | `SaveCredentialCapability` | `SaveCredentialParcel` | حفظ اعتماد دخول (اسم مستخدم، توكن خارجي) في جدول `credentials`. |
| | `DestroyCredentialCapability` | `DestroyCredentialParcel` | إبطال أو حذف اعتماد محدد. |
| **Personal Access Token**| `SavePersonalAccessTokenCapability` | `SaveTokenParcel` | إنشاء توكن وصول API جديد وحفظه في `personal_access_tokens`. |
| | `DestroyPersonalAccessTokenCapability`| `DestroyTokenParcel` | إبطال وحذف توكن API. |

---

### ج. قدرات موديول التفويض (`authorization`)

| الموديل / المجال | اسم القدرة (Capability) | مدخلات البارسل (`Parcel`) | العملية الذرية الحصرية المنفذة |
| :--- | :--- | :--- | :--- |
| **Role** | `SaveRoleCapability` | `SaveRoleParcel` | حفظ أعمدة الدور الأساسية (`name`, `slug`, `scope`, `is_system`). |
| | `ShowRoleCapability` | `ShowRoleParcel` | جلب دور محدد. |
| | `IndexRolesCapability` | `IndexRolesParcel` | استعراض كافة الأدوار في النظام. |
| | `DestroyRoleCapability` | `DestroyRoleParcel` | حذف دور غير محمي بنظام. |
| **Role Translations** | `SaveRoleTranslationCapability` | `SaveRoleTranslationParcel` | حفظ ترجمة لغة واحدة لاسم ووصف الدور. |
| | `DestroyRoleTranslationCapability`| `DestroyRoleTranslationParcel`| حذف ترجمة لغة محددة للدور. |
| **Permission** | `SavePermissionCapability` | `SavePermissionParcel` | حفظ أعمدة الصلاحية (`name`, `artifact`, `resource`, `action`). |
| | `ShowPermissionCapability` | `ShowPermissionParcel` | جلب تفاصيل صلاحية محددة. |
| | `IndexPermissionsCapability` | `IndexPermissionsParcel` | استعراض الصلاحيات المسجلة. |
| | `DestroyPermissionCapability` | `DestroyPermissionParcel` | حذف صلاحية. |
| **Permission Translations**| `SavePermissionTranslationCapability`| `SavePermissionTranslationParcel`| حفظ ترجمة لغة واحدة للصلاحية. |
| | `DestroyPermissionTranslationCapability`| `DestroyPermissionTranslationParcel`| حذف ترجمة لغة محددة للصلاحية. |
| **RolePermission** | `SaveRolePermissionCapability` | `SaveRolePermissionParcel` | ربط صلاحية بدور واحد في جدول `role_permissions`. |
| | `DestroyRolePermissionCapability` | `DestroyRolePermissionParcel` | فك ربط صلاحية من دور. |
| **ActorRole** | `SaveActorRoleCapability` | `SaveActorRoleParcel` | إسناد دور لممثل في سياق محدد في `actor_roles`. |
| | `DestroyActorRoleCapability` | `DestroyActorRoleParcel` | سحب دور من ممثل في سياق محدد. |
| **ActorPermission** | `SaveActorPermissionCapability` | `SaveActorPermissionParcel` | تسجيل استثناء (منح/حجب) مباشر لصلاحية لممثل في `actor_permissions`. |
| | `DestroyActorPermissionCapability`| `DestroyActorPermissionParcel`| إلغاء الاستثناء المباشر وإعادته لحكم الدور. |

---

## 4. الميزات ومسار التدفق (Features: The Orchestrated Workflow Pipelines)

> [!IMPORTANT]
> **قاعدة الميزات في أوغاريت:**
> الميزة هي المايسترو ومنسق التدفق (**Workflow Orchestrator**). لا تقوم الميزة بأي استعلام مباشر على قاعدة البيانات، بل تقوم بإطلاق واستدعاء القدرات الذرية بالترتيب المنطقي عبر `$this->flow(...)` محاطة بمعاملة ذرية واحدة (`Single Database Transaction`). في حال فشلت أي قدرة في السلسلة، يتم عمل تراجع كامل (`Rollback`) تلقائياً وإرجاع نتيجة الفشل.

---

### أ. ميزات موديول المصادقة (`authentication` Features)

#### 1. ميزة تسجيل مستخدم جديد (`RegisterFeature`):
تسلسل الفلو داخل معاملة ذرية واحدة:

```mermaid
sequenceDiagram
    autonumber
    actor Client as المستخدم
    participant F as RegisterFeature
    participant EC as SaveEntityCapability
    participant UC as SaveUserCapability
    participant CC1 as SaveContactCapability (Email)
    participant CC2 as SaveContactCapability (Phone)
    participant PC as SaveUserPasswordCapability
    participant CR as SaveCredentialCapability
    participant AC as SaveActorCapability
    participant AT as SaveActorTranslationCapability
    participant LA as RecordLoginAuditCapability

    Client->>F: RegisterParcel (البيانات المدخلة)
    activate F
    F->>EC: 1. SaveEntityParcel -> إنشاء كيان فردي جديد
    EC-->>F: Entity Model (تم توليد id)
    F->>UC: 2. SaveUserParcel -> ربط المستخدم بـ entity_id
    UC-->>F: User Model
    F->>CC1: 3. SaveContactParcel -> تسجيل البريد الأساسي المؤكد
    CC1-->>F: Contact Model
    opt وجود رقم هاتف
        F->>CC2: 4. SaveContactParcel -> تسجيل الهاتف
        CC2-->>F: Contact Model
    end
    F->>PC: 5. SaveUserPasswordParcel -> تشفير وحفظ كلمة المرور المركزية
    PC-->>F: Password Model
    F->>CR: 6. SaveCredentialParcel -> حفظ اعتماد كلمة المرور
    CR-->>F: Credential Model
    F->>AC: 7. SaveActorParcel -> إنشاء ممثل افتراضي للمستخدم
    AC-->>F: Actor Model
    F->>AT: 8. SaveActorTranslationParcel -> حفظ ترجمة الاسم المعروض
    AT-->>F: ActorTranslation Model
    F->>LA: 9. SaveLoginAuditParcel -> تسجيل تدقيق أمني بنجاح التسجيل
    LA-->>F: LoginAudit Model
    F-->>Client: AuthOutcome (Success + User Model)
    deactivate F
```

#### 2. ميزة تسجيل الدخول (`LoginFeature`):
تدفق التحقق الأمني:
1. **الخطوة 1 (`FindUserByIdentifierCapability`):** البحث عن المستخدم بواسطة اسم المستخدم أو البريد الإلكتروني الأساسي المؤكد. إذا لم يوجد يُعاد `LoginResult::USER_NOT_FOUND`.
2. **الخطوة 2 (فحص الكيان):** التحقق من أن حالة الكيان نشطة (`$user->entity->status === 'active'`). إن لم تكن كذلك يُعاد `LoginResult::ACCOUNT_INACTIVE`.
3. **الخطوة 3 (`VerifyUserPasswordCapability`):** فحص كلمة المرور ضد خوارزمية `Argon2id`، التحقق من عدم قفل الحساب (`locked_until`)، تصفير عداد المحاولات الفاشلة عند النجاح أو زيادته عند الفشل.
4. **الخطوة 4 (`RecordLoginAuditCapability`):** تسجيل محاولة الدخول وتفاصيل الـ IP والمتصفح والنتيجة في جدول `login_audits`.
5. **الخطوة 5 (إنشاء الجلسة):** توليد الجلسة أو توكن الوصول وإرجاع `AuthOutcome::fromResult(LoginResult::SUCCESS, $user)`.

#### 3. ميزة نسيت كلمة المرور (`ForgotPasswordFeature`):
1. **الخطوة 1 (`FindUserByIdentifierCapability`):** تحديد هوية المستخدم صاحب البريد.
2. **الخطوة 2 (`GeneratePasswordResetTokenCapability`):** توليد توكن آمن وحفظه في `password_reset_tokens`.
3. **الخطوة 3 (الإشعار):** إرسال رابط التعيين عبر البريد الإلكتروني.

#### 4. ميزة إعادة تعيين كلمة المرور (`ResetPasswordFeature`):
1. **الخطوة 1:** التحقق من صحة وصلاحية التوكن والبريد في `password_reset_tokens`.
2. **الخطوة 2 (`UpdateUserPasswordCapability`):** تحديث كلمة المرور وأرشفة الكلمة القديمة.
3. **الخطوة 3:** حذف التوكن المستهلك لمنع إعادة استخدامه.
4. **الخطوة 4 (`RecordLoginAuditCapability`):** تسجيل عملية تغيير كلمة المرور أمنياً.

#### 5. ميزة تسجيل الخروج (`LogoutFeature`):
1. **الخطوة 1 (`InvalidateUserSessionCapability`):** إنهاء الجلسة الحالية وحذفها من `sessions`.
2. **الخطوة 2:** إبطال توكنات الـ API المرتبطة بالجلسة الحالية إن وجدت.

---

### ب. ميزات موديول الهوية (`identity` Features)

#### 1. ميزة حفظ الممثل مع ترجماته (`SaveActorFeature`):
مسار تدفق ذري متعدد اللغات:
1. **الخطوة 1 (`SaveActorCapability`):** حفظ حقول الممثل الأساسية في جدول `actors` (`entity_id`, `context_id`, `actor_type_id`, `is_active`).
2. **الخطوة 2 (`each translations`):**
   - لكل لغة مرسلة في البايلود:
     - إذا كانت تحتوي على بيانات: استدعاء `SaveActorTranslationCapability` لحفظ ترجمة `display_name` و `bio`.
     - إذا كانت مرسلة بقيمة `null`: استدعاء `DestroyActorTranslationCapability` لحذف ترجمة تلك اللغة.
3. **الخطوة 3 (`ShowActorCapability`):** إعادة تحميل الممثل بكافة ترجماته بعد انتهاء الحفظ.
4. **الخطوة 4:** إرجاع `ActorOutcome` بالنتيجة والموديل المحدث.

---

### ج. ميزات موديول التفويض (`authorization` Features)

#### 1. ميزة حفظ الدور مع ترجماته (`SaveRoleFeature`):
1. **الخطوة 1 (`SaveRoleCapability`):** حفظ حقول الدور في جدول `roles` (`name`, `slug`, `scope`, `is_system`).
2. **الخطوة 2 (`each translations`):**
   - حفظ أو تحديث ترجمات اسم الدور ووصفه لكل لغة عبر `SaveRoleTranslationCapability`.
   - أو حذف الترجمة للغات المعينة بـ `null` عبر `DestroyRoleTranslationCapability`.
3. **الخطوة 3 (`ShowRoleCapability`):** استرجاع الدور بكامل ترجماته وصلاحياته.
4. **الخطوة 4:** إرجاع `RoleOutcome`.

#### 2. ميزة حفظ الصلاحية مع ترجماتها (`SavePermissionFeature`):
1. **الخطوة 1 (`SavePermissionCapability`):** حفظ بيانات الصلاحية (`name`, `artifact`, `resource`, `action`).
2. **الخطوة 2 (`each translations`):** معالجة ترجمات الصلاحية لكل لغة عبر `SavePermissionTranslationCapability`.
3. **الخطوة 3 (`ShowPermissionCapability`):** تحميل الصلاحية مع ترجماتها.

#### 3. ميزة مزامنة أدوار الممثل (`SyncActorRolesFeature`):
1. **الخطوة 1:** التحقق من صلاحية المستخدم القائم بالتعديل وسياق العمل (`context_id`).
2. **الخطوة 2 (`DestroyActorRoleCapability`):** إزالة الأدوار القديمة المحددة للممثل في هذا السياق.
3. **الخطوة 3 (`SaveActorRoleCapability`):** إسناد الأدوار الجديدة للممثل مع ضبط تاريخ الانتهاء `expires_at` إن وجد.
4. **الخطوة 4:** إرجاع النتيجة المحدثة.

---

## 5. الخلاصة الذهبية لتجنب التيه المعماري (Architectural Rule of Thumb)

عند بناء أي ميزة جديدة في مشروعك، اسأل نفسك هذا السؤال البسيط:

1. **هل أتعامل مع هوية وبيانات الشخص أو المنشأة أو بيانات التواصل؟**
   ➔ وجهتك هي: **`identity`**
   *(جداول: `entities`, `users`, `stores`, `contacts`, `actors`)*

2. **هل أتعامل مع تسجيل دخول، كلمات مرور، جلسات، أو توثيق وتدقيق أمني؟**
   ➔ وجهتك هي: **`authentication`**
   *(جداول: `passwords`, `credentials`, `sessions`, `login_audits`, `personal_access_tokens`)*

3. **هل أتعامل مع ما يحق لهذا الممثل فعله، أدوار، صلاحيات، وسماح أو حجب في سياق معين؟**
   ➔ وجهتك هي: **`authorization`**
   *(جداول: `roles`, `permissions`, `role_permissions`, `actor_roles`, `actor_permissions`)*

4. **هل عمليتي تمس جدولاً واحداً وسجلاً واحداً كإجراء مستقل؟**
   ➔ أنشئ **`Capability`** مع بارسلها ومستودعها.

5. **هل عمليتي تتطلب أكثر من خطوة أو استدعاء أكثر من قدرة أو حفظ مترجم؟**
   ➔ أنشئ **`Feature`** تدير مسار التدفق عبر `$this->flow(...)` وتستدعي القدرات الذرية.

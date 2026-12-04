# وثيقة المعمارية الشاملة وخطة العمل: التحول إلى معمارية التطبيقات والأسطح المتعددة (`apps/`) والمعمارية الثنائية للقدرات والميزات
## Ugarit Multi-Surface & Dual-Tier Execution Architecture Specification & Action Plan

> [!IMPORTANT]
> **المرجعية الدستورية والمعمارية العليا:**
> تم إعداد وتحديث هذه الوثيقة وفقاً لدستور أوغاريت البرمجي وميثاق معمارية الأرتيفاكت (Ugarit ADA Architecture)، استجابةً لتوجيهات قائد الرؤية الأستاذ **معاذ أبو عودة (Muath R Abu Ouda)** لتطوير هيكل المنظومة من مجلد تطبيقي أحادي (`app/`) إلى معمارية أسطح وتطبيقات متعددة ومنفصلة (`apps/`) تدعم:
> 1. **بوابة المصادقة وإدارة الهوية (`apps/auth`)**
> 2. **الموقع العام وتجربة الزوار (`apps/web`)**
> 3. **لوحة التحكم والإدارة المركزية (`apps/panel`)**
> 4. **المعمارية الثنائية للقدرات والميزات (Dual-Tier Paradigm):** التمييز الصارم بين قدرات وميزات النواة (`artifacts/`) وقدرات وميزات أسطح التطبيقات (`apps/`).
>
> **قيد التنفيذ الصارم:** هذه الوثيقة هي **خطة معمارية شاملة للعرض والمراجعة والاعتماد فقط**، ولا يتم تنفيذ أي خطوة كودية أو تعديل بنيوي حتى تصدر الموافقة الصريحة من قائد الرؤية.

---

## 1. الرؤية الهندسية ومفهوم الأسطح المتعددة (Multi-Surface Paradigm)

### أ. الفصل الجوهري بين مجالات الأعمال (Domain Core) وأسطح التقديم (Delivery Surfaces):
في المعمارية السابقة، كان مجلد `app/` يحتوي على مزيج من المسارات والمتحكمات والواجهات التي تخدم مهاماً متباينة (لوحة الإدارة، شاشات الدخول، الموقع العام).

التحول المعماري الجديد يفصل النظام إلى طبقتين رئيسيتين بنقاء تام:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        طبقة أسطح التقديم والواجهات (Delivery Layer: apps/)              │
│                                                                                        │
│   ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐   │
│   │       apps/auth        │  │        apps/web        │  │       apps/panel       │   │
│   │    (بوابة المصادقة)     │  │      (الموقع العام)     │  │     (لوحة التحكم)      │   │
│   │                        │  │                        │  │                        │   │
│   │ • Features (App-Level) │  │ • Features (App-Level) │  │ • Features (App-Level) │   │
│   │   (Login, Register)    │  │   (SubmitContact)      │  │   (UpdateProfile, SSO) │   │
│   │ • Capabilities (App)   │  │ • Capabilities (App)   │  │ • Capabilities (App)   │   │
│   │   (Verify2FAChallenge) │  │   (TrackVisitorEvent)  │  │   (SwitchActorContext) │   │
│   │ • تدفقات تسجيل الدخول  │  │ • الصفحات الترويجية    │  │ • إدارة الكيانات والمتاجر│   │
│   │ • التحقق الثنائي (2FA) │  │ • صفحات الهبوط         │  │ • إدارة الأدوار والصلاحيات│  │
│   │ • إدارة الجلسات والأجهزة│  │ • مسارات الـ SEO       │  │ • إعدادات النظام والملف │   │
│   └───────────┬────────────┘  └───────────┬────────────┘  └───────────┬────────────┘   │
└───────────────┼───────────────────────────┼───────────────────────────┼────────────────┘
                │                           │                           │
                ▼                           ▼                           ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               الحد الفاصل المعماري الصارم: البارسلات دخلاً / النتائج خرجاً             │
│                       (Parcels In ──► Feature/Capability ──► Outcomes Out)             │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                       طبقة النواة ومجالات الأعمال المركزية (Core Domain: artifacts/)    │
│                                                                                        │
│   ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐   │
│   │   artifacts/identity   │  │artifacts/authentication│  │artifacts/authorization │   │
│   │ (الكيانات والمستخدمين) │  │ (كلمات المرور والتدقيق)│  │  (الأدوار والصلاحيات)  │   │
│   │ • SaveActorCapability  │  │ • VerifyPasswordCap... │  │ • AssignRoleCapability │   │
│   │ • SaveContactCapability│  │ • RotatePasswordCap... │  │ • RevokeRoleCapability │   │
│   │ • SaveActorFeature     │  │ • RevokeSessionCap...  │  │ • CheckPermissionCap...│   │
│   └────────────────────────┘  └────────────────────────┘  └────────────────────────┘   │
│   ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐   │
│   │   artifacts/taxonomy   │  │     artifacts/i18n     │  │   artifacts/company    │   │
│   │  (الأنواع والتصنيفات)  │  │   (اللغات والترجمات)   │  │   (المؤسسات والمتاجر)  │   │
│   │ • IndexTypesCapability │  │ • SaveLanguageFeature  │  │ • SaveCompanyCapability│   │
│   │ • ShowTypeCapability   │  │ • SaveLanguageCap...   │  │ • AddMemberCapability  │   │
│   └────────────────────────┘  └────────────────────────┘  └────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### ب. المبادئ الحاكمة لهذه المعمارية:
1. **نقاء التطبيقات (Thin Delivery Applications):**
   - تطبيقات `apps/` لا تحتوي إطلاقاً على Migrations، ولا تحتوي على Models، ولا تنفذ استعلامات مباشرة على قواعد البيانات (`No DB::table`, `No Eloquent direct calls`).
   - تنحصر مسؤولية كل تطبيق داخل `apps/` في:
     - تعريف مساراته المستقلة (`routes/`).
     - التحقق من الطلبات القادمة عبر كائنات الـ Request (`Http/Requests/`).
     - استقبال الطلب في متحكمات خفيفة (`Http/Controllers/`) وتحويله إلى بارسل (`Parcel`).
     - استدعاء الميزة (`Feature`) أو القدرة (`Capability`) — سواء كانت على مستوى الأرتيفاكت أو على مستوى التطبيق.
     - تحويل النتيجة (`Outcome`) إلى استجابة واجهة (`Inertia Page` أو `JSON Responder`).
2. **الاستقلالية البصرية والهيكلية (Surface Autonomy):**
   - لكل سطح صفحاته وقوالبه وأصوله الخاصة، بحيث يمكن إعادة تصميم لوحة التحكم بالكامل أو تحديث مساراتها دون المساس بالموقع العام أو بوابات الدخول.
3. **الدخول الموحد الآمن (Centralized SSO & Session Domain):**
   - تطبيق `apps/auth` يمثل المصدر السيادي الوحيد للمصادقة وتأكيد الهوية.
   - عند محاولة مستخدم غير مصادق عليه الوصول للوحة `apps/panel`، يتم تحويله بأمان إلى `apps/auth/login?redirect=...`، وبعد نجاح الدخول يتم إنشاء كوكي الجلسة المشترك على مستوى النطاق وإعادته إلى وجهته مع تطبيق صلاحياته التشغيلية (`Actor Context`).

---

## 2. التأصيل المعماري الثنائي للقدرات والميزات (Dual-Tier Paradigm)

يقوم التحول المعماري على التمييز الواضح والصارم بين مستويين من القدرات والميزات:

### أ. قدرات وميزات الأرتيفاكت (Artifact-Level Domain Capabilities & Features):
- **الموقع:** تعيش داخل المجلد `artifacts/{artifact_slug}/src/Capabilities` و `artifacts/{artifact_slug}/src/Features`.
- **المسؤولية:** منطق أعمال نقي ومحايد تماماً لأي واجهة مستخدم (UI-Agnostic & Context-Free). تتعامل مع جدول أو موديل محدد يتبع مجال الأرتيفاكت فقط.
- **إعادة الاستخدام:** قابلة للاستدعاء من أي تطبيق (`apps/auth`, `apps/panel`, `apps/web`)، ومن أي واجهة برمجية (API)، أو أمر سطري (`scribe command`)، أو مهمة خلفية (`queued job`).
- **أمثلة:**
  - `SaveContactCapability`: حفظ صف جهة اتصال في جدول `contacts`.
  - `SaveActorTranslationCapability`: حفظ ترجمة اسم الممثل في جدول `actor_translations`.
  - `VerifyPasswordCapability`: التحقق من مطابقة تجزئة كلمة المرور في `artifacts/authentication`.
  - `SaveLanguageFeature`: ميزة موديول الترجمة التي تنسق حفظ اللغة مع كافة ألسنتها وترجماتها.

### ب. قدرات وميزات التطبيق والسطح (Application-Level Surface Capabilities & Features):
- **الموقع:** تعيش داخل المجلد `apps/{surface}/src/Capabilities` و `apps/{surface}/src/Features`.
- **المسؤولية:** تنسيق سير عمل مركب يخص تجربة استخدام محددة في هذا السطح (Contextual Workflow).
- **التكامل بين الموديولات (Cross-Artifact Orchestration):** عندما تتطلب الشاشة الواحدة استدعاء قدرات من أرتيفاكتس متعددة (مثل تحديث الملف الشخصي الذي يتطلب تعديل البريد في `identity` وتعديل كلمة المرور في `authentication`)، يتم تجميعها في **ميزة على مستوى التطبيق (Application-Level Feature)** تستخدم محرك التدفق التبادلي النقي `$this->flow(...)` لتنفيذ كافة الخطوات داخل معاملة قاعدة بيانات ذرية واحدة (`Single Transaction`).
- **أمثلة:**
  - `LoginFeature` داخل `apps/auth`: تنسق جلب المستخدم والتحقق من كلمة المرور وإصدار الجلسة وتدوين التدقيق.
  - `UpdateProfileFeature` داخل `apps/panel`: تنسق تعديل البريد في جهات الاتصال وتعديل الاسم المترجم وتحديث سياق الممثل النشط.
  - `SwitchActorContextCapability` داخل `apps/panel`: تبديل المتجر أو الفرع الفعال للممثل في الجلسة الحالية.

### ج. مصفوفة معايير الفرز والقرار (Decision Matrix):

| البعد المعماري | قدرات وميزات الأرتيفاكت (`artifacts/{artifact}`) | قدرات وميزات التطبيق / السطح (`apps/{surface}`) |
| :--- | :--- | :--- |
| **طبيعة المسؤولية** | ذرية بحتة ومحايدة لواجهات العرض (Domain Invariant & UI-Agnostic). | موجهة لخدمة سياق استخدام محدد وسيناريو واجهة تفاعلية (Contextual & Surface-Specific). |
| **مجال التأثير** | تنحصر في الموديل وجداول الأرتيفاكت المعني وقواعد بياناته. | تعبر وتنسق موديولات متعددة (Cross-Artifact Orchestration) أو تخدم جلسة التطبيق. |
| **استخدام محرك التدفق (`$this->flow`)** | لتنسيق عمليات الأرتيفاكت نفسه (مثل حفظ الموديل + ترجماته). | لتنسيق عمليات عبر عدة أرتيفاكتس تخدم شاشة أو تدفقاً في التطبيق. |
| **إمكانية إعادة الاستخدام** | عامة وشاملة لكافة أجزاء المنظومة. | خاصة بسطح التقديم التابع له (`auth`, `panel`, `web`) ولا تصدر لباقي المنظومة. |

---

## 3. سلسلة التدفق وأنماط الاستدعاء المعمارية الثلاثة (Invocation Mechanics)

تلتزم كافة أسطح `apps/` بقاعدة **"Parcels In, Models/Outcomes Out"** عبر ثلاثة أنماط استدعاء رئيسية:

### النمط 1: التفويض المباشر من المتحكم إلى قدرة الأرتيفاكت (Direct Domain Invocation)
يُستخدم عندما يكون إجراء الواجهة مطابقاً تماماً لقدرة ذرية يوفرها الأرتيفاكت دون الحاجة لمنطق وسيط إضافي:

```php
declare(strict_types=1);

namespace Apps\Panel\Http\Controllers\Taxonomy;

use Heritage\Http\Response;
use Heritage\Routing\Controller;
use Ugarit\Artifacts\Taxonomy\Capabilities\Type\IndexTypesCapability;
use Ugarit\Artifacts\Taxonomy\Http\Requests\Type\Capabilities\IndexTypeRequest;
use Ugarit\Artifacts\Taxonomy\Parcels\Type\Capabilities\IndexTypeParcel;

/**
 * Controller delegating directly to an Artifact-level Capability.
 */
class TypeController extends Controller
{
    /**
     * Display a listing of types via the domain capability.
     *
     * @param IndexTypeRequest $request
     * @return Response
     */
    public function index(IndexTypeRequest $request): Response
    {
        return $this->page(
            IndexTypesCapability::class,
            IndexTypeParcel::fromArray($request->validated()),
            'panel/taxonomy/Types/Index'
        );
    }
}
```

---

### النمط 2: ميزة على مستوى التطبيق تنسق قدرات متعددة عبر محرك التدفق (App-Level Feature Orchestration)
تنشأ الميزة داخل مجلد السطح (`apps/panel/src/Features/Profile/UpdateProfileFeature.php`)، وتستخدم محرك التدفق التبادلي النقي `$this->flow(...)` لتنسيق استدعاء عدة قدرات من أرتيفاكتس مختلفة داخل معاملة ذرية موحدة (`Single Transaction`).

#### كود الميزة على مستوى التطبيق (`UpdateProfileFeature`):
```php
declare(strict_types=1);

namespace Apps\Panel\Features\Profile;

use Apps\Panel\Enums\Profile\UpdateProfileResult;
use Apps\Panel\Outcomes\Profile\UpdateProfileOutcome;
use Apps\Panel\Parcels\Profile\UpdateProfileParcel;
use Heritage\Capabilities\Attributes\Authorize;
use Heritage\Features\Feature;
use Heritage\Features\Flow\FlowState;
use Heritage\Outcomes\Outcome;
use Ugarit\Artifacts\Identity\Capabilities\Actor\Translation\SaveActorTranslationCapability;
use Ugarit\Artifacts\Identity\Capabilities\Contact\SaveContactCapability;
use Ugarit\Artifacts\Identity\Models\User;
use Ugarit\Artifacts\Identity\Parcels\Actor\Capabilities\Translation\SaveActorTranslationParcel;
use Ugarit\Artifacts\Identity\Parcels\Contact\Capabilities\SaveContactParcel;

/**
 * Application-level feature orchestrating profile updates across Identity domain capabilities.
 */
#[Authorize('updateProfile', User::class)]
class UpdateProfileFeature extends Feature
{
    /**
     * Perform the multi-capability flow for updating profile data.
     *
     * @param UpdateProfileParcel $data
     * @return Outcome
     */
    protected function perform(UpdateProfileParcel $data): Outcome
    {
        return $this->flow(UpdateProfileOutcome::class, UpdateProfileResult::FAILED)
            // Step 1: Save primary contact email via Identity Domain Capability
            ->step(
                'contact',
                SaveContactCapability::class,
                fn (FlowState $state) => new SaveContactParcel(
                    entity_id: $data->user->entity_id,
                    contact_type: 'email',
                    contact_value: $data->email,
                    is_primary: true
                ),
                failWith: UpdateProfileResult::FAILED_EMAIL_UPDATE
            )

            // Step 2: Save actor display name translation via Identity Domain Capability
            ->step(
                'actorTranslation',
                SaveActorTranslationCapability::class,
                fn (FlowState $state) => new SaveActorTranslationParcel(
                    actor_id: $data->actorId,
                    locale: $data->locale,
                    display_name: $data->displayName
                ),
                failWith: UpdateProfileResult::FAILED_NAME_UPDATE
            )

            // Step 3: Conclude flow and emit success outcome
            ->finish(fn (FlowState $state) => UpdateProfileOutcome::fromResult(
                UpdateProfileResult::SUCCESS,
                ['user' => $data->user, 'contact' => $state->contact]
            ));
    }
}
```

#### كود المتحكم الخفيف في لوحة التحكم (`ProfileController`):
```php
declare(strict_types=1);

namespace Apps\Panel\Http\Controllers;

use Apps\Panel\Features\Profile\UpdateProfileFeature;
use Apps\Panel\Http\Requests\UpdateProfileRequest;
use Apps\Panel\Parcels\Profile\UpdateProfileParcel;
use Heritage\Http\RedirectResponse;
use Heritage\Routing\Controller;

/**
 * Thin controller executing the application-level profile update feature.
 */
class ProfileController extends Controller
{
    /**
     * Update the authenticated user's profile information.
     *
     * @param UpdateProfileRequest $request
     * @return RedirectResponse
     */
    public function update(UpdateProfileRequest $request): RedirectResponse
    {
        return $this->back(
            UpdateProfileFeature::class,
            UpdateProfileParcel::fromRequest($request)
        );
    }
}
```

---

### النمط 3: ميزة المصادقة على مستوى تطبيق بوابة الدخول (`apps/auth`)
تتحكم بوابة المصادقة في تدفق تسجيل الدخول المركزي عبر تنسيق أرتيفاكت التحقق (`artifacts/authentication`) وأرتيفاكت الهوية (`artifacts/identity`):

```php
declare(strict_types=1);

namespace Apps\Auth\Features;

use Apps\Auth\Enums\LoginResult;
use Apps\Auth\Outcomes\LoginOutcome;
use Apps\Auth\Parcels\LoginParcel;
use Heritage\Features\Feature;
use Heritage\Features\Flow\FlowState;
use Heritage\Outcomes\Outcome;
use Ugarit\Artifacts\Authentication\Capabilities\Password\VerifyPasswordCapability;
use Ugarit\Artifacts\Authentication\Parcels\Password\Capabilities\VerifyPasswordParcel;
use Ugarit\Artifacts\Identity\Capabilities\User\FindUserByCredentialCapability;
use Ugarit\Artifacts\Identity\Parcels\User\Capabilities\FindUserByCredentialParcel;

/**
 * Application-level feature orchestrating the secure authentication flow.
 */
class LoginFeature extends Feature
{
    /**
     * Execute authentication workflow.
     *
     * @param LoginParcel $data
     * @return Outcome
     */
    protected function perform(LoginParcel $data): Outcome
    {
        return $this->flow(LoginOutcome::class, LoginResult::FAILED_CREDENTIALS)
            // Step 1: Locate user entity via credential capability
            ->step(
                'user',
                FindUserByCredentialCapability::class,
                new FindUserByCredentialParcel(credential: $data->login),
                failWith: LoginResult::USER_NOT_FOUND
            )

            // Step 2: Verify password hash against Authentication domain
            ->step(
                'verified',
                VerifyPasswordCapability::class,
                fn (FlowState $state) => new VerifyPasswordParcel(
                    userId: $state->user->id,
                    plainPassword: $data->password
                ),
                failWith: LoginResult::INVALID_PASSWORD
            )

            // Step 3: Conclude flow and emit success outcome
            ->finish(fn (FlowState $state) => LoginOutcome::fromResult(
                LoginResult::SUCCESS,
                $state->user
            ));
    }
}
```

---

### مخطط التسلسل البياني الشامل لسلسلة التدفق:

```mermaid
sequenceDiagram
    autonumber
    actor User as المستخدم (المتصفح)
    participant Route as موجه السطح (apps/panel/routes/web.php)
    participant Request as التحقق والصلاحية (apps/panel/Http/Requests)
    participant Controller as المتحكم الخفيف (apps/panel/Http/Controllers)
    participant Parcel as كائن البيانات (apps/panel/Parcels)
    participant AppFeature as ميزة التطبيق (apps/panel/Features)
    participant DomainCap as قدرة الأرتيفاكت (artifacts/identity/Capabilities)
    participant Repo as مستودع النواة (artifacts/identity/Repositories)
    participant DB as قاعدة البيانات
    participant Responder as محول الاستجابة (Inertia Responder)

    User->>Route: طلب إجراء (تعديل الملف الشخصي)
    Route->>Request: فحص صحة المدخلات والصلاحيات (#[ForAction])
    Request->>Controller: تسليم البيانات الموثوقة
    Controller->>Parcel: إنشاء البارسل (Strongly-Typed Data Envelope)
    Controller->>AppFeature: تمرير البارسل وتشغيل محرك التدفق ($this->flow)
    AppFeature->>DomainCap: استدعاء قدرة حفظ جهة الاتصال (SaveContactCapability)
    DomainCap->>Repo: استدعاء المستودع (عبر الواجهة Interface)
    Repo->>DB: الحفظ الذري للبيانات
    DB-->>Repo: تأكيد الحفظ
    Repo-->>DomainCap: Model
    DomainCap-->>AppFeature: ContactModel
    AppFeature->>DomainCap: استدعاء قدرة ترجمة الاسم (SaveActorTranslationCapability)
    DomainCap->>Repo: حفظ الترجمة في actor_translations
    Repo->>DB: الحفظ الذري
    DB-->>Repo: تأكيد الحفظ
    Repo-->>DomainCap: TranslationModel
    DomainCap-->>AppFeature: TranslationModel
    AppFeature-->>Controller: إرجاع النتيجة الموحدة (UpdateProfileOutcome)
    Controller->>Responder: $this->back() مع التغذية الراجعة
    Responder-->>User: تحديث واجهة Inertia مع Toast باللون الأخضر (#14A800)
```

---

## 4. جدول تمايز المسؤوليات بين التطبيقات الثلاثة

| الخاصية / البعد | 1. تطبيق المصادقة (`apps/auth`) | 2. تطبيق الموقع العام (`apps/web`) | 3. تطبيق لوحة التحكم (`apps/panel`) |
| :--- | :--- | :--- | :--- |
| **الجمهور المستهدف** | كافة المستخدمين المسجلين أو الجدد للتحقق | زوار الإنترنت والعملاء المحتملون | المديرون، الموظفون، وأصحاب المنشآت |
| **طبيعة الواجهة** | شاشات مركزة، بطاقات دخول نظيفة، بسيطة | صفحات تسويقية غنية، سريعة، متوافقة مع الـ SEO | واجهة لوحة تحكم كاملة (Sidebar, Header, DataTables) |
| **نوع الحارس (Guard)** | `web` (لإصدار وتأكيد الجلسة) | `web` أو ضيف (`guest`) | حارس لوحة مخصص ومحمي بميدلوير الصلاحيات |
| **المسارات الأساسية** | `/login`, `/register`, `/forgot-password`, `/2fa` | `/`, `/{locale}`, `/about`, `/contact`, `/pricing` | `/panel`, `/panel/entities`, `/panel/roles`, `/panel/settings` |
| **الموديولات المستهلكة من `artifacts/`** | `authentication`, `identity`, `taxonomy` | `cms`, `taxonomy`, `i18n` | كافة الموديولات حسب الصلاحية الممنوحة |
| **الميزات على مستوى التطبيق** | `LoginFeature`, `RegisterFeature` | `SubmitContactFeature` | `UpdateProfileFeature`, `UpdatePasswordFeature` |
| **القدرات على مستوى التطبيق** | `VerifyTwoFactorCodeCapability` | `TrackVisitorEventCapability` | `SwitchActorContextCapability`, `ToggleThemeCapability` |
| **نقطة الدخول للواجهة** | `@/apps/auth/pages/*` | `@/apps/web/pages/*` | `@/apps/panel/pages/*` و `{artifact}::{page}` |

---

## 5. الهيكل الهندسي المتكامل للمجلدات

```text
ugarit/
├── apps/                                           # الحاوية الكبرى لكافة التطبيقات والأسطح
│   │
│   ├── auth/                                       # [تطبيق 1]: بوابة المصادقة المركزية
│   │   ├── routes/
│   │   │   ├── web.php                             # مسارات: login, register, password reset, 2FA
│   │   │   └── api.php                             # نقاط مصادقة الـ API والـ Passkeys
│   │   ├── src/
│   │   │   ├── Capabilities/                       # قدرات خاصة بسطح المصادقة
│   │   │   │   ├── VerifyTwoFactorCodeCapability.php
│   │   │   │   └── InvalidateUserSessionsCapability.php
│   │   │   ├── Features/                           # ميزات تدفقات الدخول والتسجيل المركبة
│   │   │   │   ├── LoginFeature.php
│   │   │   │   ├── RegisterFeature.php
│   │   │   │   └── ResetPasswordFeature.php
│   │   │   ├── Http/
│   │   │   │   ├── Controllers/
│   │   │   │   │   ├── AuthenticatedSessionController.php
│   │   │   │   │   ├── RegisteredUserController.php
│   │   │   │   │   ├── PasswordResetController.php
│   │   │   │   │   └── TwoFactorChallengeController.php
│   │   │   │   ├── Middleware/
│   │   │   │   │   ├── RedirectIfAuthenticated.php
│   │   │   │   │   └── EnsureTwoFactorConfirmed.php
│   │   │   │   └── Requests/
│   │   │   │       ├── LoginRequest.php
│   │   │   │       ├── RegisterRequest.php
│   │   │   │       └── ResetPasswordRequest.php
│   │   │   ├── Outcomes/
│   │   │   ├── Parcels/
│   │   │   └── Providers/
│   │   │       ├── AuthAppServiceProvider.php      # تسجيل إعدادات Fortify وتعيين واجهات الدخول
│   │   │       └── RouteServiceProvider.php        # ربط وتوجيه مسارات Auth
│   │
│   ├── web/                                        # [تطبيق 2]: الموقع العام وتجربة الزوار
│   │   ├── routes/
│   │   │   └── web.php                             # مسارات: Welcome, About, Services, Contact
│   │   ├── src/
│   │   │   ├── Features/                           # ميزات النماذج والطلبات العامة
│   │   │   │   └── SubmitContactFormFeature.php
│   │   │   ├── Http/
│   │   │   │   ├── Controllers/
│   │   │   │   │   ├── HomeController.php
│   │   │   │   │   ├── PageController.php
│   │   │   │   │   └── ContactController.php
│   │   │   │   └── Requests/
│   │   │   │       └── SubmitContactRequest.php
│   │   │   ├── Outcomes/
│   │   │   ├── Parcels/
│   │   │   └── Providers/
│   │   │       ├── WebAppServiceProvider.php       # إعدادات الواجهة العامة و SEO Tags
│   │   │       └── RouteServiceProvider.php        # تسجيل مسارات الموقع وتوجيه اللغات
│   │
│   └── panel/                                      # [تطبيق 3]: لوحة التحكم والإدارة المركزية
│       ├── routes/
│       │   ├── web.php                             # مسارات: Dashboard, Entities, Roles, Taxonomy
│       │   └── settings.php                        # مسارات: Profile, Security, Appearance
│       ├── src/
│       │   ├── Capabilities/                       # قدرات خاصة بسطح اللوحة
│       │   │   ├── SwitchActorContextCapability.php
│       │   │   └── TogglePanelThemeCapability.php
│       │   ├── Features/                           # ميزات اللوحة وسير العمل المشترك
│       │   │   ├── Profile/
│       │   │   │   └── UpdateProfileFeature.php
│       │   │   └── Security/
│       │   │       └── UpdatePasswordFeature.php
│       │   ├── Http/
│       │   │   ├── Controllers/
│       │   │   │   ├── DashboardController.php
│       │   │   │   ├── ProfileController.php
│       │   │   │   └── SecurityController.php
│       │   │   ├── Middleware/
│       │   │   │   ├── EnsureActorHasAccess.php    # التحقق من صلاحيات الممثل (Actor)
│       │   │   │   ├── SetCurrentActorContext.php  # حقن سياق العمل النشط (المتجر / الفرع)
│       │   │   │   └── HandlePanelInertia.php      # حقن بيانات اللوحة (Sidebar, Stats, User)
│       │   │   └── Requests/
│       │   │       ├── UpdateProfileRequest.php
│       │   │       └── ChangePasswordRequest.php
│       │   ├── Outcomes/
│       │   ├── Parcels/
│       │   └── Providers/
│       │       ├── PanelAppServiceProvider.php     # تسجيل صلاحيات اللوحة وملاحة القائمة
│       │       └── RouteServiceProvider.php        # تسجيل مسارات اللوحة المحمية
│
├── artifacts/                                      # [النواة المركزية]: مجالات الأعمال النقية (ADA Domain)
│   ├── identity/                                   # الكيانات، المستخدمين، جهات الاتصال، الممثلين
│   ├── authentication/                             # كلمات المرور، التدقيق، الجلسات
│   ├── authorization/                              # الأدوار، الصلاحيات، القيود
│   ├── taxonomy/                                   # جدول الأنواع والتصنيفات المركزي
│   ├── i18n/                                       # محرك اللغات والترجمة متعدد الألسن
│   └── ...                                         # باقي الأرتيفاكتس الخدمية
│
├── bootstrap/
│   ├── app.php                                     # مشغل التطبيقات وموجه السطوح المركزي
│   └── providers.php                               # مسجل مزودي الخدمة المركزي
│
├── config/
│   ├── apps.php                                    # إعدادات توزيع الأسطح والنطاقات والبادئات
│   ├── auth.php                                    # إعداد الحراس (Guards) ومزودي الهوية
│   └── session.php                                 # مشاركة الكوكيز والدخول الموحد عبر النطاق
│
├── resources/
│   └── js/                                         # واجهات المستخدم (Inertia + Vue 3)
│       ├── apps/
│       │   ├── auth/                               # صفحات وقوالب الدخول (Login, Register...)
│       │   ├── web/                                # صفحات وقوالب الموقع (Welcome, Pages...)
│       │   └── panel/                              # صفحات وقوالب اللوحة وإضافات الأرتيفاكتس
│       ├── components/                             # المكونات العامة المشتركة
│       └── composables/                            # مكتبات الحالة المشتركة (Theme, Locale...)
│
└── vite.config.ts                                  # إعدادات Vite للبناء المتعدد والـ Hot Reload
```

---

## 6. التحول المعماري في فضاء الأسماء (`composer.json`)

يتم إلغاء مساحة الاسم القديمة `"App\\": "app/"`، واعتماد مساحات أسماء صريحة ومعزولة لكل تطبيق داخل `apps/`:

```json
"autoload": {
    "psr-4": {
        "Apps\\Auth\\": "apps/auth/src/",
        "Apps\\Web\\": "apps/web/src/",
        "Apps\\Panel\\": "apps/panel/src/",
        "Database\\Factories\\": "database/factories/",
        "Database\\Seeders\\": "database/seeders/",
        "Ugarit\\Artifacts\\": "artifacts/"
    }
}
```

> [!NOTE]
> أثناء مرحلة الانتقال، ولضمان عدم حدوث أي كسر لحظي في بيئات التطوير، يمكن الإبقاء المؤقت على `"App\\": "app/"` حتى يتم نقل كافة الملفات والتأكد من نجاح اختبارات كافة الأسطح عبر `composer dump-autoload`.

---

## 7. محرك التوجيه وتوزيع الحركة (Routing Engine & Traffic Dispatching)

لتحقيق التوافق الكامل بين بيئة التطوير المحلية (Local Machine) وبيئة الإنتاج السحابية (Production)، سنعتمد **المحرك الهجين (Hybrid Surface Router)** عبر ملف إعداد مركزي:

### أ. ملف الإعداد المركزي `config/apps.php`:
```php
<?php

declare(strict_types=1);

return [
    /*
    |--------------------------------------------------------------------------
    | Surface Routing Mode
    |--------------------------------------------------------------------------
    | 'subdomain' : auth.domain.com | panel.domain.com | domain.com
    | 'path'      : domain.com/auth | domain.com/panel | domain.com
    | 'auto'      : Auto-detects domain format; supports both subdomains & paths
    */
    'mode' => env('UGARIT_SURFACE_MODE', 'auto'),

    /*
    |--------------------------------------------------------------------------
    | Root Domain Configuration
    |--------------------------------------------------------------------------
    */
    'domain' => env('APP_DOMAIN', 'ugarit.test'),

    /*
    |--------------------------------------------------------------------------
    | Registered Applications / Surfaces
    |--------------------------------------------------------------------------
    */
    'surfaces' => [
        'auth' => [
            'prefix'    => 'auth',
            'subdomain' => env('AUTH_SUBDOMAIN', 'auth'),
            'provider'  => \Apps\Auth\Providers\AuthAppServiceProvider::class,
            'home'      => '/login',
        ],
        'panel' => [
            'prefix'    => 'panel',
            'subdomain' => env('PANEL_SUBDOMAIN', 'panel'),
            'provider'  => \Apps\Panel\Providers\PanelAppServiceProvider::class,
            'home'      => '/panel',
        ],
        'web' => [
            'prefix'    => '',
            'subdomain' => null,
            'provider'  => \Apps\Web\Providers\WebAppServiceProvider::class,
            'home'      => '/',
        ],
    ],
];
```

### ب. تكامل الإقلاع في `bootstrap/app.php`:
يقوم ملف الإقلاع بتحميل موجهات التطبيقات الثلاثة تلقائياً:
- مسارات المصادقة يتم تحميلها عبر `apps/auth/routes/web.php`.
- مسارات لوحة التحكم يتم تحميلها عبر `apps/panel/routes/web.php` وتغليفها بحراس الجلسة والصلاحيات.
- مسارات الموقع العام يتم تحميلها عبر `apps/web/routes/web.php`.

---

## 8. معمارية الجلسات، الحراس (Guards)، والدخول الموحد (SSO)

1. **مشاركة الكوكي عبر النطاق الموحد (Unified Cookie Scope):**
   - في ملف `config/session.php`:
     ```php
     'domain' => env('SESSION_DOMAIN', '.ugarit.test'),
     'same_site' => 'lax',
     ```
   - النقطة في بداية النطاق (`.ugarit.test`) تتيح للمتصفح إرسال كوكي الجلسة تلقائياً سواء كان الطلب موجهاً إلى `ugarit.test` أو `auth.ugarit.test` أو `panel.ugarit.test`.

2. **عزل الحراس وسياقات التشغيل (`config/auth.php`):**
   - **حارس `web`:** الحارس الافتراضي للمستخدمين العاديين، يتحقق من هوية المستخدم (`User`).
   - **حارس `panel`:** حارس متخصص يتحقق من أن المستخدم يمتلك سجلاً نشطاً كممثل (`Actor`) في جدول `actors` ومرتبط بدور تشغيلي مصرح له بالدخول.

3. **سير عمل التحويل التلقائي والدخول الموحد (SSO Redirection Flow):**
   - زائر يطلب: `https://panel.ugarit.test/dashboard`
   - وسيط الحماية `EnsureActorHasAccess` يكتشف عدم وجود جلسة فعالة.
   - يتم تحويل الزائر تلقائياً إلى:
     `https://auth.ugarit.test/login?redirect=https://panel.ugarit.test/dashboard`
   - يقوم تطبيق `apps/auth` بالتحقق من بيانات الدخول عبر استدعاء `LoginFeature`.
   - عند نجاح المصادقة، يتم إصدار الجلسة وتوجيه المتصفح مباشرة إلى رابط الـ `redirect`.
   - لوحة التحكم تقرأ نفس كوكي الجلسة المشترك وتمنح المستخدم الوصول الفوري دون الحاجة لتسجيل دخول ثانٍ.

---

## 9. تكامل أوامر `scribe` لتوليد الميزات والقدرات (Scribe-First Generation)

للحفاظ على قاعدة **Scribe-First Architecture**، يتم تعزيز أوامر التوليد لدعم تحديد السطح المستهدف (`--surface`) أو الأرتيفاكت المستهدف (`--artifact`):

### 1. توليد قدرة أو ميزة على مستوى السطح / التطبيق:
```bash
# توليد ميزة على مستوى تطبيق لوحة التحكم:
php scribe make:feature UpdateProfile --surface=panel

# توليد قدرة على مستوى تطبيق بوابة الدخول:
php scribe make:capability VerifyTwoFactorCode --surface=auth

# توليد بارسل على مستوى السطح:
php scribe make:parcel UpdateProfile --surface=panel
```

### 2. توليد قدرة أو ميزة على مستوى الأرتيفاكت في النواة:
```bash
# توليد ميزة تدفق كاملة داخل أرتيفاكت معين:
php scribe make:feature SaveLanguage --artifact=i18n

# توليد قدرة ذرية داخل أرتيفاكت:
php scribe make:capability SaveContact --artifact=identity --model=Contact
```

---

## 10. تجميع الواجهات عبر Vite ونظام التصميم المعتمد

### أ. ملف `vite.config.ts` المتعدد:
الواجهات مبنية بالفعل في مجلد `resources/js/apps/` ومفروزة إلى:
- `@/apps/auth` (شاشات تسجيل الدخول، استعادة كلمة المرور، التحقق الثنائي)
- `@/apps/web` (شاشات الموقع العام وصفحات الهبوط)
- `@/apps/panel` (لوحة التحكم وشاشات الأرتيفاكتس `{artifact}::{page}`)

سيتم تحديث ملف `vite.config.ts` لضمان:
1. دعم استيراد المكونات المشتركة من `@/components` و `@/composables`.
2. استيراد شاشات لوحات الأرتيفاكتس تلقائياً وفق النمط المعتمد:
   `./apps/panel/artifacts/*/pages/**/*.vue`.

### ب. الالتزام الصارم بهوية الألوان الرسمية لأوغاريت:
كافة شاشات الأسطح الثلاثة (`auth`, `web`, `panel`) تلتزم بنظام التصميم المعتمد:
- **Mist (`#F5F5F5`):** خلفية الكانفاس لصفحات الدخول ولوحة التحكم (70%).
- **White (`#FFFFFF`):** خلفية البطاقات والحاويات والقوائم المنسدلة.
- **Ink (`#16211C`):** العناوين الرئيسية والنصوص البارزة (25%).
- **Graphite (`#333333`):** نصوص المحتوى والفقرات والمدخلات.
- **Green (`#14A800`):** أزرار الإجراءات الرئيسية والمؤشرات الرقمية (Accent 5% - يُمنع كخلفية).
- **Green Wash (`#EAF6E8`):** وسوم الحالة والبادجات وخلفيات مربعات الأيقونات.
- **الخطوط:** `IBM Plex Sans Arabic` للعربي، و `IBM Plex Sans` للإنجليزي، و `IBM Plex Mono` للأكواد.

---

## 11. خطة العمل التنفيذية المرحلية (Phased Execution Roadmap)

تنقسم خطة التنفيذ إلى 7 مراحل هندسية متسلسلة بدقة لضمان استقرار المنظومة بالكامل:

```text
المرحلة 1: التأسيس الهيكلي وفضاء الأسماء
   ├── إنشاء هيكل المجلدات apps/auth, apps/web, apps/panel
   ├── إنشاء مجلدات Features, Capabilities, Parcels, Outcomes داخل كل سطح
   ├── تحديث composer.json وتفعيل PSR-4 لكل تطبيق
   └── إنشاء ملف الإعداد config/apps.php

المرحلة 2: تطهير واعتماد قدرات النواة في artifacts/
   ├── مراجعة قدرات artifacts/identity (SaveContact, SaveActor, SaveActorTranslation)
   ├── مراجعة قدرات artifacts/authentication (VerifyPassword, RotatePassword)
   └── تطبيق قاعدة الريبوزيتوري الصارمة وإلغاء الاستعلامات المباشرة

المرحلة 3: بناء وتوطين ميزات وقدرات التطبيقات (apps/)
   ├── بناء LoginFeature و RegisterFeature في apps/auth عبر Flow Engine
   ├── بناء UpdateProfileFeature و UpdatePasswordFeature في apps/panel عبر Flow Engine
   └── تطبيق قدرات السطح الخاصة (مثل SwitchActorContextCapability)

المرحلة 4: ربط مسارات ومتحكمات الأسطح (Routing & Surface Controllers)
   ├── تحديث متحكمات apps/panel لتكون Thin Controllers بنسبة 100% ($this->page, $this->back)
   ├── نقل مسارات الدخول إلى apps/auth/routes/web.php
   ├── نقل مسارات الموقع العام إلى apps/web/routes/web.php
   └── ضبط وسائط التحقق من الممثل (Actor Context Middleware)

المرحلة 5: تكامل محرك التوجيه والإقلاع المركزي
   ├── كتابة وتفعيل Service Providers لكل تطبيق (Auth, Web, Panel)
   ├── تحديث bootstrap/app.php لدعم توزيع الأسطح تلقائياً بنمط auto
   └── اختبار مشاركة الكوكي والدخول الموحد (SSO) عبر النطاق

المرحلة 6: تجميع الواجهات وضبط نظام التصميم (Vite & Inertia Integration)
   ├── ضبط استيراد المسارات والصفحات في resources/js/apps/*
   ├── فحص توافق مسارات Wayfinder والـ Actions
   ├── مطابقة الألوان مع دستور أوغاريت (الأخضر لكنة 5% فقط)
   └── تشغيل أمر البناء والتحقق من سلامة الحزم وخلوها من الأخطاء

المرحلة 7: الفحص الهندسي الصارم والمزامنة الحية (Testing & Lab Sync)
   ├── اختبار تدفق كامل: زائر -> web -> تحويل إلى auth -> لوحة التحكم panel
   ├── تشغيل أداة التحليل الساكن ugaritstan
   ├── تنسيق الأكواد بنسبة 100% عبر ugarit/pint
   └── مزامنة التغييرات المعمارية فورياً وتطبيقها على المختبر الحي (lab/vue)
```

---

## 12. القرارات المعمارية المعتمدة والتنفيذ الهندسي المكتمل (Architectural Decisions & Implementation Record)

تم بحمد الله اعتماد وتطبيق كافة القرارات المعمارية بإشراف وتوجيه قائد الرؤية الأستاذ **معاذ أبو عودة (Muath R Abu Ouda)**:

1. **المعمارية الثنائية للقدرات والميزات (Dual-Tier Paradigm):**
   - **القرار المعتمد:** الخيار (أ) — اعتماد طبقة Features و Capabilities على مستوى كل تطبيق في `apps/` لتنسيق سير العمل التفاعلي، واستدعاء قدرات وميزات النواة في `artifacts/` عبر محرك التدفق التبادلي `$this->flow(...)`.

2. **تسمية سطح لوحة التحكم:**
   - **القرار المعتمد:** الخيار (أ) — استخدام المسمى `apps/panel` ليتطابق هندسياً بنسبة 100% مع واجهات الفرونت إند في `resources/js/apps/panel` ومسار الرابط `/panel`.

3. **نمط التوجيه المحلي (Local Surface Routing):**
   - **القرار المعتمد:** الخيار (أ) — النمط الهجين التلقائي (`auto`) المعرّف في `config/apps.php` الذي يدعم المسارات المباشرة أثناء التطوير (`/auth`, `/panel`, `/`) والنطاقات الفرعية عند تفعيلها.

4. **إلغاء مساحة الاسم القديمة `App\`:**
   - **القرار المعتمد:** الخيار (ب) — الإلغاء الفوري الصارم؛ تم تطهير `composer.json` وحذف مجلد `app/` بالكامل وتفعيل مساحات الأسماء الرسمية:
     - `Apps\Auth\` ➔ `apps/auth/src/`
     - `Apps\Panel\` ➔ `apps/panel/src/`
     - `Apps\Web\` ➔ `apps/web/src/`
   - تم تحديث نواة إطار أوغاريت (`Heritage\Foundation\Application` و `ApplicationBuilder`) للتعرف الذاتي التلقائي على مساحات الأسماء في مجلد `apps/`.

5. **معمارية فرونت إند الأرتيفاكت وتوزيع الواجهات (Frontend Artifact Relocation):**
   - **تسمية صفحات الأرتيفاكت في لوحة التحكم (Artifact Pages):**
     - **القرار المعتمد:** الخيار (أ) — وضع كافة صفحات الأرتيفاكت (157 صفحة) في مسار:
       `resources/js/apps/panel/pages/{artifact}/{page}.vue`
       لتتطابق 1:1 مع استدعاءات Inertia السابقة `{artifact}::{page}` عبر الدالة `$this->page(...)` في الباك إند دون الحاجة لأي تعديل في الـ Controllers.
   - **تخطيطات الأرتيفاكت (Artifact Layouts):**
     - **القرار المعتمد:** الخيار (أ) — نقل كافة التخطيطات (63 ملفاً و14 موديولاً) إلى:
       `resources/js/apps/panel/layouts/artifacts/{slug}/`
       لتكون تابعة معمارياً لسطح لوحة التحكم ومستقلة عن مكونات الأرتيفاكت النقية.
   - **المكونات والأجزاء والأقسام النقية (Pure Domain UI Components):**
     - نقلها وتجميعها في جذر واجهات الفرونت إند:
       `resources/js/artifacts/{slug}/`
       وهي تضم حصراً:
       - `partials/{model}/` (الأجزاء والنماذج والـ Dialogs والـ Columns) — 903 ملفات.
       - `components/` (المكونات التفاعلية الخاصة بالأرتيفاكت).
       - `composables/` (الدوال التركيبية الخاصة بالأرتيفاكت).
       - `types/` (تعريفات TypeScript الخاصة بالأرتيفاكت) — 64 ملفاً.
       - `navigation.ts` (عناصر القوائم والتنقل) — 9 ملفات.
     - **خلو تام من الصفحات أو التخطيطات:** لا يحتوي مجلد `resources/js/artifacts/` على أي صفحة (`pages`) أو أي تخطيط (`layouts`).
   - **سجل الموديولات (Registry):**
     - نقل `registry.ts` إلى `resources/js/apps/panel/registry.ts` وتحديث دالة مسح الصفحات `panelModulePageGlob`.
   - **حذف المجلد القديم:** تم حذف `resources/js/apps/panel/artifacts/` بالكامل بعد نقل كافة محتوياته وتحديث 798 ملف استيراد.

6. **توطين مسارات بوابة المصادقة وتوحيد المنهجية (Localized Auth Surface Routing):**
   - **إلغاء مسارات Fortify الافتراضية:** تفعيل `Fortify::ignoreRoutes()` داخل `Apps\Auth\Providers\AuthAppServiceProvider::register()`.
   - **التسجيل المترجم (Localized Groups):** لف مسارات المصادقة داخل `Route::localized(...)` في `apps/auth/routes/web.php` لتوليد المسارات المترجمة تلقائياً لكل لغة مفعلة (`ar/login`, `en/login`, `ar/register`, `en/register`, `ar/forgot-password`, `en/forgot-password`... إلخ) مدعومة بوسيط `SetLocaleFromUrl`.
   - **المسارات الجذرية المرنة (Resilient Root Endpoints):** توفير مسارات جذرية مباشرة (`/login`, `/register`, إلخ) تخدم الدخول المباشر مع استنتاج اللغة من الجلسة والكوكيز، وتضمن التوافقية التراجعية بنسبة 100% مع كافة الاختبارات والعملاء الخارجيين.
   - **تكامل واجهات الدخول (Inertia & Wayfinder):** تحديث `Login.vue` و `Welcome.vue` لربط أزرار الدخول والتسجيل بلغة التصفح الحالية تلقائياً (`/{locale}/login`)، ودعم النصوص المترجمة بالكامل عبر `laravel-vue-i18n`.

7. **الفصل المعماري الكامل بين التدويل (i18n) والتوطين (l10n) ومنظومة العولمة (Globalization):**
   - **توليد أرتيفاكت التوطين (`artifacts/l10n`):** تم إنشاؤه وفق منهجية Scribe-First عبر `php scribe make:artifact l10n`.
   - **فصل النواة اللغوية عن التكييف الإقليمي:**
     - `artifacts/i18n`: مخصص حصراً للغات العالمية (`languages` table)، أكواد ISO-639، اتجاهات الكتابة (`ltr`/`rtl`)، ومحرك الترجمات في Eloquent.
     - `artifacts/l10n`: مخصص للكنات الإقليمية والمحليات (`locales` table)، الربط بالدول (`geography`)، محرك حل اللكنة (`DatabaseLocaleResolver`)، مساعدات اللكنة (`LocaleHelper`)، إدارة مخصصات ملفات الترجمة (`lang/overrides`)، وتبديل إعدادات اللكنة للمستخدم (`settings/locale`).
   - **مجموعة العولمة (Globalization Navigation Group):** توحيد الأرتيفاكتس الثلاثة في شريط تنقل لوحة التحكم ضمن مجموعة `globalization` وتضم:
     1. **Geography** (الجغرافيا) -> `/panel/artifact/geography`
     2. **Internationalization** (التدويل واللغات) -> `/panel/artifact/i18n`
     3. **Localization** (التوطين والمحليات) -> `/panel/artifact/l10n`
   - **التوافقية التراجعية الكاملة (Zero Breaking Changes):** تم بناء جسور توافقية (Bridges & Aliases) لكل من `DatabaseLocaleResolver` و `Locale` داخل `i18n` تضمن استمرار عمل كافة الحزم والاختبارات دون أي تعطل.
   - **تكامل محرك الصفحات في النواة (PageFinder Integration):** تحديث `PageFinder.php` في نواة إطار أوغاريت ليدعم مسارات الصفحات المنقولة مباشرة في `resources/js/apps/panel/pages/{artifact}`.

---

## 13. نتائج الفحص الهندسي والتحقق النهائي (Verification & Health Check)

| محور الفحص | الأداة | النتيجة | التفاصيل |
| :--- | :--- | :---: | :--- |
| **تحميل الفئات التلقائي (PSR-4)** | `composer dump-autoload` | **ناجح 100%** | توليد خريطة 11,569 فئة مع مساحات أسماء `Apps\*` و `Ugarit\Artifacts\L10n\*` بنجاح وخلو تام من أخطاء الـ Discovery |
| **بناء الفرونت إند (Vite & Inertia)** | `npm run build` (`vp build`) | **ناجح 100%** | تحويل وبناء 7,293 وحدة برمجية في 58.20 ثانية دون أي خطأ (0 errors) |
| **حزمة اختبارات Pest الكاملة** | `vendor/bin/pest` | **ناجح 100%** | **نجاح 148 اختباراً كاملاً و828 توكيداً (Assertions)** بنسبة 100% ودون أي فشل (0 failures) |
| **اختبارات التوطين والتدويل** | `pest tests/Feature/L10nArtifactTest.php` | **ناجح 100%** | نجاح كافة اختبارات أرتيفاكت التوطين والتدويل وصفحات اللوحة وإعدادات اللكنة |
| **اختبارات عقود الترجمة** | `pest tests/Feature/TranslationsContractTest.php` | **ناجح 100%** | نجاح 14 اختباراً و60 توكيداً لمحرك الترجمة والـ DatabaseLocaleResolver الجديد |
| **توليد مسارات تايب سكريبت** | `php scribe wayfinder:generate` | **ناجح 100%** | توليد كافة مسارات Wayfinder تشمل مسار ملخص التوطين الجديد `l10n.artifact.show` بنجاح |

---
*تم توثيق وتحديث هذه الوثيقة الرسمية في مسار جذر المشروع: [`j:\ugarit\MULTI_APP_SURFACE_ARCHITECTURE_PLAN.md`](file:///j:/ugarit/MULTI_APP_SURFACE_ARCHITECTURE_PLAN.md).*
*كافة البنى المعمارية للأسطح المتعددة والفرونت إند والباك إند مطبقة ومحققة ومتوافقة تماماً مع دستور أوغاريت البرمجي.*




# الدليل المعماري الصارم لمنظومة أوغاريت (Ugarit ADA Architecture Specification)
## المرجع الهندسي الشامل لمعمارية الأرتيفاكت ومحرك القدرات وسلسلة التدفق وتوليد الأكواد عبر `scribe`

> [!IMPORTANT]
> **المرجعية الدستورية العليا:**
> هذا الدليل يمثل المرجع المعماري الصارم والمعياري لمنظومة أوغاريت، والمستخلص من النواة البرمجية لإطار العمل والتحليل المعماري العميق لموديول التوطين الدولي المرجعي (`artifacts/i18n`) ومنظومة الكيانات والهوية (`artifacts/identity` و `artifacts/taxonomy`).
> **يُحظر تماماً كتابة أي موديول، موديل، قدرة، ميزة، أو كود برمجي يخالف هذا المعمار.**

---

## 1. الرؤية والأساس المعماري (Core Paradigm: ADA Architecture)

تعتمد منظومة أوغاريت معمارية قائمة على الأرتيفاكتس (**Artifact-Driven Architecture - ADA**)، حيث يُقسم النظام إلى مجالات أعمال مستقلة تماماً وقائمة بذاتها تُسمى **أرتيفاكتس (Artifacts)** تعيش داخل المجلد الرئيسي `artifacts/`.

### مبادئ المعمارية الجوهرية:
1. **الاستقلالية التامة والعزل المعماري (Domain Isolation):** كل أرتيفاكت يمثل حزمة برمجية متكاملة (Standalone Package) تمتلك مانيفست خاص بها (`art.php`)، ملف إعدادات، مايجريشن، موديلاتها، قدراتها، ميزاتها، واجهاتها، وقواعد بياناتها.
2. **القدرة الذرية (Atomic Capability):** كل عملية تجارية على سجل واحد في جدول محدد هي **قدرة مستقلة (Capability)** لها مسؤولية واحدة حصرية (Single Responsibility).
3. **الميزة ومنسق التدفق (Workflow Feature):** عند الحاجة لتنفيذ عملية مركبة تضم عدة خطوات أو عدة جداول أو استدعاء عدة قدرات (مثل حفظ موديل مع ترجماته، أو تسجيل مستخدم مع جهات اتصاله ومصادقته)، يتم تنسيقها حصراً عبر **ميزة (Feature)** تقود محرك التدفق التبادلي (`$this->flow(...)`) داخل معاملة قاعدة بيانات ذرية واحدة (Single Transaction).
4. **سلسلة التدفق والتحويل الإلزامية (The Mandatory Pipeline):**
   ```text
   HTTP Client / Panel
          │
          ▼
   [Route Definition] (routes/web.php or routes/api.php)
          │
          ▼
   [FormRequest] (Validates input format, translatable fields, #[ForAction])
          │
          ▼
   [Controller] (Thin Controller: converts request to Parcel, invokes Feature/Capability)
          │
          ▼
   [Parcel] (Strongly typed, immutable data envelope - No raw arrays)
          │
          ▼
   [Feature / Capability] (Encapsulates business logic, enforces policies via #[Authorize])
          │
          ▼
   [Repository] (Contracts\Repositories\...\RepositoryInterface -> Eloquent/DB)
          │
          ▼
   [Outcome] (Agnostic domain result envelope: Result Enum + Model/Collection + Errors)
          │
          ▼
   [Responder / Controller Helper] (page() or back(): converts Outcome to Inertia/JSON)
          │
          ▼
   Client Response (Vue / Inertia / JSON / Redirect)
   ```
5. **قاعدة البيانات المغلقة (Strict Repository Boundary):** 
   - **يُمنع منعاً باتاً ومطلقاً** استدعاء `DB::table(...)` أو استدعاء عمليات الحفظ والإنشاء والتعديل المباشرة من Eloquent (مثل `Model::create`, `Model::where`) من داخل الـ Features أو الـ Capabilities.
   - كافة الاستعلامات وتعديلات البيانات تتم حصراً عبر واجهة الـ Repository (`Contracts\Repositories\{Model}\{Model}RepositoryInterface`).

---

## 2. تشريح هيكل الأرتيفاكت الكامل (Exhaustive Anatomy of an Artifact)

استناداً إلى معمارية موديول `artifacts/i18n` المرجعي، يتكون أي أرتيفاكت في أوغاريت من الهيكل التالي:

```text
artifacts/{artifact_slug}/
├── art.php                               # المانيفست الرسمي لهوية وإصدار وقدرات ومزودات الأرتيفاكت
├── composer.json                         # تعريف الحزمة التابعة لمنظمة ugarit-artifacts
├── ARCHITECTURE.md                       # التوثيق المعماري الداخلي للموديول
├── SCHEMA.md                             # المخطط البياني لقواعد البيانات ومخطط الكيانات ERD
├── config/                               # ملفات الإعداد الخاصة بالموديول (تُدمج تلقائياً)
│   └── {artifact}.php
├── database/
│   ├── factories/                        # مصانع اختبار الموديلات (Model Factories)
│   ├── migrations/                       # ملفات ترحيل الجداول (Migrations)
│   └── seeders/                          # بذور البيانات الافتراضية المكتشفة تلقائياً
├── lang/                                 # قواميس الترجمة التابعة لـ {artifact}::
│   ├── ar/
│   └── en/
├── routes/                               # المسارات المحملة تلقائياً بواسطة النواة
│   ├── web.php
│   └── api.php
└── src/
    ├── Capabilities/                     # القدرات التنفيذية الذرية (مفرزة حسب الموديل)
    │   └── {Model}/
    │       ├── Index{Model}sCapability.php
    │       ├── Create{Model}Capability.php
    │       ├── Show{Model}Capability.php
    │       ├── Edit{Model}Capability.php
    │       ├── Save{Model}Capability.php
    │       ├── Destroy{Model}Capability.php
    │       └── Translation/              # قدرات الترجمة (في حال كان الموديل يدعم الترجمة)
    │           ├── Save{Model}TranslationCapability.php
    │           └── Destroy{Model}TranslationCapability.php
    ├── Contracts/
    │   └── Repositories/                 # واجهات وعقود المستودعات (تُربط بالكونتينر بالعرف)
    │       └── {Model}/
    │           ├── {Model}RepositoryInterface.php
    │           └── {Model}TranslationRepositoryInterface.php
    ├── Enums/                            # نتائج العمليات لتوليد التغذية الراجعة بالعرف
    │   └── {Model}/
    │       ├── Capabilities/
    │       │   ├── Index{Model}sResult.php
    │       │   ├── Save{Model}Result.php
    │       │   ├── Destroy{Model}Result.php
    │       │   └── Translation/
    │       └── Features/
    │           └── Save{Model}Result.php
    ├── Features/                         # منسقات التدفق المركبة للعمليات متعددة الخطوات
    │   └── {Model}/
    │       └── Save{Model}Feature.php
    ├── Http/
    │   ├── Controllers/                  # الكنترولرات الرفيعة (مفصولة إلى Capabilities و Features)
    │   │   └── {Model}/
    │   │       ├── Capabilities/
    │   │       │   ├── {Model}Controller.php
    │   │       │   └── {Model}TranslationController.php
    │   │       └── Features/
    │   │           └── {Model}Controller.php
    │   ├── Requests/                     # كلاسات التحقق FormRequest مع وسوم #[ForAction]
    │   │   └── {Model}/
    │   │       ├── Capabilities/
    │   │       │   ├── Store{Model}Request.php
    │   │       │   ├── Update{Model}Request.php
    │   │       │   ├── Destroy{Model}Request.php
    │   │       │   └── Translation/
    │   │       └── Features/
    │   │           ├── Store{Model}Request.php
    │   │           └── Update{Model}Request.php
    │   └── Resources/                    # موارد تحويل الموديلات إلى JSON / API
    │       └── {Model}/
    │           ├── {Model}Resource.php
    │           └── Translation/
    │               └── {Model}TranslationResource.php
    ├── Models/                           # موديلات Eloquent النظيفة
    │   ├── {Model}.php
    │   └── {Model}Translation.php        # (اختياري عند الحاجة لموديل ترجمة صريح)
    ├── Outcomes/                         # أغلفة نتائج العمليات الموحدة
    │   └── {Model}/
    │       └── {Model}Outcome.php
    ├── Parcels/                          # البارسلات (أغلفة البيانات الموجهة والمنمطة)
    │   └── {Model}/
    │       ├── Capabilities/
    │       │   ├── Index{Model}Parcel.php
    │       │   ├── Create{Model}Parcel.php
    │       │   ├── Show{Model}Parcel.php
    │       │   ├── Edit{Model}Parcel.php
    │       │   ├── Save{Model}Parcel.php
    │       │   ├── Destroy{Model}Parcel.php
    │       │   └── Translation/
    │       └── Features/
    │           └── Save{Model}Parcel.php
    ├── Policies/                         # سياسات الصلاحيات للقدرات (#[Authorize])
    │   └── {Model}/
    │       └── {Model}Policy.php
    ├── Providers/                        # مزود الخدمة الرئيسي للأرتيفاكت
    │   └── {Artifact}ServiceProvider.php
    ├── Repositories/                     # التطبيق الفعلي لمستودعات البيانات
    │   └── {Model}/
    │       ├── {Model}Repository.php
    │       └── {Model}TranslationRepository.php
    └── Rules/                            # قواعد التحقق المعقدة المخصصة للمجال
```

---

## 3. الموديلات وقواعد البيانات (Models & Database Architecture)

### 1. الموديل القياسي (Standard Model)
يرث من `Heritage\Database\Eloquent\Model`، يحدد الحقول القابلة للتعبئة `$fillable`، وأنواع التحويل `$casts`، وعلاقات Eloquent.

### 2. الموديل متعدد اللغات (Translatable Model)
* **دعم الترجمة الأصيل في النواة:** موديلات أوغاريت تدعم الترجمة ذاتياً في الكلاس الأساسي `Heritage\Database\Eloquent\Model` دون الحاجة لأي Trait خارجي.
* **الخصائص الإلزامية في الموديل متعدد اللغات:**
  ```php
  namespace Ugarit\Artifacts\I18n\Models;

  use Heritage\Database\Eloquent\Model;
  use Heritage\Database\Eloquent\SoftDeletes;

  class Language extends Model
  {
      use SoftDeletes;

      protected $fillable = [
          'code',
          'native_name',
          'font',
          'ltr',
          'active',
      ];

      /**
       * الحقول المترجمة المنقولة تلقائياً إلى جدول الترجمات
       */
      protected array $translatable = [
          'name',
      ];

      /**
       * تعيين الحقل البديل في الجدول الرئيسي عند غياب الترجمة
       */
      protected array $translatableFallback = [
          'name' => 'native_name',
      ];

      protected $casts = [
          'ltr' => 'boolean',
          'active' => 'boolean',
      ];
  }
  ```

### 3. مايجريشن الجداول متعددة اللغات (`Schema::createTranslatable`)
* عند إنشاء جدول يدعم الترجمة، يُستخدم حصراً المحرك المعماري `Schema::createTranslatable`:
  ```php
  use Heritage\Database\Migrations\Migration;
  use Heritage\Database\Schema\Blueprint;
  use Heritage\Support\Facades\Schema;

  return new class extends Migration
  {
      public function up(): void
      {
          Schema::createTranslatable('languages', function (Blueprint $table) {
              $table->id();
              $table->string('code', 10);
              $table->string('native_name', 100);
              $table->string('font', 100)->nullable();
              $table->boolean('ltr')->default(true);
              $table->boolean('active')->default(true);
              $table->softDeletes();
              $table->timestamps();

              // العمود المترجم: لا يتم إنشاؤه في الجدول الرئيسي إطلاقاً!
              // يقوم Schema Builder بنقله تلقائياً إلى جدول language_translations
              $table->string('name')->translatable();
          });
      }

      public function down(): void
      {
          Schema::dropIfExists('languages');
      }
  };
  ```
* **كيف يعمل `Schema::createTranslatable`؟**
  1. ينشئ الجدول الرئيسي `languages`.
  2. ينشئ تلقائياً الجدول التابع للترجمة `language_translations`.
  3. يضيف المفتاح الأجنبي `language_id` مع `onDelete('cascade')`.
  4. يضيف عمود اللغة `locale_id` (أو `locale` كود بحسب إعدادات النظام والمحلل المعتمد).
  5. يضع الحقول الموسومة بـ `->translatable()` داخل جدول الترجمات مع طوابعها الزمنية `timestamps()`.
  6. يفرض قيد التفرد المركب الفريد `unique(['language_id', 'locale_id'])`.

---

## 4. تشريح القدرات (Capabilities Deep Dive) وسلسلة الترابط

القدرة هي أصغر وحدة منطق تنفيذي في المنظومة. لكل موديل شريحة قدرات قياسية متكاملة (**Capabilities Slice**).

### القدرات الست القياسية لكل موديل (The 6 Canonical Capabilities):

| القدرة (Capability) | دورها ومسؤوليتها | المدخلات (Parcel) | النتيجة (Result Enum) | الصلاحية (Policy Ability) | الكنترولر المقابل |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Index{Model}sCapability`** | جلب قائمة السجلات مع التصفية والبحث والترقيم | `Index{Model}Parcel` | `Index{Model}sResult` | `viewAny` | `index()` عبر `$this->page(...)` |
| **`Create{Model}Capability`** | تجهيز بيانات نموذج الإنشاء للواجهة (القوائم المنسدلة، الخيارات) | `Create{Model}Parcel` (أو `null`) | - | `create` | `create()` عبر `$this->page(...)` |
| **`Show{Model}Capability`** | جلب سجل منفرد مع علاقاته وترجماته | `Show{Model}Parcel` | `Show{Model}Result` | `view` | `show()` عبر `$this->page(...)` |
| **`Edit{Model}Capability`** | تجهيز بيانات نموذج التعديل وسحب السجل | `Edit{Model}Parcel` | - | `update` | `edit()` عبر `$this->page(...)` |
| **`Save{Model}Capability`** | حفظ السجل في جدوله الأساسي (إنشاء جديد أو تعديل القائم) | `Save{Model}Parcel` | `Save{Model}Result` | `save` | `store()` و `update()` عبر `$this->back(...)` |
| **`Destroy{Model}Capability`** | حذف السجل (حذف ناعم أو نهائي عبر المستودع) | `Destroy{Model}Parcel` | `Destroy{Model}Result` | `delete` | `destroy()` عبر `$this->back(...)` |

### قدرات الترجمة التابعة (Translation Capabilities):
عندما يكون الموديل يدعم الترجمة، تُنشأ له قدرات ذرية في مجلد فرعي `Translation/`:
1. **`Save{Model}TranslationCapability`:** مسؤولة حصراً عن إنشاء أو تحديث صف الترجمة للغة معينة (`Save{Model}TranslationParcel`). وتخضع لصلاحية `translate`.
2. **`Destroy{Model}TranslationCapability`:** مسؤولة عن حذف ترجمة سجل للغة معينة (`Destroy{Model}TranslationParcel`).

### كيف تُكتب القدرة القياسية؟
```php
namespace Ugarit\Artifacts\I18n\Capabilities\Language;

use Heritage\Capabilities\Attributes\Authorize;
use Heritage\Capabilities\Capability;
use Heritage\Outcomes\Outcome;
use Throwable;
use Ugarit\Artifacts\I18n\Contracts\Repositories\Language\LanguageRepositoryInterface;
use Ugarit\Artifacts\I18n\Enums\Language\Capabilities\SaveLanguageResult;
use Ugarit\Artifacts\I18n\Models\Language;
use Ugarit\Artifacts\I18n\Outcomes\Language\LanguageOutcome;
use Ugarit\Artifacts\I18n\Parcels\Language\Capabilities\SaveLanguageParcel;

/**
 * Creates a Language, or updates the attached one.
 */
#[Authorize('save', Language::class)]
class SaveLanguageCapability extends Capability
{
    public function __construct(protected LanguageRepositoryInterface $languages)
    {
    }

    protected function perform(SaveLanguageParcel $data): Outcome
    {
        return LanguageOutcome::fromResult(SaveLanguageResult::SUCCESS, $this->languages->save($data));
    }

    protected function failed(Throwable $e): Outcome
    {
        return LanguageOutcome::fromResult(SaveLanguageResult::FAILED);
    }
}
```

---

## 5. الميزات ومحرك التدفق التبادلي (Features & Flow Engine)

### ما هي الميزة (Feature) ومتى تُستخدم؟
* **الميزة ليست بديلاً عن القدرة، بل هي منسق أعلى.**
* تُستخدم الميزة حصراً عندما تتطلب العملية الواحدة **تنسيق عدة قدرات معاً** تحت معاملة ذرية موحدة (`Database Transaction`).
* **أشهر مثال:** `SaveLanguageFeature` أو `SaveLocaleFeature`:
  1. حفظ السجل الأساسي عبر `SaveLanguageCapability`.
  2. الدوران على مصفوفة الترجمات (`each('translations')`) واستدعاء `SaveLanguageTranslationCapability` لكل لغة (أو حذف الترجمة إذا أُرسلت كـ `null`).
  3. إعادة تحميل السجل مع ترجماته عبر `ShowLanguageCapability`.
  4. إنهاء التدفق بإرجاع `LanguageOutcome`.

### كود الميزة النموذجي المعتمد (The Gold Standard Flow Pattern):
```php
namespace Ugarit\Artifacts\I18n\Features\Language;

use Heritage\Capabilities\Attributes\Authorize;
use Heritage\Features\Feature;
use Heritage\Features\Flow\Call;
use Heritage\Features\Flow\FlowState;
use Heritage\Outcomes\Outcome;
use Heritage\Translation\Locales;
use Ugarit\Artifacts\I18n\Capabilities\Language\SaveLanguageCapability;
use Ugarit\Artifacts\I18n\Capabilities\Language\ShowLanguageCapability;
use Ugarit\Artifacts\I18n\Capabilities\Language\Translation\DestroyLanguageTranslationCapability;
use Ugarit\Artifacts\I18n\Capabilities\Language\Translation\SaveLanguageTranslationCapability;
use Ugarit\Artifacts\I18n\Enums\Language\Features\SaveLanguageResult;
use Ugarit\Artifacts\I18n\Models\Language;
use Ugarit\Artifacts\I18n\Outcomes\Language\LanguageOutcome;
use Ugarit\Artifacts\I18n\Parcels\Language\Capabilities\SaveLanguageParcel as SaveLanguageCapabilityParcel;
use Ugarit\Artifacts\I18n\Parcels\Language\Capabilities\ShowLanguageParcel;
use Ugarit\Artifacts\I18n\Parcels\Language\Capabilities\Translation\DestroyLanguageTranslationParcel;
use Ugarit\Artifacts\I18n\Parcels\Language\Capabilities\Translation\SaveLanguageTranslationParcel;
use Ugarit\Artifacts\I18n\Parcels\Language\Features\SaveLanguageParcel as SaveLanguageFeatureParcel;

#[Authorize('save', Language::class)]
class SaveLanguageFeature extends Feature
{
    protected function perform(SaveLanguageFeatureParcel $data): Outcome
    {
        return $this->flow(LanguageOutcome::class, SaveLanguageResult::FAILED)
            // الخطوة 1: حفظ بيانات الموديل في جدوله الأساسي
            ->step('language', SaveLanguageCapability::class, SaveLanguageCapabilityParcel::fromParcel($data),
                failWith: SaveLanguageResult::FAILED_MODEL_SAVE)

            // الخطوة 2: الدوران على ترجمات اللغات وتنفيذ قدرة الترجمة المناسبة لكل لغة
            ->each('translations', $data->translations ?? [],
                fn (?array $attributes, string $locale, FlowState $state) => $this->translationCall($state->language->id, $locale, $attributes),
                errorKey: 'translations.{key}',
                context: fn (FlowState $state, string $locale) => [
                    'entity' => $state->language->getRouteKey(),
                    'locale' => Locales::resolver()->label($locale),
                ])

            // الخطوة 3: إعادة تحميل الموديل المحدث مع كامل علاقاته
            ->step('languageWithTranslations', ShowLanguageCapability::class,
                fn (FlowState $state) => new ShowLanguageParcel(id: $state->language->id))

            // الخطوة 4: إنهاء التدفق وتغليف النتيجة
            ->finish(fn (FlowState $state) => LanguageOutcome::fromResult(
                empty($data->translations) ? SaveLanguageResult::SUCCESS_NO_TRANSLATION : SaveLanguageResult::SUCCESS,
                $state->languageWithTranslations
            ));
    }

    protected function translationCall(int $languageId, string $locale, ?array $attributes): Call
    {
        if ($attributes === null) {
            return Call::to(DestroyLanguageTranslationCapability::class, new DestroyLanguageTranslationParcel(language_id: $languageId, locale: $locale))
                ->failWith(SaveLanguageResult::FAILED_TRANSLATION_DESTROY);
        }

        return Call::to(SaveLanguageTranslationCapability::class, SaveLanguageTranslationParcel::fromArray([...$attributes, 'language_id' => $languageId, 'locale' => $locale]))
            ->failWith(SaveLanguageResult::FAILED_TRANSLATION_SAVE);
    }
}
```

### قواعد التدفق الصارمة:
1. أي فشل في أي خطوة يؤدي تلقائياً إلى ارتداد المعاملة بالكامل (`Transaction Rollback`)، وتسجيل الخطأ، وإرجاع الـ Outcome بنتيجة الفشل المحددة في `failWith`.
2. لا تحتوي الـ Feature على أي دالة `failed()` لأن محرك الـ Flow يتولى إدارة الإخفاق تلقائياً.
3. لا تحتوي الـ Feature على أي كود إجرائي، ولا تحقن مستودعات مباشرة، بل تفوض كل سطر إلى Capability متخصصة.

---

## 6. طبقة النقل والتحقق (HTTP Layer & FormRequests)

### 1. موقع ووسوم كلاسات الـ `FormRequest`
كل عملية لها كلاس `FormRequest` مستقل يرث من `Heritage\Foundation\Http\FormRequest`.
يُحظر تماماً كتابة `Validator::make` داخل الـ Controllers أو الـ Features أو الـ Capabilities.

```php
namespace Ugarit\Artifacts\I18n\Http\Requests\Language\Features;

use Heritage\Foundation\Http\Attributes\ForAction;
use Heritage\Foundation\Http\FormRequest;
use Ugarit\Artifacts\I18n\Features\Language\SaveLanguageFeature;

/**
 * Validates payload for StoreLanguageRequest.
 */
#[ForAction(SaveLanguageFeature::class)]
class StoreLanguageRequest extends FormRequest
{
    /**
     * الحقول المترجمة التي يقوم FormRequest بتطبيعها وتوزيعها تلقائياً
     */
    protected array $translatable = ['name'];

    public function rules(): array
    {
        return [
            'code' => ['required', 'string', 'max:10', 'unique:languages,code'],
            'native_name' => ['required', 'string', 'max:100'],
            'font' => ['nullable', 'string', 'max:100'],
            'ltr' => ['required', 'boolean'],
            'active' => ['required', 'boolean'],
            'name' => ['required', 'string', 'max:255'],
        ];
    }
}
```

### 2. الكنترولرات الرفيعة (Thin Controllers)
الكنترولر في أوغاريت لا يحتوي على منطق أعمال إطلاقاً. مهمته تنحصر في:
1. استقبال الـ `FormRequest` الموثوق.
2. تحويل البيانات إلى `Parcel`.
3. استدعاء دوال المساعدة المدمجة في `Heritage\Routing\Controller`:
   - **`$this->page(...)`**: لعرض الصفحات والقوائم عبر Inertia/Blade.
   - **`$this->back(...)`**: لعمليات الحفظ والتعديل والحذف مع إرجاع التغذية الراجعة المناسبة.

```php
namespace Ugarit\Artifacts\I18n\Http\Controllers\Language\Features;

use Heritage\Routing\Controller;
use Ugarit\Artifacts\I18n\Features\Language\SaveLanguageFeature;
use Ugarit\Artifacts\I18n\Http\Requests\Language\Features\StoreLanguageRequest;
use Ugarit\Artifacts\I18n\Http\Requests\Language\Features\UpdateLanguageRequest;
use Ugarit\Artifacts\I18n\Http\Resources\Language\LanguageResource;
use Ugarit\Artifacts\I18n\Models\Language;
use Ugarit\Artifacts\I18n\Parcels\Language\Features\SaveLanguageParcel;

class LanguageController extends Controller
{
    public function store(StoreLanguageRequest $request)
    {
        return $this->back(SaveLanguageFeature::class, SaveLanguageParcel::fromArray($request->validated()), LanguageResource::class);
    }

    public function update(UpdateLanguageRequest $request, Language $language)
    {
        return $this->back(SaveLanguageFeature::class, SaveLanguageParcel::fromArray($request->validated())->setModel($language), LanguageResource::class);
    }
}
```

---

## 7. دليل أوامر `scribe` لتوليد المنظومة بالكامل (The Scribe CLI Manual)

إطار أوغاريت مزود بنظام هندسي متكامل للتوليد التلقائي عبر أداة `scribe`، بحيث تُنشأ كافة ملفات المعمارية مترابطة ومحقونة تلقائياً دون كتابة يدوية معرضة للخطأ.

### 1. توليد أرتيفاكت جديد بالكامل (`make:artifact`):
```bash
php scribe make:artifact {artifact_slug} --description="{Human Description}" --panel
```
* **ماذا ينشئ هذا الأمر؟**
  - ينشئ المجلد `artifacts/{artifact_slug}/`.
  - ينشئ مانيفست الموديول `art.php` معرّفاً الإصدار والقدرات والمزودات.
  - ينشئ `composer.json` معزولاً.
  - ينشئ مزود الخدمة `src/Providers/{Artifact}ServiceProvider.php`.
  - ينشئ كافة المجلدات الفرعية المعمارية.
  - ينشئ قدرة الملخص `ShowArtifactCapability` مع كنترولر ومسار الاستعراض `{artifact}.artifact.show`.
  - مع خيار `--panel`: يبني لوحة التحكم على الواجهة الأمامية ويدرج الأرتيفاكت في القائمة الجانبية للتطبيق (`sidebar`).

---

### 2. توليد موديل متكامل بكامل شريحته المعمارية بضغطة زر واحدة (`make:model --all`):
**هذا هو الأمر الأقوى والأشمل في المنظومة:**
```bash
php scribe make:model {Model} --artifact={artifact_slug} --all --fields="category_id:foreignId,sku:string:unique,name:string:translatable,description:text:translatable,price:decimal,active:boolean"
```
* **ماذا يولد هذا الأمر دفعة واحدة وبشكل مترابط 100%؟**
  1. **الموديل (`src/Models/{Model}.php`):** محقوناً بكافة الـ `$fillable`, والـ `$casts`, والـ `$translatable` للحقول المترجمة.
  2. **المايجريشن (`database/migrations/...`):** باستخدام `Schema::createTranslatable` التلقائي، منشئاً الجدول الرئيسي وجدول الترجمات والقيود الأجنبية.
  3. **المصنع والسييدر (`database/factories/` و `database/seeders/`):** جاهزة لتوليد البيانات الاختبارية.
  4. **شريحة القدرات الكاملة (`make:capabilities`):**
     - عقد المستودع والتنفيذ (`Contracts/Repositories/{Model}RepositoryInterface` و `Repositories/{Model}Repository`).
     - سياسة الصلاحيات (`Policies/{Model}Policy`).
     - نتائج العمليات الست (`Enums/{Model}/Capabilities/*Result.php`).
     - بارسلات العمليات الست (`Parcels/{Model}/Capabilities/*Parcel.php`).
     - غلاف النتيجة الموحد (`Outcomes/{Model}/{Model}Outcome.php`).
     - القدرات التنفيذية الست (`Index`, `Create`, `Show`, `Edit`, `Save`, `Destroy`).
     - طلبات التحقق للقدرات (`Store{Model}Request`, `Update{Model}Request`, `Destroy{Model}Request`).
     - مورد الـ API والـ JSON (`Http/Resources/{Model}Resource.php`).
     - كنترولر القدرات (`Http/Controllers/{Model}/Capabilities/{Model}Controller.php`).
     - ملف قاموس الترجمة للنتائج (`lang/en/{model}.php`).
  5. **إذا كان الموديل يدعم الترجمة (`translatable`):**
     - ينشئ طلبات التحقق للميزات (`Http/Requests/{Model}/Features/Store{Model}Request`).
     - ينشئ مستودع الترجمة (`{Model}TranslationRepositoryInterface` و `{Model}TranslationRepository`).
     - ينشئ قدرات الترجمة (`Save{Model}TranslationCapability`, `Destroy{Model}TranslationCapability`).
     - ينشئ بارسلات ونتائج وكنترولر الترجمة.
     - ينشئ ميزة التدفق الشاملة **`Save{Model}Feature`** محقونة بمحرك التدفق ذو الـ 4 خطوات.
     - ينشئ كنترولر الميزات (`Http/Controllers/{Model}/Features/{Model}Controller.php`).

---

### 3. توليد واجهات المستخدم ولوحة التحكم (`make:pages` و `make:panel`):
```bash
# توليد صفحات CRUD والمكونات وعناصر التنقل لموديل معين على واجهة Vue / Inertia:
php scribe make:pages {Model} --artifact={artifact_slug} --icon=BookOpen

# توليد أو تحديث لوحة التحكم للأرتيفاكت بالكامل مع كافة موديلاته:
php scribe make:panel {artifact_slug} --all
```
* **المخرجات:**
  - ينشئ صفحات Inertia/Vue (`Index.vue`, `Create.vue`, `Edit.vue`, `Show.vue`).
  - ينشئ تبويب الترجمات المتعددة اللغات للموديل.
  - يربط الموديل تلقائياً في شريط التنقل الفرعي للأرتيفاكت.

---

### 4. الأوامر المعمارية الذرية (Granular Scribe Commands):

عند الحاجة لتوليد مكون منفرد داخل أرتيفاكت:
* **توليد قدرة منفردة:**
  ```bash
  php scribe make:capability Auth/VerifyUserPasswordCapability --artifact=authentication --parcel=VerifyPasswordParcel --repository=UserRepositoryInterface --result=VerifyPasswordResult
  ```
* **توليد ميزة تدفق منفردة:**
  ```bash
  php scribe make:feature Auth/RegisterFeature --artifact=authentication --parcel=RegisterParcel
  ```
* **توليد بارسل منمط:**
  ```bash
  php scribe make:parcel Auth/SaveUserPasswordParcel --artifact=authentication
  ```
* **توليد كلاس تحقق FormRequest:**
  ```bash
  php scribe make:request Auth/RegisterRequest --artifact=authentication --feature --action="Features/Auth/RegisterFeature"
  ```
* **توليد نتيجة Enum بنظام التغذية الراجعة التلقائي:**
  ```bash
  php scribe make:result Auth/RegisterResult --artifact=authentication --feedback=registered
  ```
* **توليد مستودع وعقد:**
  ```bash
  php scribe make:repository User --artifact=identity
  ```

---

## 8. الربط التطبيقي مع موديول المصادقة (`artifacts/authentication`)

بتطبيق هذا الدستور المعماري الصارم على المعضلة التي طرحها قائد الرؤية:
```php
public function create(array $input): User
```
يتضح الخلل الجوهري والحل المعماري المعتمد كالتالي:

### الخلل المعماري السابق:
1. **الـ Feature أصبحت هجينة ومخالفة للميثاق:** كلاس `RegisterFeature` كان يطبق عقد خارجي `CreatesNewUsers`، ويستقبل مصفوفة خام `array $input`، ويقوم بعملية `Validator::make` إجرائية، ويُرجع موديل `User` مباشرة خارج غلاف `Outcome`.
2. **غياب كلاس الـ `FormRequest`:** تم إقحام قواعد التحقق يدوياً بدلاً من وضعها في `RegisterRequest` مخصص موسوم بـ `#[ForAction(RegisterFeature::class)]`.

### الهيكلة المعمارية المعتمدة والتصحيح الصارم:
1. **التحقق (FormRequest):**
   - إنشاء `Ugarit\Artifacts\Authentication\Http\Requests\Auth\RegisterRequest`.
   - يحتوي على كافة قواعد التحقق وتفرد جهة الاتصال وشروط كلمة المرور.
2. **القدرة التنفيذية للتجسير مع الحزم الخارجية (Capability Adapter):**
   - إنشاء قدرة مخصصة: **`CreateNewUserCapability`** تابعة لـ `Capabilities/Auth/`.
   - تطبق عقد `Ugarit\Fortify\Contracts\CreatesNewUsers`.
   - تستخدم قواعد `RegisterRequest`.
   - تبني الـ `RegisterParcel` وتتحقق من تفرد اسم المستخدم.
   - تستدعي الميزة النواة `$this->registerFeature->handle($parcel)`.
   - تفك غلاف الـ `AuthOutcome` وتُرجع كائن الـ `User` لحزمة Fortify.
3. **تطهير الميزة (`RegisterFeature`):**
   - تجريدها تماماً من أي عقد خارجي ومن أي دوال إجرائية.
   - تصبح Feature معمارية نقية 100% تقود التدفق ذو الـ 10 خطوات عبر `$this->flow(...)` حصراً:
     `RegisterParcel In ➔ 10-Step Flow Pipeline ➔ AuthOutcome Out`.
4. **تحديث مزود الخدمة (`FortifyServiceProvider`):**
   - توجيه الربط إلى القدرة الجديدة:
     ```php
     Fortify::createUsersUsing(CreateNewUserCapability::class);
     ```

---

## 9. ميثاق التعليقات والتوثيق البرمجي الإلزامي
* **اللغة الإنجليزية حصراً:** كافة التعليقات والشروحات والـ DocBlocks داخل الأكواد البرمجية باللغة الإنجليزية حصراً.
* **الشمولية والعمق:** يُمنع كتابة أو توليد أي كلاس أو دالة أو خاصية دون DocBlock مفصل يشرح دور المعاملات والقيم المرجعة والاستثناءات والهدف المعماري منها.

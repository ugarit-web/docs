# وثيقة وخطة عمل: الفصل المعماري الكامل بين التدويل (i18n) والتوطين (l10n) ومنظومة العولمة (Globalization) في بيئة أوغاريت

> **حالة الوثيقة:** خطة معمارية معتمدة للتنفيذ  
> **التاريخ:** 2026-11-03  
> **البيئة المستهدفة:** `j:\ugarit\lab\vue`  
> **المشروع المرجعي:** إطار أوغاريت (Ugarit Ecosystem)  
> **قائد الرؤية:** معاذ أبو عودة (Muath R Abu Ouda)

---

## 1. الخلفية والرؤية الهندسية (Architectural Vision)

في هندسة البرمجيات العالمية، يُعد الخلط بين مفهومي **التدويل (Internationalization - i18n)** و**التوطين (Localization - l10n)** خللاً معمارياً يُصعّب فصل الاهتمامات (Separation of Concerns). 

من هذا المنطلق، تتبنى منظومة أوغاريت فصلاً بنيوياً صارماً عبر أرتيفاكتين منفصلين تماماً تحت مظلة مجموعة موحدة تُدعى **العولمة (Globalization)**:

```
                            ┌──────────────────────────────────────────────┐
                            │      Globalization Group (مجموعة العولمة)    │
                            └──────────────────────┬───────────────────────┘
                                                   │
                ┌──────────────────────────────────┼──────────────────────────────────┐
                ▼                                  ▼                                  ▼
   ┌─────────────────────────┐        ┌─────────────────────────┐        ┌─────────────────────────┐
   │     artifacts/i18n      │        │     artifacts/l10n      │        │   artifacts/geography   │
   ├─────────────────────────┤        ├─────────────────────────┤        ├─────────────────────────┤
   │ • اللغات الأساسية       │        │ • اللكنات والمحليات     │        │ • الدول والرموز         │
   │ • أكواد ISO-639         │        │ • الربط بالدول واللغات  │        │ • المحافظات والولايات   │
   │ • اتجاهات النص (RTL/LTR)│        │ • مخصصات ملفات الترجمة  │        │ • المدن والبلديات       │
   │ • محرك الترجمة Eloquent │        │ • DatabaseLocaleResolver│        │ • المناطق والإحداثيات   │
   │ • قواميس المصطلحات      │        │ • إعدادات لكنة التطبيق  │        │ • العناوين الجغرافية    │
   └────────────┬────────────┘        └────────────▲────────────┘        └────────────┬────────────┘
                │                                  │                                  │
                └──────────────────────────────────┴──────────────────────────────────┘
```

---

## 2. جدول الفروق المعمارية وحدود المسؤولية (Domain Boundaries)

| المعيار | التدويل (`artifacts/i18n`) | التوطين (`artifacts/l10n`) | الجغرافيا (`artifacts/geography`) |
| :--- | :--- | :--- | :--- |
| **طبيعة النطاق** | لغوي بحت (Linguistic) | إقليمي وتطبيقي (Regional & Operational) | مكاني وجيوسياسي (Spatial & Geopolitical) |
| **الجداول والكيانات** | `languages` | `locales` | `countries`, `governorates`, `cities`, `districts`, `locations` |
| **الاعتماديات** | مستقل تماماً بدون أي متطلبات | يعتمد على `i18n` (للغة) وعلى `geography` (للدولة) | مستقل تماماً (يعتمد فقط على ترجمات i18n) |
| **محرك حل اللكنة** | مجرد عقود وواجهات ترجمة | `DatabaseLocaleResolver` + `LocaleHelper` | لا علاقة له بحل اللغات |
| **إدارة الملفات** | قواميس اللغات الأساسية | ملفات التخصيص للمستخدم واللوحة (`lang/overrides`) | لا علاقة له |
| **تغيير إعدادات المستخدم** | غير مسؤول | `settings/locale` + `SetLocaleCapability` | لا علاقة له |
| **المسار في اللوحة** | `/panel/artifact/i18n` | `/panel/artifact/l10n` | `/panel/artifact/geography` |

---

## 3. القرارات المعمارية المعتمدة (Approved Architectural Decisions)

1. **واجهة لوحة التحكم ومجموعة التنقل:**
   - تجميع الأرتيفاكتس الثلاثة (`geography`, `i18n`, `l10n`) في القائمة الجانبية للوحة التحكم ضمن مجموعة موحدة رفيعة المستوى باسم **"Globalization" (العولمة)**.
   - تظهر العناصر داخل المجموعة كالتالي:
     1. **Geography** (الجغرافيا): `/panel/artifact/geography`
     2. **Internationalization** (التدويل واللغات): `/panel/artifact/i18n`
     3. **Localization** (التوطين والمحليات): `/panel/artifact/l10n`
2. **محرك حل اللكنة وملفات الترجمة:**
   - نقل `DatabaseLocaleResolver` و `LocaleHelper` و `LanguageFile` إلى `artifacts/l10n` لأن منطق تخزين الترجمات مرتبط مباشرة بـ `locale_id` في جدول `locales`، وربط خدمة `LocaleResolver::class` في حاوية الخدمات تتم عبر `L10nServiceProvider`.

---

## 4. مراحل التنفيذ التفصيلية (Step-by-Step Execution Plan)

### المرحلة 1: توليد هيكل أرتيفاكت التوطين عبر سطر أوامر `scribe` (Scribe-First Generation)
- **الأمر الإلزامي:**
  ```bash
  php scribe make:artifact l10n --description="Regional localization, locale resolution, language file management, and regional formatting overrides"
  ```
- يضمن هذا الأمر إنشاء:
  - ملف المانيفست `artifacts/l10n/art.php`.
  - ملف الحزمة `artifacts/l10n/composer.json`.
  - مزود الخدمة الأساسي `artifacts/l10n/src/Providers/L10nServiceProvider.php`.
  - الهيكل المعتمد للمجلدات (`Capabilities`, `Features`, `Http`, `Models`, `Repositories`, `Outcomes`, `Parcels`, إلخ).

---

### المرحلة 2: ترحيل قاعدة البيانات والميجريشنز والسييدرز (Database Migrations & Seeders)

1. **نقل ملفات الميجريشن:**
   - نقل `2026_02_20_150334_create_locales_table.php` من `artifacts/i18n/database/migrations/` إلى `artifacts/l10n/database/migrations/`.
   - نقل `2026_02_27_237002_add_unique_indexes_to_locales_table.php` من `artifacts/i18n/database/migrations/` إلى `artifacts/l10n/database/migrations/`.
   - إبقاء `create_languages_table.php` حصراً في `artifacts/i18n/database/migrations/`.
2. **نقل وتوليد السييدرز:**
   - نقل `artifacts/i18n/database/seeders/LocaleSeeder.php` إلى `artifacts/l10n/database/seeders/LocaleSeeder.php` مع تحديث الـ namespace إلى `Ugarit\Artifacts\L10n\Database\Seeders`.
   - إنشاء السييدر الرئيسي `L10nDatabaseSeeder.php` في `artifacts/l10n/database/seeders/`.
   - تنظيف `I18nDatabaseSeeder.php` ليشغّل فقط `LanguageSeeder`.

---

### المرحلة 3: ترحيل كلاسات الباك إند والنواة (Backend Domain Slicing)

1. **النماذج (Models):**
   - نقل `Locale.php` إلى `artifacts/l10n/src/Models/Locale.php` تحت مساحة الأسماء `Ugarit\Artifacts\L10n\Models`.
   - تحديث علاقة `Locale` باللغة لتشير إلى `\Ugarit\Artifacts\I18n\Models\Language::class`.
   - إبقاء `Language.php` في `artifacts/i18n/src/Models/Language.php`، وتحديث علاقة `hasMany(locales)` لتشير إلى `\Ugarit\Artifacts\L10n\Models\Locale::class`.
2. **مستودعات البيانات وعقودها (Repositories & Contracts):**
   - نقل مجلد `artifacts/i18n/src/Repositories/Locale/` إلى `artifacts/l10n/src/Repositories/Locale/`.
   - نقل مجلد `artifacts/i18n/src/Repositories/LanguageFile/` إلى `artifacts/l10n/src/Repositories/LanguageFile/`.
   - نقل عقود `LocaleRepositoryInterface` و `LanguageFileRepositoryInterface` إلى `artifacts/l10n/src/Contracts/Repositories/`.
3. **محرك ومساعدات اللكنة (Localization Engine & Helpers):**
   - نقل `DatabaseLocaleResolver.php`، `LanguageFile.php`، `Placeholders.php` إلى `artifacts/l10n/src/Localization/`.
   - نقل `LocaleHelper.php` إلى `artifacts/l10n/src/Helpers/LocaleHelper.php`.
4. **القدرات والميزات (Capabilities & Features):**
   - نقل كافة قدرات اللكنة من `artifacts/i18n/src/Capabilities/Locale/` إلى `artifacts/l10n/src/Capabilities/Locale/`.
   - نقل قدرات الإعدادات من `artifacts/i18n/src/Capabilities/Settings/` (`SetLocaleCapability.php`, `EditLocaleSettingCapability.php`) إلى `artifacts/l10n/src/Capabilities/Settings/`.
   - نقل ميزات اللكنة من `artifacts/i18n/src/Features/Locale/` (`SaveLocaleFeature.php`, `SaveLanguageFileFeature.php`) إلى `artifacts/l10n/src/Features/Locale/`.
5. **المتحكمات والطلبات والنتائج (Controllers, Requests, Outcomes, Rules, Signals):**
   - نقل متحكمات اللكنة وملفات اللغة من `artifacts/i18n/src/Http/Controllers/Locale/` إلى `artifacts/l10n/src/Http/Controllers/Locale/`.
   - نقل متحكم الإعدادات `Settings/LocaleController.php` إلى `artifacts/l10n/src/Http/Controllers/Settings/LocaleController.php`.
   - نقل طلبات الـ HTTP من `artifacts/i18n/src/Http/Requests/Locale/` إلى `artifacts/l10n/src/Http/Requests/Locale/`.
   - نقل `LocaleOutcome.php`، `LocaleCodeExists.php`، `LocaleChangedSignal.php`، و `HasLocale.php` إلى `artifacts/l10n`.

---

### المرحلة 4: مزودات الخدمة، الإعدادات، والمسارات (Providers, Config & Routes)

1. **مزود الخدمة `L10nServiceProvider`:**
   - دمج إعدادات `config/l10n.php`.
   - تسجيل `LocaleResolver::class => DatabaseLocaleResolver::class` في حاوية الخدمات.
   - تسجيل استبدالات ملفات الترجمة `registerLanguageFileOverrides()`.
   - مزامنة اللكنة الافتراضية `syncDefaultLocale()`.
   - ربط أحداث تفريغ كاش `DatabaseLocaleResolver::flush()` مع موديلات `Locale` و `Language`.
2. **تنظيف مزود الخدمة `I18nServiceProvider`:**
   - إزالة مسارات اللكنات وملفات اللغة وحل اللكنة منه.
   - الاقتصار على تسجيل وإدارة اللغات المعرفة وقواميسها.
3. **تسجيل مزود الخدمة ومسارات Composer:**
   - إضافة `Ugarit\Artifacts\L10n\Providers\L10nServiceProvider::class` في `bootstrap/providers.php` و `config/artifacts.php`.
   - إضافة مساحة أسماء `"Ugarit\\Artifacts\\L10n\\": "artifacts/l10n/src/"` في `composer.json`.
4. **مسارات الويب:**
   - إنشاء `artifacts/l10n/routes/web.php` يحتوي على:
     - مسارات الإعدادات: `settings/locale` (GET & POST).
     - مسارات اللوحة: `prefix('panel/artifact/l10n')` لكافة موارد `locale` و `language-file`.
   - تنظيف `artifacts/i18n/routes/web.php` ليحتوي حصراً على موارد `language` و `language-translation`.

---

### المرحلة 5: فرز مكونات وشاشات الفرونت إند (Frontend Slicing)

1. **المكونات والأنواع النقية في `resources/js/artifacts/`:**
   - إنشاء `resources/js/artifacts/l10n/`.
   - نقل `resources/js/artifacts/i18n/partials/locale/` إلى `resources/js/artifacts/l10n/partials/locale/`.
   - نقل `resources/js/artifacts/i18n/types/locale/` و `locale.d.ts` إلى `resources/js/artifacts/l10n/types/locale/`.
   - نقل `useLocale.ts` و `useLanguageSwitcher.ts` إلى `resources/js/artifacts/l10n/composables/`.
   - إنشاء `resources/js/artifacts/l10n/navigation.ts` لتعريف عناصر شريط التنقل الجانبي لـ `l10n`.
2. **صفحات لوحة التحكم في `resources/js/apps/panel/pages/`:**
   - نقل `resources/js/apps/panel/pages/i18n/locale/` إلى `resources/js/apps/panel/pages/l10n/locale/`.
   - نقل `resources/js/apps/panel/pages/i18n/settings/locale/` إلى `resources/js/apps/panel/pages/l10n/settings/locale/`.
   - إنشاء صفحة ملخص الأرتيفاكت `resources/js/apps/panel/pages/l10n/artifact/Show.vue`.
3. **تخطيطات لوحة التحكم في `resources/js/apps/panel/layouts/artifacts/`:**
   - إنشاء `resources/js/apps/panel/layouts/artifacts/l10n/`.
   - نقل `LocaleLayout.vue` إلى `layouts/artifacts/l10n/LocaleLayout.vue`.
   - إنشاء `L10nLayout.vue` و `index.ts`.
4. **مجموعة التنقل الموحدة (Globalization Nav Group):**
   - تعديل `resources/js/apps/panel/composables/usePanelModuleNav.ts`:
   - تعريف المجموعة `globalization` التي تجمع:
     - **Geography** (`/panel/artifact/geography`)
     - **Internationalization** (`/panel/artifact/i18n`)
     - **Localization** (`/panel/artifact/l10n`)
   - تحديث مفاتيح الترجمة في `lang/ar.json` و `lang/en.json` لدعم المجموعة `navigation.groups.globalization`.

---

### المرحلة 6: توليد مسارات Wayfinder وتحديث الاختبارات (Wayfinder, Tests & Quality Assurance)

1. **توليد المسارات:**
   ```bash
   php scribe wayfinder:generate
   ```
2. **تحديث مراجع الكود والاختبارات:**
   - تحديث كلاس `tests/TestCase.php` لاستخدام `Ugarit\Artifacts\L10n\Models\Locale`.
   - تحديث `tests/Feature/TranslationsContractTest.php` لمطابقة مساحات الأسماء الجديدة.
   - مراجعة أي استخدام قديم لـ `Ugarit\Artifacts\I18n\Models\Locale` واستبداله بالجديد.
3. **التشغيل والتحقق الكامل:**
   - تشغيل كافة اختبارات Pest:
     ```bash
     vendor/bin/pest
     ```
   - تشغيل فحص البناء النهائي للفرونت إند:
     ```bash
     npm run build
     ```

---

## 5. مصفوفة الأمان وعدم كسر التوافقية (Backward Compatibility Matrix)

لضمان عدم توقف أي كود قديم أو استدعاءات سابقة:
1. سيتم وضع كلاسات واجهة توافقية (Aliases / Deprecation Bridges) لـ `DatabaseLocaleResolver` و `Locale` داخل `Ugarit\Artifacts\I18n` مع التوجيه المباشر إلى كلاسات `Ugarit\Artifacts\L10n`.
2. إعدادات `config('locale.*')` و `config('i18n.*')` ستستمر في العمل بتناغم تام مع إضافة دعم `config('l10n.*')`.
3. ستظل قاعدة بيانات الجداول الأصلية (`languages`, `locales`) كما هي دون أي تغيير في أسماء الحقول أو العلاقات لضمان سلامة البيانات بنسبة 100%.

# پلن نهایی: مارکت‌پلیس عمومی و چرخهٔ کامل اپ‌های asoos

نسخه: 2026-12-30 · وضعیت: **فقط پلن؛ هنوز به ایجنت داده نشده** (بعد از پایان بازنویسی Zenith در asoos شروع می‌شود).

## ۰. هدف
چرخهٔ کامل و واقعی: **ساخت ← بسته‌بندی ← attestation ← انتشار در Release سازنده ← PR به مارکت ← چک خودکار ← بررسی ← فهرست شدن ← جست‌وجو در asoos ← دانلود ← اعتبارسنجی ← تأیید مجوز ← نصب ← اجرا در sandbox ← به‌روزرسانی/rollback ← حذف ← withdraw/kill-switch.**

مارکت اصلی عمومی است و روی GitHub. منبع محلی asoos فقط برای تست قبل از انتشار و اپ‌های خصوصی است.

## ۱. اجزا و محل هر کدام
| جزء | محل |
|---|---|
| کاتالوگ، schema، سیاست، CI چک، ساخت و امضای catalog، Pages | `legionir/asoos-marketplace` (همین مخزن) |
| GitHub Action ساخت بسته | `legionir/asoos-marketplace/action` (composite action، مصرف: `uses: legionir/asoos-marketplace/action@v1`) |
| قالب اپ و `aso create-app` | `~/asoos/template/app` و `packages/cli` |
| فرمت بسته، validator، packer | `packages/app-contracts` + پکیج جدید `packages/app-packaging` |
| SDK اپ و bridge | پکیج جدید `packages/app-sdk` (روی Zenith) |
| کلاینت مارکت، نصب، runtime | `packages/ecosystem`، `packages/services` (PackageManager)، `packages/apps` |
| صفحات | `apps/desktop-zenith` |

## ۲. فرمت بسته `.asopkg`
- zip با ترتیب قطعی فایل‌ها و timestamp ثابت (reproducible).
- `aso-app.json` در ریشه: همان `AppManifest` فعلی (`id`، `name`، `version`، `description`، `runtime`، `entry`، `permissions`، `trust`، `author`، `icon`) به‌علاوهٔ `kind` (app|widget|plugin)، `minKernel`، `network` (originهای مجاز)، `locales`، `sdk` (نسخهٔ app-sdk).
- `files.sha256`: فهرست هش همهٔ فایل‌ها؛ هش کل بسته در ورودی مارکت.
- trust داخل بسته نادیده گرفته می‌شود؛ trust را میزبان تعیین می‌کند (مارکت = `untrusted`).
- محدودیت‌ها: حجم ≤ سقف POLICY، فقط پسوندهای مجاز (html, js, css, json, svg, png, webp, woff2, txt, md)، بدون symlink، بدون مسیر `..`.

## ۳. مخزن asoos-marketplace
### ۳.۱ ساختار (ایجادشده)
`apps/<publisher>/<app-id>.json`، `catalog.json`، `schema/app-entry.schema.json`، `schema/catalog.schema.json`، `examples/`، `POLICY.md`، `CONTRIBUTING.md`، `.github/PULL_REQUEST_TEMPLATE.md`، `tools/`.

### ۳.۲ CI روی PR (`.github/workflows/check.yml`، trigger: `pull_request`، بدون secret، `permissions: contents: read`)
1. **محدودهٔ PR:** فقط یک فایل زیر `apps/`، مسیر با `publisher` و `id` می‌خواند، فقط یک نسخهٔ جدید اضافه شده، نسخه‌های قبلی و tombstoneها دست‌نخورده.
2. **schema:** اعتبارسنجی با ajv روی `app-entry.schema.json`.
3. **منبع:** مخزن عمومی است، مالک = `publisher`، tag به همان `commit` اشاره می‌کند، Release و asset وجود دارد.
4. **بسته:** دانلود، تطبیق `sha256` و `size`، باز کردن امن (zip-slip، symlink، پسوند)، مقایسهٔ `aso-app.json` با ورودی (id، نسخه، runtime، permissions، network).
5. **attestation:** `gh attestation verify <asopkg> --repo <publisher>/<repo>`؛ signer workflow باید `legionir/asoos-marketplace/action` باشد و commit همان commit ورودی.
6. **امنیت:** gitleaks روی فایل‌های بسته؛ osv-scanner روی lockfile مخزن منبع در همان commit؛ اسکن ایستا برای `eval`، `new Function`، `document.cookie`، `<script src=http…>`، `importScripts` راه دور، WebSocket/fetch به originی خارج از `network`؛ محاسبهٔ diff مجوز و شبکه با نسخهٔ قبل.
7. **کیفیت:** validator رسمی asoos (`aso app validate`)؛ اجرای هدلس اپ در Playwright با شبکهٔ قطع و host شبیه‌سازی‌شدهٔ bridge: بدون خطای کنسول، رندر در ۳۶۰ و ۱۲۸۰، چک استاندارد UI (بدون عنوان تکراری، بدون کادر تودرتو)، axe بدون critical؛ لایسنس در allow-list.
8. **گزارش:** خروجی JSON به artifact؛ workflow جدای `report.yml` (trigger: `workflow_run`، فقط `pull-requests: write`، بدون checkout کد PR) کامنت جدول نتایج را می‌گذارد و برچسب می‌زند: `checks-passed`، `needs-review:new-publisher`، `needs-review:permissions`، `checks-failed`.

### ۳.۳ بررسی و merge
- CODEOWNERS: maintainerها (تصمیم باز). branch protection: چک `check` الزامی و یک approve (تنظیم توسط کاربر/ادمین، نه ایجنت).
- auto-merge فقط بعد از تصمیم کاربر و فقط برای به‌روزرسانی ناشر تأییدشده بدون تغییر مجوز.

### ۳.۴ بعد از merge (`publish.yml` روی push به main)
1. ساخت `catalog.json` از `apps/**` (مرتب، قطعی) + `sourceCommit`.
2. mirror: دانلود هر نسخهٔ جدید و آپلود به Release مخزن مارکت با نام `<id>-<version>.asopkg`؛ پر کردن `mirror` در خروجی.
3. امضای کاتالوگ: attestation GitHub روی `catalog.json` (+ فایل `catalog.json.sig` با کلید Ed25519 مارکت در secret؛ کلید عمومی در asoos جاسازی می‌شود).
4. انتشار روی Pages: `/v1/catalog.json`، `/v1/catalog.json.sig`، `/v1/apps/<id>.json`، `/v1/icons/<id>.png`، و یک صفحهٔ وب ساده برای مرور کاتالوگ.

### ۳.۵ Withdraw
- PR maintainer که نسخه را حذف و tombstone (`sha256`، `reason`، `severity`) اضافه می‌کند؛ `publish.yml` کاتالوگ را بازسازی می‌کند.

## ۴. Action ساخت (`action/`)
- ورودی‌ها: `path` (پیش‌فرض `.`)، `node-version`.
- مراحل: نصب، build اپ، `aso app validate`، `aso app pack` (reproducible)، `actions/attest-build-provenance` روی `.asopkg`، آپلود به Release همان tag، تولید `marketplace-entry.json` آماده برای PR (به‌همراه دستور PR).
- مستند در `action/README.md` با نمونه workflow برای مخزن سازنده.

## ۵. سمت asoos
### ۵.۱ ابزار سازنده
- `aso create-app <name> [--kind app|widget|plugin]`: قالب Zenith + `@aso/app-sdk` + workflow آمادهٔ Action + AGENTS.md (قواعد UI-STANDARD).
- `aso app validate | preview | pack`.
### ۵.۲ App SDK و bridge
- `@aso/app-sdk`: `ctx.window.setTitle/setActions/setStatus` (همان قرارداد پنجره)، `ctx.call(command, input)` فقط برای فرمان‌های مجاز طبق permissions، `ctx.storage` (کلید-مقدار ایزوله برای هر اپ)، `ctx.i18n`، `ctx.theme` (توکن‌ها)، رویدادها.
- اجرای `untrusted` در iframe با `sandbox="allow-scripts"`، CSP سخت، origin جدا؛ پیام‌ها از طریق همان handshake با nonce و `allowedMethods` در `app-contracts/iframe.ts`. هیچ دسترسی مستقیم به کوکی یا API کنسول.
### ۵.۳ کلاینت مارکت و فرمان‌های جدید
- `marketplace.sources.list/add/remove` (پیش‌فرض: کاتالوگ عمومی؛ منبع محلی)
- `marketplace.refresh` (دانلود و تأیید امضای کاتالوگ، cache در data home)
- `marketplace.search {q, kind, category}`، `marketplace.get {id}`
- `package.install {id, version?}`: دانلود (mirror سپس artifact)، تطبیق sha256، تأیید امضای کاتالوگ، باز کردن امن، اعتبارسنجی manifest، **برگرداندن فهرست مجوزها برای تأیید کاربر** (`package.install` دو مرحله‌ای: `prepare` → `confirm {grants}`)، نصب در `data/apps/<id>/<version>`، ثبت در AppRuntime و launcher، LifecycleJournal و audit.
- `package.update` با نگه داشتن نسخهٔ قبلی؛ `package.rollback` واقعی؛ `package.uninstall {purge?}`.
- `app.permissions.get/grant/revoke`.
- اعمال tombstone: با `severity=block` اپ غیرفعال و اعلان.
- منبع محلی: `marketplace.local.publish {asopkg}` برای تست سازنده و اپ‌های خصوصی (همان چک‌های validator، بدون attestation).
### ۵.۴ صفحات (Zenith، طبق UI-STANDARD)
- **Marketplace:** جست‌وجو، فیلتر نوع و دسته، grid؛ صفحهٔ جزئیات با توضیح، اسکرین‌شات، نسخه‌ها، مجوزها، شبکه، ناشر، وضعیت امضا؛ دکمهٔ Install/Update/Open با پیشرفت؛ دیالوگ تأیید مجوز.
- **App Manager:** اپ‌های نصب‌شده، فعال/غیرفعال، به‌روزرسانی، rollback، حذف (با گزینهٔ purge).
- **App Permissions:** مجوزهای هر اپ و لغو.
- **App Builder / Widget Studio:** ساخت از قالب، ویرایش فایل، پیش‌نمایش زنده در sandbox، validate، pack، انتشار محلی، و راهنمای انتشار عمومی (لینک ساخت مخزن و PR).
- ناظر (supervisor) می‌تواند با همین فرمان‌ها اپ بسازد؛ خروجی همیشه untrusted و انتشار عمومی فقط توسط انسان.

## ۶. فازها، معیار پذیرش و وضعیت
| # | فاز | معیار پذیرش | وضعیت |
|---|---|---|---|
| M0 | ساختار اولیهٔ مخزن مارکت، schemaها، سیاست، راهنما، پلن | فایل‌ها روی main | ✓ |
| M1 | فرمت `.asopkg`، validator، packer reproducible، `aso create-app`، قالب | دو بار pack یک هش می‌دهد؛ validator بستهٔ خراب را رد می‌کند | – |
| M2 | Action ساخت + attestation + نمونه مخزن `asoos-hello-world` | tag نمونه Release با `.asopkg` و attestation معتبر می‌سازد | – |
| M3 | CI چک مارکت (check.yml + report.yml) | PR نمونهٔ سالم سبز؛ PRهای خراب (هش غلط، مجوز اضافه، eval، secret، دو فایل) قرمز با دلیل درست | – |
| M4 | publish.yml: catalog، mirror، امضا، Pages | بعد از merge نمونه، `/v1/catalog.json` و امضا روی Pages و mirror در Release | – |
| M5 | SDK، sandbox iframe، bridge، storage ایزوله | اپ نمونه در sandbox اجرا و فقط فرمان مجاز را صدا می‌زند؛ فرمان غیرمجاز رد می‌شود | – |
| M6 | کلاینت مارکت و فرمان‌های نصب/به‌روزرسانی/rollback/حذف/مجوز/tombstone | نصب از کاتالوگ عمومی، اپ در launcher، rollback به نسخهٔ قبل، tombstone block اپ را غیرفعال می‌کند | – |
| M7 | صفحات Marketplace، App Manager، Permissions، App Builder، Widget Studio | همهٔ ستون‌های ردیاب UI برای این صفحات ✓ | – |
| M8 | E2E کامل | ساخت ← pack ← انتشار محلی ← نصب ← اجرا ← آپدیت ← rollback ← حذف؛ و مسیر عمومی با مخزن نمونه | – |
| M9 | باز کردن پذیرش | تصمیم‌های باز POLICY توسط کاربر تأیید شده | – (نیازمند کاربر) |

## ۷. تصمیم‌های لازم از کاربر
1. maintainerهای بررسی و CODEOWNERS.
2. لایسنس‌های مجاز و لایسنس خود مخزن مارکت.
3. سقف حجم بسته.
4. راه گزارش امنیتی خصوصی.
5. فعال کردن branch protection و environment انتشار (کار ادمین GitHub).
6. auto-merge برای به‌روزرسانی‌های بدون تغییر مجوز: بله/خیر و از کی.

## ۸. قواعد اجرایی ایجنت
- بدون force push، بدون حذف تاریخچه یا tag، بدون تغییر تنظیمات GitHub (branch protection و secretها کار کاربر است).
- هیچ کد ارسالی با secret اجرا نشود؛ `pull_request_target` ممنوع.
- اپ مارکت همیشه untrusted؛ هیچ مسیری برای ارتقای خودکار trust.
- ادعای «انجام شد» فقط با شاهد: run سبز، لینک Release، خروجی تست.

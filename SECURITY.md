# Security Policy / سياسة الأمان

## Reporting a Vulnerability (English)

Please **do not** open a public issue, pull request, or discussion for suspected security vulnerabilities, exposed credentials, or exploit details.

Instead, report vulnerabilities privately:
1. Open the affected repository's **Security** tab on GitHub.
2. Select **Advisories** -> **Report a vulnerability** (Private Vulnerability Reporting), if enabled on that repository.
3. If Private Vulnerability Reporting is not available on a repository, contact an organization owner directly (**[@zrxsa](https://github.com/zrxsa)** or **[@FSAD0](https://github.com/FSAD0)**) via a private channel.

### What to Include
- Affected repository, branch/commit, or component
- Steps to reproduce (minimal, redacted proof of concept)
- Potential impact and any suggested remediation

### Security Baseline
- Never commit `.env` files, API keys, tokens, private keys, or live databases.
- Keep dependencies updated and review automated Dependabot alerts promptly.
- Use least-privilege permissions for GitHub Actions workflows (`permissions: contents: read` by default).

### Response Targets
- Initial acknowledgment: within **72 hours**
- Triage and remediation plan: as soon as the issue is verified

---

## الإبلاغ عن الثغرات الأمنية (العربية)

يرجى **عدم** فتح Issue عام أو Pull Request للإبلاغ عن أي ثغرة أمنية أو مفاتيح مكشوفة أو تفاصيل استغلال.

للتبليغ بشكل خاص:
1. افتح تبويب **Security** داخل المستودع المعني على GitHub.
2. اختر **Advisories** ثم **Report a vulnerability** (إن كانت الميزة مفعّلة).
3. في حال عدم توفرها، تواصل مباشرة مع أحد ملّاك المنظمة (**[@zrxsa](https://github.com/zrxsa)** أو **[@FSAD0](https://github.com/FSAD0)**) عبر قناة خاصة.

### معلومات مطلوبة في البلاغ
- المستودع أو الفرع أو الجزء المتأثر
- خطوات إعادة الإنتاج بشكل مختصر ومنقّح بدون بيانات حساسة
- التأثير المتوقع وأي اقتراح للإصلاح

### معايير الأمان الأساسية
- يُمنع منعًا باتًا رفع ملفات `.env` أو المفاتيح أو التوكنات أو قواعد البيانات الحية.
- تحديث الاعتماديات ومعالجة تنبيهات Dependabot أولًا بأول.
- منح أقل الصلاحيات الممكنة في GitHub Actions (`permissions: contents: read` افتراضيًا).

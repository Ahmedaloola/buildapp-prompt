# Web — المواقع — مفصّل مدفوع (Detailed Paid)

برومبتات مفصّلة خطوة خطوة بأدوات أو خدمات مدفوعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Web — المواقع بنوع «مفصّل مدفوع» فقط، وكل برومبت في قسمه المستقل.

## قالب إضافة برومبت

انسخ هذا القالب لكل برومبت جديد، ولا تكدّس البرومبتات تحت بعضها بدون أقسام:

### [TEXT_HERE: اسم البرومبت]

- **التصنيف الإلزامي:** منصة | مستوى (easy/detailed) | نوع (free مجاني/paid مدفوع)
- **الهدف:** [TEXT_HERE]
- **متى يُستخدم:** [TEXT_HERE]
- **الأدوات المطلوبة:** [TEXT_HERE]
- **المتغيرات:** [TEXT_HERE]

**البرومبت:**

```text
[TEXT_HERE]
```

- **ملاحظات:** [TEXT_HERE]
- **المصدر / المساهم:** [TEXT_HERE]

## البرومبتات

### Technical SEO and canonical readiness — [web | detailed | paid]

- **Goal:** public pages index once, cleanly, with shareable metadata.
- **Prompt:** For indexable public pages in {project name}, set an absolute `canonical` tag per page to avoid duplicate content, ship `robots.txt` blocking the admin panel and private routes, and auto-update `sitemap.xml`. Give every page unique `title`, `description`, and Open Graph tags, and make core content available in the returned HTML without depending entirely on late browser fetching.
- **Source:** Gemini batch 04.

### Healthchecks and graceful shutdown — [web | detailed | paid]

- **Goal:** deploys and restarts never drop in-flight requests.
- **Prompt:** In the {project name} server, expose two separate endpoints: `/healthz` proving the process is alive and responding immediately, and `/readyz` verifying the database and critical dependencies. Handle `SIGTERM` by stopping new requests, finishing in-flight ones, then closing database connections cleanly before restart during deploys.
- **Source:** Gemini batch 05.

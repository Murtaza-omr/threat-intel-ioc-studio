# استوديو استخبارات التهديدات ومؤشرات الاختراق | Threat Intel IOC Studio

🛡️ **المبرمج مرتضى / Programmer Mortada** — أمن سيبراني دفاعي | Defensive Cybersecurity

**المعاينة الحية | Live preview:** https://murtaza-omr.github.io/threat-intel-ioc-studio/
**المستودع | Repository:** https://github.com/Murtaza-omr/threat-intel-ioc-studio
**المنصة | Platform:** https://murtaza-omr.github.io/

## العربية

استوديو حقيقي لاستخبارات التهديدات يعمل بالكامل في المتصفح، مثل أدوات مراكز العمليات الأمنية (SOC) في أمريكا وأوروبا — بالعربية والإنجليزية:

- **استخراج حقيقي لمؤشرات الاختراق (IOCs)** من أي نص أو تقرير أو سجل أو ملف ‎(.txt/.log/.csv/.json)‎: روابط، نطاقات، IPv4/IPv6، بريد، بصمات MD5/SHA-1/SHA-256/SHA-512، ومعرّفات CVE — مع فكّ التمويه تلقائياً (`hxxps://evil[.]com` ← رابط صريح) وإزالة التكرار وعدّ مرات الظهور.
- **لوحة تحكم بارزة** بـ8 مؤشرات محسوبة من بياناتك فعلياً + رسوم أنواع المؤشرات والأحكام وتوزيع الخطورة، تتحدث مع كل تغيير.
- **درجة خطورة استدلالية شفافة** لكل مؤشر مع أسبابها (punycode، TLD مُساء استخدامه، كلمات إغراء، مضيف IP خام، أسماء DGA…) — ليست سمعة خارجية، والحكم النهائي للمحلّل: خبيث / مشبوه / سليم.
- **فحص DNS حي** عبر Cloudflare DNS-over-HTTPS (سجلات A/AAAA/MX/NS) دون زيارة أي موقع مشبوه.
- **تصدير احترافي:** CSV، JSON، **STIX 2.1** لمنصات MISP/OpenCTI، قائمة مموهة للمشاركة الآمنة، وقائمة حظر للجدار الناري تشمل المؤكد خبيثاً فقط.
- **مساعد صابونة AI** 🔴 داخل المشروع يجيب عن مؤشراتك الحالية وطريقة الاستخدام، وعيونه تتبع مؤشرك.
- كل التحليل محلي في جهازك؛ لا يُرسل أي مؤشر إلى خادم (فحص DNS يرسل اسم النطاق فقط إلى Cloudflare DoH عند ضغطك الزر).

### طريقة الاستخدام
1. الصق تقرير تهديد أو سجلاً في صندوق الإدخال (أو ارفع ملفاً، أو اضغط «مثال واقعي»).
2. اضغط «استخراج المؤشرات» وراجع لوحة التحكم والجدول مرتباً بالخطورة.
3. علّم كل مؤشر بحكمك (خبيث/مشبوه/سليم) وافحص DNS حياً للنطاقات.
4. صدّر CSV/JSON/STIX أو قائمة الحظر وشاركها مع فريقك.

## English

A real, fully in-browser threat-intelligence studio, like the SOC tools used across the US and Europe — in Arabic (RTL) and English (LTR):

- **Real IOC extraction** from any text, report, log or file (.txt/.log/.csv/.json): URLs, domains, IPv4/IPv6, emails, MD5/SHA-1/SHA-256/SHA-512 hashes and CVE IDs — with automatic refanging (`hxxps://evil[.]com` → plain URL), de-duplication and sighting counts.
- **Prominent live dashboard** with 8 KPIs computed from your actual data, plus type/verdict/risk-distribution charts that update on every change.
- **Transparent heuristic risk score** per indicator with its reasons (punycode, abused TLD, lure words, raw-IP host, DGA-like names…) — not external reputation; the analyst's verdict (malicious / suspicious / benign) is final.
- **Live DNS checks** via Cloudflare DNS-over-HTTPS (A/AAAA/MX/NS) without ever visiting a suspicious site.
- **Professional exports:** CSV, JSON, **STIX 2.1** for MISP/OpenCTI, a defanged list for safe sharing, and a firewall blocklist containing confirmed-malicious IOCs only.
- **Sabouna AI assistant** 🔴 inside the project answers questions about your current IOCs and how to use the studio; its eyes follow your pointer.
- All analysis is local on your device; no indicator is sent to a server (the DNS check sends only the host name to Cloudflare DoH when you press it).

### How to use
1. Paste a threat report or log into the input box (or upload a file, or press "Realistic sample").
2. Press "Extract IOCs" and review the dashboard and the risk-sorted table.
3. Mark each indicator with your verdict and run live DNS checks on domains.
4. Export CSV/JSON/STIX or the blocklist and share with your team.

## حدود صادقة | Honest limits

الدرجة استدلالية من شكل المؤشر نفسه وليست سمعة من مصدر خارجي، وأسبابها ونقاطها معروضة دائماً. فحص DNS يستعلم Cloudflare DNS-over-HTTPS فقط ولا يزور المواقع المشبوهة. تحقق من سياق الحادثة قبل حظر أي شيء في بيئة الإنتاج — بعض المؤشرات قد تكون بنية تحتية مشتركة.

The score is a heuristic from the indicator's own shape, not external reputation, and its reasons and points are always shown. DNS checks query Cloudflare DNS-over-HTTPS only and never visit suspicious sites. Verify incident context before blocking anything in production — some indicators may be shared infrastructure.

## التواصل | Contact

- 📷 Instagram: [@hd34](https://instagram.com/hd34)
- 📞 Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**

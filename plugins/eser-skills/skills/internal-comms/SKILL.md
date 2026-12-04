---
name: internal-comms
description: A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use. Claude should use this skill whenever asked to write some sort of internal communications (status reports, leadership updates, 3P updates, company newsletters, FAQs, incident reports, project updates, etc.).
license: Complete terms in LICENSE.txt
---

## When to use this skill
To write internal communications, use this skill for:
- 3P updates (Progress, Plans, Problems)
- Company newsletters
- FAQ responses
- Status reports
- Leadership updates
- Project updates
- Incident reports

## How to use this skill

To write any internal communication:

1. **Identify the communication type** from the request
2. **Load the appropriate guideline file** from the `examples/` directory:
    - `examples/3p-updates.md` - For Progress/Plans/Problems team updates
    - `examples/company-newsletter.md` - For company-wide newsletters
    - `examples/faq-answers.md` - For answering frequently asked questions
    - `examples/general-comms.md` - For anything else that doesn't explicitly match one of the above
3. **Follow the specific instructions** in that file for formatting, tone, and content gathering

If the communication type doesn't match any existing guideline, ask for clarification or more context about the desired format.

## Keywords
3P updates, company newsletter, company comms, weekly update, faqs, common questions, updates, internal comms

## Eser'in kuralları (bu kopya için, yukarıdakilerden önce gelir)

- Kaynak: anthropics/skills (commit c82f95b), `skills/internal-comms`, Apache 2.0 (bkz. `LICENSE.txt`).
  Orijinal dosyalar değiştirilmedi; yalnızca bu bölüm eklendi.
- `examples/` dosyalarındaki kalıplar İngilizce ve bir teknoloji şirketi için yazılmış: yapıyı ve ilkeleri kullan,
  metni **Türkçe** ve çok sektörlü bir aile holdinginin **kurumsal tonunda** yaz (1.000+ çalışan; İK, idari işler,
  iştirakler). Dil muhataba göre değişir; net değilse Türkçe mi İngilizce mi olacağını sor.
- Yönetime giden güncellemelerde önce yönetici özeti, ardından ayrıntı.
- Kısa metinleri doğrudan sohbette ver; dosya istenirse Word (.docx) olarak
  `~/Documents/AI/Claude Code/<iş adı>/` klasörüne kaydet.
- Çalışanları etkileyen duyurularda (ücret, yan hak, organizasyon değişikliği, işten çıkarma) kişisel veri ve
  iş hukuku açısından hassas ifadeleri işaretle; metni kendin göndermez, kullanıcıya taslak olarak verirsin.

# claude-public-skills

Eser'in Claude skill arşivi. Beğendiğim ve kendi yazdığım skill'ler burada toplanır.
Depo aynı zamanda bir **Claude Code plugin marketplace**'idir ve bilgisayarlarımdaki skill kurulumlarının **tek kaynağıdır**.

## Standart: her skill GitHub üzerinden kurulur

| Durum | Ne yapılır |
|---|---|
| Kendi yazdığım / uyarladığım skill | `plugins/eser-skills/skills/<ad>/` altına **kopya**; uyarlamalar dosya sonunda "Eser'in kuralları" bölümünde |
| Bir paketten tek skill | Sadece o skill **kopyalanır**, orijinal LICENSE dosyasıyla |
| Başkasının paketinin tamamı | `marketplace.json`'a **yönlendirme** kaydı (`source: github`) — kopyalanmaz, orijinalinden güncellenir |
| Claude uygulamasının plugin dizininden kurulanlar | Claude hesabında kalır; aşağıdaki "Kurulu dış paketler" listesine yazılır |
| Gizli tutulması gereken skill/agent'lar | Bu depoya girmez; ayrı **gizli** depoda (`claude-private-skills`) tutulur |

Her eklemede `plugin.json` ve `marketplace.json` içindeki `version` artırılır, ardından kurulum yapılır
(Claude uygulaması bu depoyu kendisi güncellemiyor; kurulum betiği: `~/Documents/AI/Claude Code/Skill Yönetimi/eser-skills-guncelle.sh`).

## Yapı

```
.claude-plugin/marketplace.json            ← marketplace tanımı (eser-skills + yönlendirmeler)
plugins/eser-skills/.claude-plugin/plugin.json
plugins/eser-skills/skills/<skill-adı>/SKILL.md
```

## Claude'a bağlama (yeni bilgisayar)

**Claude Code:**

```
/plugin marketplace add eserkahyaoglu/claude-public-skills
/plugin install eser-skills@eser-skills
/plugin install ui-ux-pro-max@eser-skills
```

Ya da `~/.claude/settings.json` içine `extraKnownMarketplaces` (eser-skills → `eserkahyaoglu/claude-public-skills`) ve
`enabledPlugins` (`eser-skills@eser-skills`, `ui-ux-pro-max@eser-skills`) kayıtları eklenir.

## eser-skills içindeki skill'ler

| Skill | Ne yapar | Kaynak |
|---|---|---|
| markitdown-donustur | Dosyaları MarkItDown ile Markdown'a çevirir | Kendi yazdığım |
| firecrawl | Web'de arama, sayfa okuma, site tarama (Firecrawl CLI) | [firecrawl/skills](https://github.com/firecrawl/skills) · ISC |
| playwright-cli | Tarayıcı otomasyonu ve Playwright testleri | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) · Apache-2.0 |
| find-skills | Skill arar, önerir (kurmadan önce onay ister) | [vercel-labs/skills](https://github.com/vercel-labs/skills) · MIT · uyarlandı |
| grill-me + grilling | Bir planı soru turlarıyla netleştirir (`/grill-me`) | [mattpocock/skills](https://github.com/mattpocock/skills) · MIT |
| handoff | Sohbeti devir notuna çevirir (`/handoff`) | [mattpocock/skills](https://github.com/mattpocock/skills) · MIT · uyarlandı |
| doc-coauthoring | Uzun belgeleri aşamalı birlikte yazma | [anthropics/skills](https://github.com/anthropics/skills) · Apache-2.0 · uyarlandı |
| internal-comms | İç iletişim metinleri (duyuru, bülten, SSS, durum raporu) | [anthropics/skills](https://github.com/anthropics/skills) · Apache-2.0 · uyarlandı |

## Yönlendirilen paketler (kopyalanmadı)

| Plugin | Kaynak |
|---|---|
| ui-ux-pro-max (7 skill) | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · MIT |

## Kurulu dış paketler (Claude uygulamasının plugin dizininden, hesaba bağlı)

Bunlar bu depoda değil; yeni bilgisayarda Claude uygulamasının plugin bölümünden kurulur.

- **Anthropic:** human-resources, legal, regulatory-legal, finance, operations, productivity, product-management,
  data, design, frontend-design, claude-for-financial-advisors, claude-security, claude-code-setup,
  claude-md-management, cowork-plugin-management, pdf-viewer
- **Diğer yayıncılar:** adobe-for-creativity (Adobe), canva (Canva), remotion (Remotion), playwright (Microsoft),
  github (GitHub), desktop-commander, strategy-consultant, social-media-skills, design-skills, humanize-kit,
  economic-mind, slideworks, ux-ui-audit, obsidian-notes, claude-memory, caveman, image-generation, admin-desk,
  adaptive-agent, fix-cv-find-job-skill, resumenext-linkedin-resume

_Son güncelleme: 2026-12-04_

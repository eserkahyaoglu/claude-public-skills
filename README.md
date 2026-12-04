# claude-skills

Eser'in Claude skill arşivi. Beğendiğim ve kendi yazdığım skill'ler burada toplanır.
Depo aynı zamanda bir **Claude Code plugin marketplace**'idir.

## Yapı

```
.claude-plugin/marketplace.json            ← marketplace tanımı
plugins/eser-skills/.claude-plugin/plugin.json
plugins/eser-skills/skills/<skill-adı>/SKILL.md
```

## Yeni skill ekleme

1. `plugins/eser-skills/skills/` altına skill'in klasörünü koy (içinde `SKILL.md` olmalı).
2. Kaynağını not et: bu README'deki tabloya bir satır ekle.
3. İstersen `plugin.json` içindeki `version` değerini artır.

## Claude'a bağlama

**Claude Code:**

```
/plugin marketplace add eserkahyaoglu/claude-skills
/plugin install eser-skills@eser-skills
```

Güncellemeleri almak için: `/plugin marketplace update eser-skills`

**Claude uygulaması (claude.ai / Cowork):** Skill'in klasörünü zip'leyip skill yükleme bölümünden ekle
ya da Claude'a "şu skill'i arşivimden ekle" diyerek linki ver.

## Skill listesi

| Skill | Ne yapar | Kaynak |
|---|---|---|
| markitdown-donustur | Dosyaları MarkItDown ile Markdown'a çevirir | Kendi yazdığım |

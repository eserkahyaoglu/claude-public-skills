---
name: markitdown-donustur
description: PDF, Word, PowerPoint, Excel, HTML, CSV gibi dosyaları Microsoft MarkItDown ile Markdown'a çevirir. Kullanıcı "markdown'a çevir", "bu dosyayı metne dönüştür" veya "md yap" dediğinde kullan.
---

# MarkItDown ile Markdown'a dönüştürme

1. MarkItDown kurulu mu kontrol et: `markitdown --help`
   Kurulu değilse: `pip install 'markitdown[pdf,docx,pptx,xlsx]'`
   (gerekirse `--break-system-packages` ekle).
2. Dosyayı dönüştür:
   `markitdown "girdi.pdf" -o "girdi.md"`
3. Çıktıyı oku; tablolar, başlıklar ve listeler düzgün mü kontrol et.
   Taranmış (resim) PDF'lerde metin çıkmazsa kullanıcıya OCR gerektiğini söyle.
4. Birden fazla dosya varsa her biri için ayrı `.md` üret, adını kaynak dosyayla aynı tut.
5. Sonuç dosyasını kullanıcıya teslim et ve tek cümleyle ne dönüştürüldüğünü söyle.

# #12 AI ajan güvenliği — açıklar, tedarik zinciri saldırıları ve savunma

Tip: Tema · İlk görülme: 2026-08-07 · Son güncelleme: 2026-12-16

## Şu anki durum

Kodlama ajanları ve ajan çerçeveleri yeni bir saldırı yüzeyi oluşturuyor. 2026'da görülen başlıca örüntüler: ajan çerçevelerinde uzaktan kod çalıştırma açıkları, npm ve PyPI'de ajanları hedefleyen sahte paketler (ajanların uydurduğu paket adlarını kapma, "slopsquatting" dahil), ajan yapılandırma dosyalarının (CLAUDE.md, AGENTS.md, .cursorrules) zehirlenmesi ve ajanların sır (anahtar, token) sızdırması. Aralık'ta AI veri sağlayıcısı Mercor'daki güvenlik olayı müşterilerin projeleri durdurmasına yol açtı.

## Kronoloji

- **2026-12-19 — Mercor güvenlik olayı (doğrulanmadı).** TechCrunch'ın 17 Aralık haberine göre (The Neuron aktarımı) Mercor'un CEO'su bir güvenlik olayından sonra bazı müşterilerin projeleri durdurduğunu doğruladı. Fox News'ün 15 Aralık canlı yayınına göre Google, Mercor'la çalışmayı soruşturma sürerken askıya aldı. TechCrunch sayfası açılmadı.
- **2026-12-16 — "AI Hulud" kampanyası (doğrulanmadı).** Bir bültene göre Air Security, AI kodlama ajanlarını hedefleyen 300'den fazla sahte npm/PyPI paketi tespit etti; birincil yazı bulunamadı.
- **2026-11-10 — Claude Code sır sızıntısı (7 Kasım).** Apiiro'nun araştırmasına göre Claude Code'un "bir daha sorma" izinleri sırları `.claude/settings.local.json` dosyasına yazıyor ve bu dosyalar 1.122 açık depoda sızmış durumda. Kaynak: Apiiro (birincil araştırma).
- **Eski dönem özeti (Ağustos–Kasım).** CISA 12 ajan çerçevesinde uzaktan kod çalıştırma açığı bildirdi; Cursor'da birden çok CVE yayımlandı; DeepSeek Harness'te CVE-2026-82533 bulundu; sahte AGENTS.md içeren npm paketleri ve kurcalanmış bir Claude Code eklentisi tespit edildi. Mayıs'taki "Mini Shai-Hulud" solucanı 170'ten fazla npm/PyPI paketini etkilemiş ve AI ajan yapılandırma dosyalarını hedef almıştı (Cloud Security Alliance notu).

## İzlenecekler

- Mercor olayının kapsamı; "AI Hulud" iddiasının birincil kaynağı.

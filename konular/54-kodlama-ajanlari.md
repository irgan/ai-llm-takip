# #54 Kodlama ajanları ve ajan çerçeveleri

Tip: Tema · İlk görülme: 2026-12-20 (daha önce #2, #13, #26, #30, #48 altında dağınıktı) · Son güncelleme: 2026-12-25

## Şu anki durum

Yazılım geliştirmede terminalde ya da IDE'de çalışan kodlama ajanları en hızlı büyüyen AI ürün kategorisi. Başlıca ürünler: Anthropic Claude Code, OpenAI Codex (Astra'nın Persistent moduyla saatlerce süren görevler; GPT-Ada de Codex'te kullanılacak), Google Gemini CLI, Cursor'un yeni adıyla Grok Build (SpaceX) ve DeepSeek Harness. Bu ajanlar giderek birbirinin modellerini de çalıştırabiliyor; örneğin DeepSeek'in yeni Flash modeli Claude Code ve Codex içinde bilgisayar kullanımını destekliyor. 21 Aralık'ta çıkan Claude Opus 5.6 ve Sonnet 5.6 kodlama ve tasarım için öne çıkarıldı. Ajanlara bilgi ve beceri veren yardımcı projeler (Google'ın modern-web-guidance'ı, skill-distill) ve tersine mühendislik aracı REA büyük topluluklara ulaştı. Güvenlik tarafında, VS Code tabanlı yapay zekâ IDE'lerinde "klasörü aç, kod çalışsın" açığı bildirildi (#12). Claude Code'un yaratıcısı Boris Cherny'nin anlattığına göre ekip uzun vadeli yol haritalarını bırakıp kısa döngülere geçti. GitHub yıldızları (25 Aralık): Claude Code 160.354, Codex 139.943, Gemini CLI 110.237.

## Kronoloji

- **2026-12-25 — Boris Cherny: işin çoğu bulutta, yol haritası yerine kısa döngü (23–24 Aralık).** Simon Willison, Claude Code'un yaratıcısı Boris Cherny'den bir alıntıyı paylaştı: Anthropic'te kodun neredeyse tamamını Claude yazıyor ve Claude Code ekibi uzun vadeli yol haritalarını bırakıp daha kısa yineleme döngülerine geçti. The Decoder ise Cherny'nin işinin yaklaşık %95'ini bulutta, bütün görevleri özerk oturumlara devrederek yaptığını yazdı. Güvenilirlik: iki bağımsız yayın, ama ikisi de Cherny'nin kendi anlatımına dayanıyor; özgün konuşmayı açamadım ve bu kişisel bir iş akışı anlatısı, ölçülmüş bir sonuç değil. Kaynak: simonwillison.net, The Decoder (liste sayfaları üzerinden).
- **2026-12-22 — Claude Opus 5.6 / Sonnet 5.6 ve IDE açığı (21 Aralık).** Anthropic yeni modellerin kodlama, analiz ve tasarımda iyileştiğini söylüyor ve 21 Aralık–3 Ocak arasında uygun planlarda 2 katına kadar kullanım hakkı veriyor (#2). Pluto Security, VS Code türevi IDE'lerde (Antigravity, Grok Build, Positron) klasör açınca kod çalıştırma açığı bildirdi (#12). Kaynak: anthropic.com, pluto.security (birincil).
- **2026-12-22 — OpenHands'in satın alınması (doğrulanmadı).** The Independent AI'ın başlığına göre micro1, açık kaynak kodlama ajanı OpenHands'i 100 milyon doların üzerinde bir bedelle satın almayı kabul etti; arama sonuçları yalnızca iki şirketin önceki veri ortaklığını gösterdi, satın almanın birincil kaynağı bulunamadı.
- **2026-12-16 — DeepSeek V4.1-Flash-1214 (14 Aralık).** Claude Code, Codex, OpenCode ve DeepSeek Harness içinde uzun görevlerde bilgisayar kullanımı desteği (#13).
- **2026-12-16 — GPT-6.3 Astra Persistent modu (11 Aralık).** Codex'te tek bir istekle saatlerce, bazen bir günden uzun çalışma (#26).
- **2026-12-04 — Freehand (doğrulanmadı).** Microsoft Research'ün model-bağımsız ajan çerçevesi (#53).
- **2026-12-01 — Cursor, Grok Build oldu (30 Kasım).** SpaceX'in satın aldığı Cursor yeni markaya geçti (#30).
- **2026-11-10 — Claude Code güvenlik bulgusu (7 Kasım).** İzin dosyalarına yazılan sırlar 1.122 açık depoda sızmış durumda (#12).

## İzlenecekler

- Grok Build'in fiyat ve model değişiklikleri; Codex ve Claude Code'un yeni sürümleri; kodlama ajanlarına yönelik tedarik zinciri saldırıları (#12).
- OpenHands satın alma haberinin doğrulanması.

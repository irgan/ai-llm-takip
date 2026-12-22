# #12 AI ajan güvenliği — açıklar, tedarik zinciri saldırıları ve savunma

Tip: Tema · İlk görülme: 2026-08-07 · Son güncelleme: 2026-12-22

## Şu anki durum

Kodlama ajanları ve ajan çerçeveleri yeni bir saldırı yüzeyi oluşturuyor. 2026'da görülen başlıca örüntüler: ajan çerçevelerinde uzaktan kod çalıştırma açıkları, npm ve PyPI'de ajanları hedefleyen sahte paketler (ajanların uydurduğu paket adlarını kapma, "slopsquatting" dahil), ajan yapılandırma dosyalarının (CLAUDE.md, AGENTS.md, .cursorrules) zehirlenmesi ve ajanların sır (anahtar, token) sızdırması. 21 Aralık'ta Pluto Security, VS Code tabanlı birçok yapay zekâ IDE'sinde güvenilmeyen bir klasörü açmanın bile saldırgan kodu çalıştırabildiğini bildirdi; VS Code'daki kök neden kasımda düzeltildi ama bazı türev IDE'ler hâlâ açık. Aralık'ta AI veri sağlayıcısı Mercor'daki güvenlik olayı müşterilerin projeleri durdurmasına yol açtı.

## Kronoloji

- **2026-12-22 — Yapay zekâ IDE'lerinde "klasörü aç, kod çalışsın" açığı (21 Aralık).** Pluto Security'ye göre VS Code'un yerleşik JavaScript Hata Ayıklayıcısı'ndaki bir zayıflık (CVE-2026-70094), bir depoya klasör açılır açılmaz, güven uyarısı çıkmadan önce, saldırganın seçtiği programı çalıştırabiliyor. Microsoft bunu 10 Kasım'da VS Code 1.145.3'te düzeltti, fakat türevler geride: Google Antigravity (2.8.0, düzeltme sürüyor), Grok Build (eski adıyla Cursor; 3.34.14, 14 Aralık'ta bildirildi, yanıt yok) ve Posit Positron etkilenmiş; Cognition Devin Desktop 8 Aralık'ta düzeltti; Amazon Kiro'nun düzeltilmiş bileşeni içerdiği bildirildi ama doğrulanmadı. Araştırmacılar silahlandırılmış bir kanıt kodu bulduklarını da yazıyor. Kaynak: pluto.security (birincil araştırma; AI Daily aktarımı).
- **2026-12-22 — Beceri (skill) mağazalarında zararlı paket iddiası (doğrulanmadı).** The Independent AI'ın başlığına göre JFrog, skills.sh'e binlerce zararlı ajan becerisi yüklendiğini bildirdi; sayfa açılmadı. Aynı mağazaya yönelik daha önceki kampanyalar (Zenity, Ağustos; CSO, 30 Kasım) arama sonuçlarında görüldü, ama 22 Aralık'taki iddianın birincil kaynağı bulunamadı.
- **2026-12-19 — Mercor güvenlik olayı (doğrulanmadı).** TechCrunch'ın 17 Aralık haberine göre (The Neuron aktarımı) Mercor'un CEO'su bir güvenlik olayından sonra bazı müşterilerin projeleri durdurduğunu doğruladı. Fox News'ün 15 Aralık canlı yayınına göre Google, Mercor'la çalışmayı soruşturma sürerken askıya aldı. TechCrunch sayfası açılmadı.
- **2026-12-16 — "AI Hulud" kampanyası (doğrulanmadı).** Bir bültene göre Air Security, AI kodlama ajanlarını hedefleyen 300'den fazla sahte npm/PyPI paketi tespit etti; birincil yazı bulunamadı.
- **2026-11-10 — Claude Code sır sızıntısı (7 Kasım).** Apiiro'nun araştırmasına göre Claude Code'un "bir daha sorma" izinleri sırları `.claude/settings.local.json` dosyasına yazıyor ve bu dosyalar 1.122 açık depoda sızmış durumda. Kaynak: Apiiro (birincil araştırma).
- **Eski dönem özeti (Ağustos–Kasım).** CISA 12 ajan çerçevesinde uzaktan kod çalıştırma açığı bildirdi; Cursor'da birden çok CVE yayımlandı; DeepSeek Harness'te CVE-2026-82533 bulundu; sahte AGENTS.md içeren npm paketleri ve kurcalanmış bir Claude Code eklentisi tespit edildi. Mayıs'taki "Mini Shai-Hulud" solucanı 170'ten fazla npm/PyPI paketini etkilemiş ve AI ajan yapılandırma dosyalarını hedef almıştı (Cloud Security Alliance notu).

## İzlenecekler

- Mercor olayının kapsamı; "AI Hulud" iddiasının birincil kaynağı.
- Antigravity ve Grok Build'in "klasörü aç" açığı için düzeltme sürümleri; JFrog'un skills.sh bulgusunun birincil yazısı.

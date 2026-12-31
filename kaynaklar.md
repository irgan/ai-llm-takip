# Kaynak Kontrol Listesi

Bu dosya her rapor çalışmasında okunur. Rapor penceresindeki gelişmeler önce aşağıdaki **sabit listeden** taranır, sonra genel aramalarla tamamlanır. Haftalık keşif çalışmasında (bkz. `takip-listesi.md` → Çalışma Ritmi) ayrıca **keşif kaynakları** taranır.

## Nasıl kontrol edilir

- Her kaynak için önce sayfayı `WebFetch` ile açmayı dene. Araç adresi reddederse ya da sayfa boş gelirse, aynı alan adında `WebSearch` yap (`allowed_domains` ile sınırla, sorguda pencere tarihlerini kullan).
- Yönlendirme (redirect) dönerse, verilen yeni adresle bir kez daha dene.
- Bir sayfa açılmazsa, aynı haberi başka bir bağımsız siteden bulmaya çalış. Ancak bu da olmazsa raporda "erişilemedi" yaz. Hiç denemediğin bir kaynağı "erişilemedi" diye yazma; gerekiyorsa "denenmedi" de.
- Ücretli siteler (FT, Bloomberg, The Information, WSJ) çoğu zaman açılmaz. Bunların haberlerini Reuters, CNBC, TechCrunch, The Verge gibi açık sitelerdeki aktarımlardan doğrula.
- X (Twitter) paylaşımları açılmaz. Bir duyuru yalnızca X'teyse, şirketin blogunda ya da dokümantasyonunda karşılığını ara.

## 1. Laboratuvarların kendi duyuru sayfaları (her çalışmada zorunlu)

| Laboratuvar | Bakılacak yer | Konu |
|---|---|---|
| Anthropic | anthropic.com/news, claude.com/blog, docs.claude.com sürüm notları | #2 |
| OpenAI | openai.com/news, help.openai.com sürüm notları | #26 |
| Google / DeepMind | blog.google (AI bölümü), deepmind.google/discover/blog, developers.googleblog.com | #3 |
| Meta | ai.meta.com/blog, dev.meta.ai | #28 |
| Mistral | mistral.ai/news | #29 |
| xAI / SpaceXSI | x.ai/news, docs.x.ai | #30 |
| DeepSeek | api-docs.deepseek.com/updates, huggingface.co/deepseek-ai | #13 |
| Alibaba / Qwen | qwen.ai / qwenlm.github.io blog, alibabacloud.com/press-room, huggingface.co/Qwen | #6 |
| Moonshot (Kimi) | moonshot.ai / kimi.com blog, huggingface.co/moonshotai | #38 |
| Z.ai (Zhipu) | z.ai/blog, docs.z.ai | #32 |
| MiniMax | minimax.io/news, huggingface.co/MiniMaxAI | #44 |
| Tencent Hunyuan | hunyuan.tencent.com, huggingface.co/tencent | #46 |
| Perplexity | perplexity.ai/hub (blog), research.perplexity.ai | #52 |
| Microsoft | microsoft.ai/news, blogs.microsoft.com/ai | #53 |
| Nvidia | blogs.nvidia.com, nvidianews.nvidia.com, huggingface.co/nvidia | #35, #42 |
| Thinking Machines | thinkingmachines.ai/news | #35, #51 |

## 2. Günlük bülten ve toplayıcılar (her çalışmada zorunlu)

- **The Neuron** — pencerenin her günü için ayrı sayfa: `theneuron.ai/digest/everything-that-happened-in-ai-today-<ay>-<gün>-<yıl>/`. Bültendeki önemli maddelerin bağlantılarını aç; bülten özetini tek başına kaynak sayma.
- **Simon Willison** (simonwillison.net) — model sürümleri ve geliştirici araçları için.
- **TestingCatalog** (testingcatalog.com) — yaklaşan/gizli ürün özellikleri için.
- **The Decoder** (the-decoder.com) — Avrupa bakışı, araştırma haberleri.
- **TechCrunch AI**, **The Verge AI** — ürün ve şirket haberleri.
- **Hacker News** ön sayfası (news.ycombinator.com) — geliştiricilerin ilgisini çeken sürümler.
- **Hugging Face trending modeller** (huggingface.co/models?sort=trending) — açık ağırlıklı yeni modeller.
- **GitHub trending** (github.com/trending) — yeni araçlar; yıldız sayıları her zaman API'den alınır.

## 3. Haftalık keşif kaynakları (yalnızca keşif çalışmasında)

Amaç: sabit listenin kaçırdığı gelişmeleri bulmak.

- Haftalık özetler: "AI news this week" araması; en az üç farklı yayının (ör. MarketingProfs AI Update, AI Weekly, Import AI, Last Week in AI, Ben's Bites) haftalık sayısı.
- Çin ekosistemi: SCMP Tech, 36Kr English, TechNode, Synced (syncedreview.com).
- Araştırma: Hugging Face Daily Papers, arXiv'de haftanın çok konuşulan makaleleri.
- Topluluk: r/LocalLLaMA ve r/singularity'nin haftalık en çok oylanan gönderileri (WebSearch ile), Hacker News haftalık en iyiler.
- Türkçe: Türkiye'de yapay zekâ haberleri (Webrazzi, ShiftDelete AI bölümü) — Türkiye'ye özel düzenleme ve ürün haberleri için.

## 4. Kaynak performans notları

Keşif çalışması, sabit listenin kaçırdığı bir gelişmeyi bulduğunda buraya bir satır ekler: tarih, kaçırılan gelişme, onu yakalayan kaynak. Aynı kaynak iki ayrı keşifte kaçırılan gelişme yakalarsa, o kaynak 2. bölüme (her çalışmada zorunlu) taşınır.

- 2026-12-22 (ilk keşif): Pluto Security'nin VS Code türevi yapay zekâ IDE'lerindeki "klasörü aç, kod çalışsın" bulgusu (21 Aralık) — yakalayan: AI Daily (daily.rclabs.in; sabit listede yok). TechCrunch ve The Decoder'ın taranan sayfalarında görmedim. Sayaç: AI Daily 1.
- 2026-12-22 (ilk keşif): Gemini Helium (18 Aralık), Gemini Titanium (16 Aralık), Anthropic'in 18 Aralık "araştırma güvenceleri" duyurusu, Thinking Machines TinkerBench (18 Aralık) ve Tencent Hy sayfasındaki Hy Image 3.5 / matematik çalışması — bunlar sabit listedeki laboratuvar sayfalarında zaten vardı; önceki çalışmada taranmadığı için 19 Aralık raporunda yer almamıştı. Kaynak değişikliği gerekmiyor, yalnızca "her çalışmada gerçekten tara" disiplini.
- 2026-12-22: The Independent AI (theindependentai.com) sabit listede yok; sayfaları açılmadı (istemci hatası), yalnızca arama özetinde başlıklar görüldü (JFrog/skills.sh, OpenHands satın alması gibi birincil kaynağı bulunamayan iddialar). Güvenilirlik düşük; listeye alma.
- 2026-12-22: The Neuron günlük sayfaları (theneuron.ai/digest/...) 20–22 Aralık için istemci hatası verdi; alan adıyla sınırlı arama theneuron.ai/news ve /newsletter sayfalarını buldu. Bu adresler günlük sayfa yerine kullanılabilir.
- 2026-12-31 (ikinci keşif): 28 Aralık raporunda eksik kalan altı gelişme bulundu. (1) Mistral'in Vibe kum havuzu güvenlik olayı (27 Aralık açıklaması): mistral.ai/news'te yazı yok; yakalayan: aienews.org günlük özeti ve AI News Brief, sonra BleepingComputer, The Next Web ve AFP ile doğrulandı. (2) Çin'in 81 maddelik taslak yapay zekâ yasası (28 Aralık): yakalayan: riorundown (Substack günlük özeti), China Daily ve Global Times ile doğrulandı. (3) Trump'ın çip ihracat yasasını imzalamadan yasalaşmasına izin vermesi (27 Aralık): yakalayan: AI News Brief ve AI Affairs. (4) Singapur'da Megaspeed suçlaması (28 Aralık): yakalayan: AIENEWS özeti ve dailyai.report. (5) DeepSeek Search API'ye görsel arama (25 Aralık): api-docs.deepseek.com/updates sabit listede zaten vardı; 28 Aralık çalışmasında bakılmamıştı, kaynak değişikliği gerekmiyor. (6) Tencent Hy4.1 flash (23–24 Aralık): yakalayan: Hugging Face trend listesi (sabit listede). Sayaçlar: AI News Brief (ai-news-brief.info) 1, AI Affairs (aiaffairs.com) 1, AIENEWS (aienews.org) 1, riorundown 1; AI Daily (daily.rclabs.in) bu keşifte yeni bir kaçırılan gelişme yakalamadı, sayacı 1 kaldı. Aynı kaynak iki keşifte kaçırılan gelişme yakalarsa sabit listeye taşınacak.
- 2026-12-31: Türkçe kaynaklar (Webrazzi, ShiftDelete) pencere içindeki büyük gelişmeleri (Umber Finch, Meclis oturumu) zaten yakalıyordu; Webrazzi'nin 30 Aralık haberi Meclis oturumunun komite duyurusuna ve Politico'ya bağlantı verdiği için yararlı bir ikinci kaynak.
- 2026-12-31: Sayfa erişimi notları. z.ai/blog yine istemci hatası verdi; qwen.ai/blog, hunyuan.tencent.com ve perplexity.ai/hub yalnızca meta veri ya da eski içerik döndürdü, bu yüzden ilgili laboratuvarlar için alan adıyla sınırlı arama ve The Decoder kullanıldı. blogs.nvidia.com ve minimax.io/news sayfalarının önbellek kopyaları Ekim tarihliydi. x.ai/news hâlâ spacexsi.com/news adresine yönleniyor (yeni sayfa Eylül–Ekim'den yeni duyuru göstermiyor). daily.rclabs.in günlük sayfası istemci hatası verdi. The Neuron'un günlük digest sayfaları yerine alan adıyla sınırlı arama sonuçlarındaki makaleler kullanıldı.

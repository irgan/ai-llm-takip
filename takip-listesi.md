# AI/LLM Takip Listesi

Bu dosya AI/LLM özeti otomasyonunun KALICI DURUM dosyasıdır. Her rapor çalışmasında okunur, güncellenir ve AYNI YOLA (`takip-listesi.md`) yazılır. Git commit geçmişi sayesinde her çalışmanın değişimi diff olarak görülebilir.

Raporlar ayrı dosyalardır: `raporlar/YYYY-AA-GG.md`. Bu dosya rapor değil, takip durumudur. Görev talimatının referans kopyası: `gorev-talimati.md`. Talimatla bu dosya çelişirse BU DOSYADAKİ kural geçerlidir.

## Çalışma Ritmi

- **Tetikleme:** Zamanlayıcı HER GÜN 09:00'da (İstanbul) tetiklenir. Rapor 3 günde bir üretilir. Geçerlilik başlangıcı 2026-10-17; öncesi haftalıktı (2026-08-17 – 2026-10-12).
- **Kapı (görev ADIM 0):** `raporlar/` klasöründeki en son tarihli dosyadan bu yana 3 gün geçmediyse çalışma hiçbir şey yazmadan biter. Bu dosya kapı günlerinde DEĞİŞMEZ; "Son kontrol" de güncellenmez.
- **`raporlar/` klasöründe yalnızca `YYYY-AA-GG.md` dosyaları bulunur.** Başka dosya (taslak, not, alt klasör) konulmaz; kapı en son tarihi bu dosya adlarından okur.
- **GitHub erişilemezse:** Kapı tarihle çalışır. 2026-10-17'den bu yana geçen gün sayısı 3'e tam bölünen günlerde degrade rapor üretilir, bu dosya güncellenmez.
- **Tarama penceresi:** en son rapor dosyasının tarihinden sonraki gün → çalışma günü (dahil). Normalde 3 gün. Çalışma kaçarsa ya da yarıda kalırsa pencere son rapora kadar genişler, arada boşluk bırakılmaz; bu durum raporun kısıt notunda belirtilir.
- **Rapor dosyası:** `raporlar/YYYY-AA-GG.md`, ad çalışma tarihidir. Aynı gün o adla bir rapor zaten varsa (yalnızca elle tetiklemede olur) üzerine YAZILMAZ: mevcut rapor yeni bulgularla güncellenir ve kısıt notuna "aynı gün ikinci çalışma" eklenir.
- **Başlık formatı:** `# AI/LLM Özeti — GG Ay YYYY (pencere: GG–GG Ay)`. Bölüm yapısı değişmez: 1. Haberler · 2. Yeni Araçlar · 3. Dikkat Çekici GitHub Repoları · 4. AI ile Çalışma Yöntemleri · 5. Önceki Konularda Gelişmeler. (2026-10-12 ve öncesi raporların başlığı "Haftalık Özet"tir; değiştirilmez.)
- **Kısa pencere:** Bölümlerin boş kalması normaldir. Boşluk doldurmak için zayıf haber eklenmez; "Bu dönemde kayda değer gelişme yok" yazılır.
- **GitHub repo taraması (#24):** `created:` filtresi rapor penceresiyle aynıdır.
- **Bekleyen notlar:** Bir konuda "BEKLEYEN NOT" varsa, sonraki rapor çalışması onu birincil kaynaktan doğrulayıp normal kayıt olarak işler ve notu siler. Doğrulanamazsa "doğrulanamadı, kaldırıldı" diye kapatılır.

## Kurallar

- Yeni bahsedilen her önemli konu buraya bir madde olarak eklenir (ilk görülme = son güncelleme = son kontrol = bugün). Bir çalışmada 0-3 yeni konu makuldür; fazlası mevcut konularla eşleştirilir.
- Gerçek bir gelişme olduğunda "Son güncelleme" değişir ve günlüğe tarihli not eklenir.
- ⚠️ Gelişme yoksa günlüğe satır EKLENMEZ. Yalnızca konu başlığındaki "Son kontrol" tarihi güncellenir. "Son güncelleme" DEĞİŞMEZ; arşivleme buna bağlıdır.
- **Yalnızca yıldız büyümesi gerçek gelişme sayılmaz** ve "Son güncelleme"yi değiştirmez. Yıldızlar raporda her çalışmada verilir. Takip listesine son yıldız kaydından bu yana ≥7 gün geçtiyse, tek satır olarak (`(yıldız, tarih)` etiketiyle) yazılır. Önceki kayda göre ±%25'i aşan değişim anomali sayılır ve hemen yazılır.
- Yıldız yüzdeleri bir önceki rapordaki değere göre hesaplanır ve karşılaştırma aralığı belirtilir (ör. "3 günde +%2,1").
- "Son güncelleme"si 21+ gün eskiyen konu "Arşivlenmiş Konular"a taşınır (her rapor çalışmasında kontrol edilir). Arşivdeki konu yeniden gündeme gelirse Aktif'e döner. Arşivdeki konulara gelişme yoksa satır eklenmez.
- Sayısal iddialar (yıldız, parametre, benchmark, fiyat) yalnızca birincil kaynaktan/API'den alınır. GitHub yıldızları yalnızca `stargazers_count`'tan alınır.
- **Sıkıştırma:** YALNIZCA dosya 25 KB'ı aştığında yapılır. Her konuda son 3 günlük kayıt bırakılır, öncesi konunun "Özet" satırına eklenir; #24'te tarama başına en fazla 5 repo tutulur (tam liste raporda); "Değişiklik Geçmişi"nde son 10 satır bırakılır, öncesi tek bir "bkz. git geçmişi" satırına indirilir. Hedef: sıkıştırma sonrası ≤20 KB (her çalışmada tekrar sıkıştırmayı önler).
- Kısaltmalar: K1 = doğrulanamadı/alınmadı, K2 = kaynağa erişilemedi, K3 = geriye dönük fark edildi.
- Geriye dönük üretilen raporlarda geçmiş tarihli yıldız verisi alınamaz. Yıldızlar üretim günü itibarıyla verilir ve bu kayıtta belirtilir.

## Aktif Takip Listesi

### 2. Anthropic modelleri, ürünleri ve kurumsal gelişmeler (Claude 5.5; Fable/Mythos 5.2; Duet; Ship; IPO; "Pace the Frontier")
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (07-27/11-22): 5.5 ailesi Opus $4/$20, Sonnet $2/$10, Haiku $0,10/$0,50; Cowork; Duet (#33); Personal Finance; Fable/Mythos 5.2 (9 Kasım; $8/$40); […]
  - 2026-11-28 (🟡): İkincil: Stainless satın alımı (>$300M; Economic Times, 26 Kasım). API'nin Claude ile Rust'a taşınması (CPU −%70; The Neuron). […]
  - 2026-12-01 (🟢): Birincil (darioamodei.com, "We Must Pace the Frontier, Part 2", 30 Kasım): yeni frontier modellerin genel sürümü, yanlış kullanım […]
  - 2026-12-04 (🟡): Birincil (anthropic.com, 2 Aralık): ortak PQC geçiş bildirisi — Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle (9 imzacı), NIST PQC standartlarına "mümkün olan en kısa sürede" geçiş çağrısını destekliyor (sayfada NSA yok; "NSA bildirimi" ikincil: Guardian). Nextgov (1 Aralık): 4 makale yayımlandı, pratik tehdit yok; Temsilciler 30 Kasım'da gizli brifing istedi. İkincil: AWS Claude'u AI Factories/Bedrock ile şirket içine getiriyor; Claude Apple Watch'ta; Berkeley FrontierCS 2: Opus 5.5 48 görevin 28'inde orijinali geçti, Gemini 4 Carbon/Argon 26, Sonnet 5.5 24 (BAIR açılmadı).

### 3. Gemini ailesi ve Google DeepMind (Gemini 4 Argon/Carbon/Hydrogen/Neon, Genie 4, Orchestrator, TPU 8, Gemini for Mac)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif (09-28 arşivlendi, 10-05 geri döndü)
- Özet (07-27/11-19): Argon GA 13 Ekim; Genie 4; Omni 1.2 Flash; TPU 8tx/8i Max; Carbon (10 Kasım; $4/$20); Decisions API; AlphaGenome 2; Hydrogen (12 Kasım; AA 51); […]
  - 2026-11-22 (🟡): K3 (19 Kasım): Genie 4 Gemini API'de (720p, 24 fps, SynthID). İkincil: Gemini for Mac; Mirror Dimension; Suncatcher 2029.
  - 2026-12-01 (⚪): İkincil (dev.to ← AI Studio changelog; changelog açılmadı): Argon/Carbon tanıtım fiyatı 30 Kasım'da bitti, 1 Aralık'tan itibaren $ […]
  - 2026-12-04 (⚪): İkincil: Gemini 4 Live + Gemini 4 Live Translate duyuruldu (AI Weekly; ayrıntı alınamadı; TestingCatalog API'de çeviri modeli diyor, Google onaylamadı). Google CellGemma açık modeli (Gemma 4 E4B tabanlı; The Neuron). Google'ın 2027'de kişisel Search ajanı planladığı bildirildi (The Decoder; iç strateji belgesi, resmi değil).

### 6. Qwen serisi (Alibaba: 3.8, QwenWork, Qwen 4, Qwen4-Max)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-11-19 | Son kontrol: 2026-12-04 | Durum: Aktif (10-20 arşivlendi, 11-01 geri döndü)
- Özet (07-27/11-04): 3.8 ailesi, QwenWork; Qwen 4 duyurusu (22 Eyl); Apple–Alibaba (ikincil).
  - 2026-11-13 (🟢): Qwen4-Max-Preview (11 Kasım) — 1M bağlam; yalnızca Token Plan.
  - 2026-11-19 (🟢): K3 (16 Kasım): Qwen4-Max — 2,4T / 71B aktif, 1M; $1,5/$4,5; kapalı ağırlık.

### 12. AI ajan güvenlik açıkları ve savunma araçları
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (08-07/11-22): CISA 12 framework RCE; Cursor CVE'leri; CVE-2026-82533 (dsh); Archon; OpenCode ihlali; sahte AGENTS.md npm; Claude Code sır sızıntısı (Apiiro); […]
  - 2026-11-28 (🟡): İkincil (The Decoder ← The Neuron, 26 Kasım): Microsoft ARTEX'i belgeledi (devlet destekli saldırganlar, Temmuz'dan beri). […]
  - 2026-12-01 (🟡): İkincil (AI Weekly ← Axios, 30 Kasım; FBI sayfası açılmadı): FBI "Countershift" — 90 günlük kampanya (1 Mart 2027'ye dek), 55 saha […]
  - 2026-12-04 (🟡): İkincil (The Register ← AI Weekly): CISA ajan tabanlı saldırı çerçevelerini (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI) federal/yerel/kritik altyapıya karşı "çok sayıda olayda" gördüğünü söyledi. Perplexity 2 Aralık postmortem: iki hafta süren otonom ajan, Cairn ile Amazon Bedrock anahtarı aradı; 2 Kasım'da 13 dakikada ~48.000 istek (TechCrunch ← AI Weekly; birincil açılmadı).

### 13. DeepSeek V4-Pro / V4.1-Flash + Harness (dsh) + superagent
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-11-16 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (08-07/11-10): V4-Pro GA; dsh; V4.1-Flash-1017 (MIT, 763B, 1M); Search/Fetch API; superagent prototipi (31 Ekim).
  - 2026-11-16 (⚪): K3 (13 Kasım): flash'ta web arama/dosya/URL; Search, OCR, ASR, TTS API'leri.
  - 2026-11-28 (yıldız, 28 Kasım): harness 288.134 (19 Kasım: 283.801); superagent yenilenmedi.
  - Not (1 Aralık): Kelly Abbott bülteni "DeepSeek-V4 30 Kasım'da açık kaynaklandı" diyor; birincil kaynak yok, V4 önizlemesi Nisan'dan beri var → doğrulanamadı, gelişme sayılmadı (K1).

### 24. Yeni GitHub AI/agent repoları (her rapor çalışmasında tarama)
- İlk görülme: 2026-08-10 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (08-10/11-28): taramalar raporlarda. ⚠️ Tekrarlayan desenler: sahte "free model"/sürüm, korsan installer, hile, muse.ai kayıt araçları, sahte yıldız ağları. […]
  - 2026-12-01 (🟡, 29 Kasım–1 Aralık; 140 sonuç): ⚠️ En üst sıralar yine sahte yıldız ağı: 230–619 yıldızlı, 5–18 fork'lu, aynı şablon açıklamalı "…-p […]
  - 2026-12-04 (🟡, 2–4 Aralık; 15 sonuç): ⚠️ 4 Aralık 00:15'te açılan, 154–155 fork / 208–211 yıldızlı aynı şablonlu "Community fork of …" repoları (claude-mem-plus, kiri-agent-extended, orca-community vb.) = eşgüdümlü sahte yıldız ağı; "portable installer" Upscayl/ComfyUI kopyaları (214 ⭐) ⚠️; RX-003/g1-multiline-research (508 ⭐, 286 fork) Google One abonelik suistimali notları ⚠️. Anlamlı: wrong-nebula/forma (5.814 ⭐, 467 fork; Rust "headless Blender", MCP; hızlı büyüme doğrulanamadı), zapflow (327), browser-pilot (160).

### 26. OpenAI GPT-6 ailesi ve ürünleri (Astra / Sol / Luna / Terra / Rosalind / Cyber / 6.2, Dots, Space, Wallet)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (07-27/11-22): GPT-6 Astra ($10/$50), Sol ($2/$10), Luna; DevDay: Dots, 6.1 Sol, Space, Agents API; Terra; Rosalind; GPT-6 Cyber; Businesses; Wallet (#45); […]
  - 2026-11-28 (🟡): Faturalama hatası düzeltildi (26 Kasım; The Neuron ← OpenAI): Astra limitlerine %40, Sol'a %25 daha hızlı ulaşılıyor; […]
  - 2026-12-01 (🟡): İkincil (TechThrum ← Kelly Abbott): Agent Builder, Evals paneli/API ve Prompts API kapatıldı (önceden duyurulmuş takvim). […]
  - 2026-12-04 (🟡): Birincil (openai.com, 2 Aralık): Dots Plus'ta dünya çapında (EEA/UK/İsviçre dahil), Pro/Business; Enterprise'da varsayılan açık, 13 Ocak 2027'ye dek ücretsiz, faturalama 14 Ocak; Wallet ABD Plus/Pro. Salesforce ortaklığı genişledi (beta eklenti; Salesforce'a ChatGPT Enterprise + Codex). İkincil: Neptune.ai alımı (<$400M hisse; AI Weekly); Apple, OpenAI'ın ≥481 ticari sır çaldığını iddia ediyor (BI ← Neuron; kanıtlanmadı).

### 28. Meta Muse ailesi (Spark, Code, ajan uygulaması, Wonder, Spark Open, Ember, Charm)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (07-27/11-10): Muse Spark 1.3; ajan uygulaması (8 Eyl); Wonder ($4/$20); Spark Open (#35); Ember (9 Kasım; $0,10/$0,50).
  - 2026-11-22 (🟡): K3 (19 Kasım; TechCrunch ← Reuters): çalışan testlerinde konuşma karışması/gizli veri görünmesi.
  - 2026-11-25 (🟡): Muse Instagram DM'lerinde (24 Kasım; TechCrunch) — ABD, CA, MX, JP, SG.
  - 2026-12-04 (⚪): İkincil (CNBC ← The Neuron): Muse Charm $299, Verizon 5G planıyla; Mercedes MB.OS ile Meta gözlük ses entegrasyonu planı.

### 29. Mistral AI (Series D, Large 4, CERN Flare, Studio, Multimodal Embed)
- İlk görülme: 2026-09-14 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif (10-05 arşivlendi, 10-12 geri döndü)
- Özet (09-14/11-07): 3 milyar € Series D; Large 4 preview (6 Ekim) ve açık ağırlık (29 Ekim; 1T/52B aktif; $0,70/$2,10); CERN "Flare"; Studio genişletmesi (5 Kasım).
  - 2026-11-28 (⚪): K3 (24 Kasım; ikincil, Distill): Singapur bölge merkezi.
  - 2026-12-01 (🟡): Birincil (mistral.ai, 30 Kasım): Mistral Multimodal Embed ("Clipstral") — 1,24B, Apache 2.0, görsel/video/çok dilli metin için ort […]
  - 2026-12-04 (🟡): Birincil liste (mistral.ai/news, yalnızca başlıklar): Crash Dynamics (3 Aralık; "Forged" ailesinden fizik temel modeli); Keyrings/TextOrca filigran + içerik doğrulama yazıları (2 Aralık); Z.ai GLM-5.4 Mistral Cloud'da ilk gün (2 Aralık) → #32. Ayrıntı/sayı açılmadı (K1).

### 30. Grok (xAI / SpaceXSI) ve Grok Build — 4.8; deepfake davaları
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-04 | Durum: Aktif (10-20 arşivlendi, 11-16 geri döndü)
  - 2026-11-16 (⚪): İkincil: Grok 4.8 "soft rollout" (13 Kasım); model kartı/API yok.
  - 2026-11-25 (🟡): İkincil (CNBC açılmadı, K2; 23 Kasım): Oregon ve Virginia, Grok'un rıza dışı cinsel görselleri nedeniyle SpaceX ve bağlı şirketler […]
  - 2026-12-01 (🟡): Birincil (grok.com, 30 Kasım): "Cursor is now Grok Build" — SpaceX'in Cursor satın alması Ağustos'ta tamamlanmış; Cursor masaüstü uygulaması Grok Build masaüstü uygulaması oldu, Grok Build TUI Cursor'ın ajan altyapısı + üçüncü taraf modellerle yoldaş terminal ürünü; […]

### 32. Z.ai (Zhipu) ZCode ve GLM modelleri
- İlk görülme: 2026-09-21 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif (11-04 arşivlendi, 11-25 geri döndü)
- Özet (09-21/10-12): ZCode, GLM dikey modelleri. Yıldız (4 Kasım): 8.461. GLM-5.4 (23 Kasım; TechNode): ilk "Loop Transformer", görsel, 1M; Coding Plan.
  - 2026-11-28 (⚪): İkincil (Reuters 26 Kasım ← The Neuron/Distill): bir sonraki amiral gemisi (Distill: GLM-5.5) takvimin gerisinde; […]
  - 2026-12-04 (🟡): Mistral listesi (2 Aralık): GLM-5.4 — görsel girdi, 1M bağlam (ikincil; z.ai sayfası açılmadı).

### 33. Always-on kişisel/iş ajanları (Dots, Muse, Space, Duet, Teammates, Genie, Apple)
- İlk görülme: 2026-10-05 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (10-05/11-13): OpenAI Dots (29 Eylül); Claude Duet (21 Ekim); Perplexity Teammates; ByteDance ajanı; Databricks Genie always-on; n8n Nod.
  - 2026-11-22 (⚪): İkincil (K3): Apple bilgisayar kontrol eden ajan (Bloomberg); Gemini for Mac.
  - 2026-11-28 (⚪): K3 (25 Kasım; ikincil): Claude Duet Hindistan, Endonezya, Brezilya, Japonya'da.
  - 2026-12-04 (⚪): Dots Plus'a açıldı → #26.

### 34. Frontier güvenlik olayları ve düzenleyici yanıt
- İlk görülme: 2026-09-28 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (09-28/11-22): OpenAI eğitim duraklaması; SI Force, FTC; METR AECI; NY RAISE (1 Ocak 2027); AB 2026/2487 sandbox; Oregon AG – OpenAI; STK tedbir davası; […]
  - 2026-11-28 (⚪): Guardian (26 Kasım): İngiltere ve Galler'de ≥25 mahkeme davasında bildirilmeyen AI kullanımı. […]
  - 2026-12-01 (🟢): Birincil (darioamodei.com, 30 Kasım): Amodei'nin 5 yasal ilkesi — risk değerlendirmesi, test/denetim, çalışan benzeri erişimli göm […]
  - 2026-12-04 (🟡): Birincil (openai.com, 3 Aralık): "How we measure alignment" — statik değerlendirme, eğitim/dağıtım izleme ve yapay zekâ ajanlarıyla çekişmeli denetim; her birinin sınırı var, birlikte daha güçlü kanıt. İkincil (Guardian ← AI Weekly): Sanders 2 Aralık Senato konuşmasında AI'ı "ulusal acil durum" ilan etti, ileri AI'da yasal duraklama istedi. Ortak PQC bildirisi → #2.

### 35. ABD açık/lisanslı ağırlık yarışı (Muse Spark Open, Beam, MAI-Base-2, Inkling 2)
- İlk görülme: 2026-10-17 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (10-17/11-07): Reflection Beam (501B/23B, Apache 2.0), MAI-Base-2, Muse Spark Open; Inkling 2 Small (594B/17B).
  - 2026-11-16 (🟡): K3: `thinkingmachines/Inkling-2-Small` HF'de; AA Index 31.
  - 2026-11-25 (🟢): K3 (20 Kasım; thinkingmachines.ai): Inkling 2 Mini — döngülü MoE, 26,4B / 3,4B aktif, 1M, Apache 2.0, ~20 GB; […]
  - 2026-12-04 (🟡): İkincil: Amazon Ergo (açık ağırlıklı kodlama/ajan modeli; Bedrock'ta 400+ token/s, $1/$3 per M; The Neuron; Amazon sayfası açılmadı). Nvidia Nemotron 4 (Ultra/Super/Lightning; Super 2027 başı). Ai2 DR Tulu 2 (4B açık araştırma ajanı; 10 testin 9'unda açık ajanlar arasında en iyi — Ai2 iddiası). Lumine2 10B açık oyun ajanı (Qwen3.5-9B tabanlı).

### 37. AI destekli zafiyet keşfi (PHP2Shell, Node2Shell, GPT-6 Cyber, Mythos 5.2)
- İlk görülme: 2026-10-23 | Son güncelleme: 2026-11-19 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (10-23/11-10): PHP2Shell CVE'leri; php2shell-checker; Node2Shell (CVSS 9,2); GPT-6 Cyber; Mythos 5.2 CVE Rediscovery %89,6.
  - 2026-11-19 (🟡): GPT-6.2 siber "Critical". İkincil: Calif AI Java açığı; Reflection Laser.
  - 2026-11-22 (yıldız, 22 Kasım): php2shell-checker 1.477.
  - 2026-12-01 (yıldız, 1 Aralık): php2shell-checker 1.474.

### 38. Kimi (Moonshot) — K3.1 Pro
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-04 | Durum: Aktif (08-31 arşivlendi, 10-26 geri döndü)
- Özet (07-27/11-22): K3.1 Pro (23 Ekim); ağırlıklar 2,8T / 104B aktif, özel lisans; biyoloji/kimya/ilaç araştırması; Endonezya $150M Nvidia anlaşması iptal (ikincil).
  - 2026-11-28 (⚪): İkincil (Reuters ← The Neuron, 26 Kasım): Moonshot, çip erişimi kaybederse büyük sürümler arası sürenin 6 aydan 1 yıla çıkabileceğini bekliyor. Together AI: Kimi-K3.1-Pro'dan ~1.000 çeviriyle Qwen3.8-27B'nin Lao/Tayca karışıklığı giderildi.

### 39. AI ile matematik/bilim keşif ve biçimsel doğrulama (RH, Navier–Stokes, ω=9/4, CFSG, FLT, kuantum, protein, kafes kriptografisi)
- İlk görülme: 2026-10-29 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (10-29/11-25): OpenAI ETH, Yang–Mills (Lean); Axiom CFSG; Fable 5.2 FLT (Anthropic iddiası); AlphaProof Code; /teamwork-LEAP Weil sanıları; […]
  - 2026-11-28 (🟡): ω=9/4 makalesi 111 sayfa; Lean dosyaları yalnızca bölmesiz durum; adı geçen uzman incelemesi yok (25 Kasım; dev.to ← The Neuron). […]
  - 2026-12-01 (🟡): İkincil (AI Weekly ← Wired, 30 Kasım; Wired açılmadı): Anthropic 4 teorik kafes-kriptografi makalesi; […]
  - 2026-12-04 (🟡): İkincil (SciAm ← The Neuron, 2 Aralık): OpenAI matris çarpımı üsteli ω'nın tam 2,25 (=9/4) olduğunu iddia ediyor — kuramsal alt sınır, inceleme gerekli; SciAm açılmadı. Nextgov (1 Aralık) kafes-kriptografi makalelerinin yayımlandığını doğruladı (çelişki kapandı); pratik tehdit yok.

### 42. AI veri merkezi, enerji ve piyasa etkisi (Nvidia liderlik krizi ve ihracat uyumu dahil)
- İlk görülme: 2026-11-07 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
- Özet (11-07/11-25): yerel veri merkezi kısıtları; EIA rekor talep; Huang ayrıldı (15 Kasım), CEO olarak döndü (23 Kasım; nvidianews); […]
  - 2026-11-28 (🟢): İkincil (Bloomberg 27 Kasım): Blackwell çipleri Şanghay'da Alice Huang bağlantılı sahada bulundu; […]
  - 2026-12-01 (🟢): Birincil (nvidianews.nvidia.com, 30 Kasım): Nvidia genişletilmiş ihracat-uyum programı — gayriresmî ABD dışı neocloud sağlayıcılar […]
  - 2026-12-04 (🟢): Birincil (NYT ← GV Wire; HotHardware, 1 Aralık): Huang 1 Aralık'ta iki Meclis komitesiyle kapalı görüşmede "yasa çiğnemedik" dedi, Megaspeed'in "bildiği kadarıyla" çip yönlendirmediğini söyledi. İkincil (Bloomberg ← AI Weekly): Rep. Meeks, Huang'ın yeminli ifadede bazı çiplerin Çin'e yönlendirildiğini kabul ettiğini söyledi (hazır metinle çelişiyor; doğrulanamadı). 3 Aralık Senato Bankacılık oturumunun yapıldığı/içeriği DOĞRULANAMADI (K1). İkincil: A800'lerle eğitilen Çinli uydu modeli İran bağlantılı operatöre satıldı (CNBC ← AI Weekly); Nvidia+SpaceX Kyber Galaxy (ilk fırlatma 2027); Google Georgia $17B.

### 44. MiniMax H3 ailesi
- İlk görülme: 2026-08-31 öncesi | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-04 | Durum: Aktif (08-31 arşivlendi, 11-13 geri döndü)
  - 2026-11-13 (🟡): MiniMax H3-Image (11 Kasım) — açık ağırlık; lisans adı yok.
  - 2026-11-28 (🟡): İkincil (26 Kasım): Apple, MiniMax'in Talkie sohbet botunu dünya genelinde kaldırdı (Seeking Alpha ← Distill); Dragos/HD Moore çalışmasında AI isteklerindeki özel bağlantıların yetkisizce açılması (Reuters ← The Neuron).

### 45. Ajan ödemeleri ve kişisel finans (ChatGPT Wallet, Gemini/AI Mode + Google Wallet, Claude Personal Finance)
- İlk görülme: 2026-11-16 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
  - 2026-11-16 (🟡) — İLK TAKİP: K3: Gemini + Google Wallet (salt-okunur, Plaid). İkincil: ChatGPT Wallet.
  - 2026-11-25 (⚪): İkincil (TechCrunch, 23 Kasım): Google AI Mode'a Drive ve salt-okunur Wallet bağlantısı.
  - 2026-12-04 (⚪): OpenAI Dots ile ABD Plus kullanıcıları ChatGPT Wallet ile satın alma yapabiliyor (openai.com, 2 Aralık).

### 46. Tencent Hunyuan Hy4 ailesi
- İlk görülme: 2026-11-22 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-04 | Durum: Aktif
  - 2026-11-22 (🟡) — İLK TAKİP: K3 (18 Kasım): Hy4 Flash — ~224B / ~12B aktif, 1M, metin+görsel; "Tencent Hy License".
  - 2026-11-28 (🟡): İkincil (X ← The Neuron): DFly2 açık kaynak hızlandırıcı — firma iddiası: Hy4 Flash ajan görevlerinde 4,2×, DeepSeek-V4.1-Flash'ta (64K) %81'e kadar.

### 47. Çin'de yerli çiple eğitilen / çip kısıtı altındaki modeller (Xing4.1)
- İlk görülme: 2026-12-01 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-04 | Durum: Aktif
  - 2026-12-01 (⚪) — İLK TAKİP: İkincil (Sam on AI; Hugging Face model kartı açılmadı): Xing4.1-Preview (açık ağırlık, 285B / 17B aktif, 1M) 8.192 Huawei Ascend 910C üzerinde MindSpore ile eğitilmiş; geliştirici China Telecom (model kartı) mı China Mobile (The Register) mi — çelişkili; bağımsız benchmark yok (K1). Bağlam: #32/#38 çip kısıtı gecikmeleri.

### 48. Model-bağımsız ajan harness'leri (Freehand, DSH)
- İlk görülme: 2026-12-04 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-04 | Durum: Aktif
  - 2026-12-04 (⚪): İkincil (AI Weekly ← Hugging Face): Microsoft Research Freehand — ~200 kelimelik genel amaçlı harness (kabuk, hafıza, "sayaç"); 11/11 ortamda her modelin kendi harness'ini geçti, +5,1 puan, %49 düşük maliyet. Makale/yıldız açılmadı (K1).

## Arşivlenmiş Konular

(Geri dönüş olmadıkça satır eklenmez. Tam geçmiş git commit'lerinde.)

- **REA (Reverse Engineer Anything) ekosistemi [#43]** — İlk 11-13 | Son güncelleme 11-13 | Arşiv 12-04. Son yıldızlar (4 Aralık): rea 488.784, leanrea 5.345, REA-Prompts 4.572.
- **AI imza/watermark temizleme araçları ve filigran tartışması [#25]** — İlk 08-17 | Son güncelleme 11-04 | Arşiv 11-25. Anthropic metin filigranı (3 Kasım). Son yıldız (1 Aralık): watermarks-remover 29.316.
- **Meituan LongCat model ailesi [#41]** — İlk 11-04 | Son güncelleme 11-04 | Arşiv 11-25. LongCat-2.5 Preview (2 Kasım) — 1,6T / ~48B aktif; açık ağırlık yok.
- **AI eğitim tercihi sinyali / yayıncı opt-out standardı [#40]** — İlk 11-01 | Son güncelleme 11-01 | Arşiv 11-22. OpenAI, Google, Microsoft, Anthropic ortak sinyal (30 Ekim); IETF `draft-kelley-aipref-training-preference-signal`; Microsoft'ta 1 Şubat 2027.
- **TypeSafe AI — Jev / "System One Models" [#31]** — İlk 09-21 | Son güncelleme 10-26 | Arşiv 11-16. Jev 1.14.0 (14 Ekim); 24 Ekim veri sızıntısı.
- **Vercel fx / libfx / fx0 [#27]** — İlk 08-24 | Son güncelleme 10-20 | Arşiv 11-10. Son yıldızlar (10 Kasım): fx 3.801, fx0 431.
- **AB AI Act uygulama takvimi ve standartları [#36]** — İlk 08-07 | Son güncelleme 10-20 | Arşiv 11-10. EN 18286:2026 (19 Ekim).
- **Prime Agent (Prime Intellect) [#17]** — İlk 08-08 | Son güncelleme 10-12 | Arşiv 11-04. Son yıldız (4 Kasım): 22.557.
- **AI ajan mimarisi/hafıza yaklaşımları [#20]** — Son güncelleme 10-12 | Arşiv 11-04. Yıldız (4 Kasım): agent-memory 4.303.
- **Yerel/açık kaynak Cowork alternatifleri [#22]** — Son güncelleme 10-05 | Arşiv 10-26. Yıldız (26 Ekim): eigent 15.662, OpenDots 6.013.
- **Eski arşiv (tek satır):** Anthropic Cowork (09-21; #2), Salesforce Slackbot/Claudeforce (09-21), ChatGPT for Work & GPT-Live (08-17), OptMem (08-17), Sakana Fugu-Cyber (08-17), x402 (08-31), Mistral Shieldstral (08-31), DiffusionGemma (08-31; MiniMax H3 kısmı #44), Gemini liderlik değişikliği (09-07).
- **OpenAI Astra (matematik modeli — GPT-6 Astra ile KARIŞTIRILMASIN)** — İlk 08-07 | Son 08-10 | Arşiv 08-31. Yeni matematik iddiaları #39'da.

## Değişiklik Geçmişi

- 2026-08-10 – 2026-11-07: bkz. git geçmişi (08-10 repoya taşındı; 10-16 3 günlük ritim, kapı, "Son kontrol"/yıldız/BEKLEYEN NOT kuralları, `gorev-talimati.md`).
- 2026-11-10 (pencere 8-10 Kasım): 0 yeni konu; 9 güncelleme; 2 arşiv (#27, #36). Sıkıştırma ~26,9 → ~24,5 KB.
- 2026-11-13 (pencere 11-13 Kasım): +1 konu (#43); #44 arşivden döndü; 12 güncelleme; 0 arşiv. Sıkıştırma ~25,3 → ~24,7 KB.
- 2026-11-16 (pencere 14-16 Kasım): +1 konu (#45); #30 arşivden döndü; 11 güncelleme; 1 arşiv (#31). Sıkıştırma.
- 2026-11-19 (pencere 17-19 Kasım): 0 yeni konu; 9 güncelleme; 0 arşiv. Yıldız satırları: #13, #25. Sıkıştırma ~27,6 → ~24,3 KB.
- 2026-11-22 (pencere 20-22 Kasım): +1 konu (#46 Tencent Hy4); 11 güncelleme; 1 arşiv (#40). Ana olay: Alpöge + Claude RH Lean iddiası (#39). Sıkıştırma.
- 2026-11-25 (pencere 23-25 Kasım): 0 yeni konu; #32 arşivden döndü; 12 güncelleme; 2 arşiv (#25, #41). Ana olay: Lean FRO + Mathlib RH onayı (K3); OpenAI ω=9/4. Sıkıştırma ~28,1 → ~21 KB.
- 2026-11-28 (pencere 26-28 Kasım): 0 yeni konu; 13 güncelleme; 0 arşiv. Ana olay: OpenAI–Apple karşı davası; Nvidia ihracat baskısı. Sıkıştırma gerekmedi (~24 KB).
- 2026-12-01 (pencere 29 Kasım–1 Aralık): +1 konu (#47 Xing4.1); 9 güncelleme (#2, #3, #12, #24, #26, #29, #30, #34, #39, #42 — #24 tarama dahil); 0 arşiv. Ana olay: Amodei "Pace the Frontier Part 2" — yeni frontier model sürümler…
- 2026-12-04 (pencere 2–4 Aralık): +1 konu (#48 Freehand harness); 14 güncelleme (#2, #3, #12, #24, #26, #28, #29, #32, #33, #34, #35, #39, #42, #45); 1 arşiv (#43). Ana olay: Nvidia/Huang Kongre ifadeleri (3 Aralık Senato oturumu doğrulanamadı) ve 9 şirketlik ortak PQC bildirisi. Yıldız satırı yok (hepsi <7 gün, anomali yok). K2: aiweekly/Neuron 4 Aralık sayfaları, Amazon Ergo, BAIR, Z.ai, Qwen açılmadı. BEKLEYEN NOT yoktu. Sıkıştırma uygulandı (~35 → ~27 KB; ≤20 KB hedefi tutmadı, sonraki çalışmada konu başına 2 kayıt).

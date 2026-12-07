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
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (07-27/11-22): 5.5 ailesi Opus $4/$20, Sonnet $2/$10, Haiku $0,10/$0,50; Cowork; Duet (#33); Personal Finance; Fable/Mythos 5.2 (9 Kasım; $8/$40); […] (eski kayıtlar: git)
  - 2026-12-04 (🟡): Birincil (anthropic.com, 2 Aralık): ortak PQC geçiş bildirisi — Amazon, Anthropic, Apple, […]
  - 2026-12-07 (🟢): Birincil (anthropic.com ve openai.com, 5 Aralık): Anthropic ve OpenAI ortak bildirisi — iki şirketin araştırmacıları internet şifrelemesinin bir kısmındaki matematiksel zayıflıkları ayrı ayrı buldu; ABD hükümetine bildirildi, […]

### 3. Gemini ailesi ve Google DeepMind (Gemini 4 Argon/Carbon/Hydrogen/Neon, Genie 4, Orchestrator, TPU 8, Gemini for Mac)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif (09-28 arşivlendi, 10-05 geri döndü)
- Özet (07-27/11-19): Argon GA 13 Ekim; Genie 4; Omni 1.2 Flash; TPU 8tx/8i Max; Carbon (10 Kasım; $4/$20); Decisions API; AlphaGenome 2; Hydrogen (12 Kasım; AA 51); […] (eski kayıtlar: git)
  - 2026-12-04 (⚪): İkincil: Gemini 4 Live + Gemini 4 Live Translate duyuruldu (AI Weekly; ayrıntı alınamadı; […]
  - 2026-12-07 (🟡): Birincil (blog.google, 3 Aralık): MedGemma 2 — Gemma 4 tabanlı; 26B MoE (4B aktif) ve cihaz-içi E4B; FHIR kayıtları, klinik skor kodu, kılavuz/PubMed atıfı; MedGemma "10 milyondan fazla" indirme, "1.000'den fazla" türev model. […]

### 6. Qwen serisi (Alibaba: 3.8, QwenWork, Qwen 4, Qwen4-Max)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif (10-20 arşivlendi, 11-01 geri döndü)
- Özet (07-27/11-04): 3.8 ailesi, QwenWork; Qwen 4 duyurusu (22 Eyl); Apple–Alibaba (ikincil). (eski kayıtlar: git)
  - 2026-11-19 (🟢): K3 (16 Kasım): Qwen4-Max — 2,4T / 71B aktif, 1M; $1,5/$4,5; kapalı ağırlık.
  - 2026-12-07 (🟢): K3 (4 Aralık; birincil huggingface.co/blog/qwen4 + model kartı): Qwen 4 on-device ailesi — Qwen4-35B-A3B: ~35B ana, ~3,8B aktif (model kartı 3B diyor; çelişki çözülmedi), ~20,5B n-gram gömme (~56B), metin+görsel+video girişi, 1M […]

### 12. AI ajan güvenlik açıkları ve savunma araçları
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (08-07/11-22): CISA 12 framework RCE; Cursor CVE'leri; CVE-2026-82533 (dsh); Archon; OpenCode ihlali; sahte AGENTS.md npm; Claude Code sır sızıntısı (Apiiro); […] (eski kayıtlar: git)
  - 2026-12-01 (🟡): İkincil (AI Weekly ← Axios, 30 Kasım; FBI sayfası açılmadı): FBI "Countershift" — 90 […]
  - 2026-12-04 (🟡): İkincil (The Register ← AI Weekly): CISA ajan tabanlı saldırı çerçevelerini (ARTEX, […]

### 13. DeepSeek V4-Pro / V4.1-Flash + Harness (dsh) + superagent
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (08-07/11-10): V4-Pro GA; dsh; V4.1-Flash-1017 (MIT, 763B, 1M); Search/Fetch API; superagent prototipi (31 Ekim). (eski kayıtlar: git)
  - 2026-11-28 (yıldız, 28 Kasım): harness 288.134.
  - 2026-12-07 (⚪): İkincil (Bloomberg ← Neuron, 3–4 Aralık; Bloomberg açılmadı): DeepSeek güvenlik gerekçesiyle (siber saldırıda kullanım dahil) gelecekteki açık kaynak sürümleri sınırlayabilir. Yıldız (7 Aralık): deepseek-harness 291.677 (28 Kasım: 288.134, +%1,2).

### 24. Yeni GitHub AI/agent repoları (her rapor çalışmasında tarama)
- İlk görülme: 2026-08-10 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (08-10/11-28): taramalar raporlarda. ⚠️ Tekrarlayan desenler: sahte "free model"/sürüm, korsan installer, hile, muse.ai kayıt araçları, sahte yıldız ağları. […] (eski kayıtlar: git)
  - 2026-12-04 (🟡, 2–4 Aralık; 15 sonuç): ⚠️ 4 Aralık 00:15'te açılan, 154–155 fork / 208–211 yıldızlı aynı […]
  - 2026-12-07 (🟡, 5–7 Aralık; 16 sonuç): ⚠️ wrong-nebula/forma 11.621 ⭐ / 945 fork (4 Aralık: 5.814, +%99,9 → anomali; büyüme nedeni doğrulanamadı). Anlamlı: HKUDS/Game-Anything 1.069, coytx/gora 413, DrCintas/quantum-safe 166 (PQC geçiş becerisi). […]

### 26. OpenAI GPT-6 ailesi ve ürünleri (Astra / Sol / Luna / Terra / Rosalind / Cyber / 6.2, Dots, Space, Wallet)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (07-27/11-22): GPT-6 Astra ($10/$50), Sol ($2/$10), Luna; DevDay: Dots, 6.1 Sol, Space, Agents API; Terra; Rosalind; GPT-6 Cyber; Businesses; Wallet (#45); […] (eski kayıtlar: git)
  - 2026-12-04 (🟡): Birincil (openai.com, 2 Aralık): Dots Plus'ta dünya çapında (EEA/UK/İsviçre dahil), […]
  - 2026-12-07 (🟡): Birincil (openai.com, 5 Aralık): ortak kriptografi bildirisi; ticari/dahili modellerde yeni saldırı geliştirmeyi önleyecek korumalar artırılıyor → #49. Birincil (TechCrunch, 4 Aralık; K3): Apollo Research'ten Alex Meinke, OpenAI'ın bağımsız değerlendirme kapsamını sınırladığını söyledi; Mark Chen "yanlış nitelendirme" dedi. İkincil: yıllık gelir hızı ~$50B, planın ~%20 altı (WSJ ← Neuron). […]

### 28. Meta Muse ailesi (Spark, Code, ajan uygulaması, Wonder, Spark Open, Ember, Charm)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (07-27/11-10): Muse Spark 1.3; ajan uygulaması (8 Eyl); Wonder ($4/$20); Spark Open (#35); Ember (9 Kasım; $0,10/$0,50). (eski kayıtlar: git)
  - 2026-12-04 (⚪): İkincil (CNBC ← The Neuron): Muse Charm $299, Verizon 5G planıyla; Mercedes MB.OS ile […]
  - 2026-12-07 (⚪): İkincil (9to5Google ← Neuron; 3–4 Aralık): Meta akıllı telefon ve saat planlarını Muse Charm'ın karşılanmasının ardından yeniden canlandırıyor.

### 29. Mistral AI (Series D, Large 4, CERN Flare, Studio, Multimodal Embed)
- İlk görülme: 2026-09-14 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif (10-05 arşivlendi, 10-12 geri döndü)
- Özet (09-14/11-07): 3 milyar € Series D; Large 4 preview (6 Ekim) ve açık ağırlık (29 Ekim; 1T/52B aktif; $0,70/$2,10); CERN "Flare"; Studio genişletmesi (5 Kasım). (eski kayıtlar: git)
  - 2026-12-01 (🟡): Birincil (mistral.ai, 30 Kasım): Mistral Multimodal Embed ("Clipstral") — 1,24B, Apache […]
  - 2026-12-04 (🟡): Birincil liste (mistral.ai/news, yalnızca başlıklar): Crash Dynamics (3 Aralık; "Forged" […]

### 30. Grok (xAI / SpaceXSI) ve Grok Build — 4.8; deepfake davaları
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-07 | Durum: Aktif (10-20 arşivlendi, 11-16 geri döndü)
- Özet: 11-16 kayıtları (git geçmişinde)
  - 2026-11-25 (🟡): İkincil (CNBC açılmadı, K2; 23 Kasım): Oregon ve Virginia, Grok'un rıza dışı cinsel […]
  - 2026-12-01 (🟡): Birincil (grok.com, 30 Kasım): "Cursor is now Grok Build" — SpaceX'in Cursor satın alması […]

### 32. Z.ai (Zhipu) ZCode ve GLM modelleri
- İlk görülme: 2026-09-21 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif (11-04 arşivlendi, 11-25 geri döndü)
- Özet (09-21/10-12): ZCode, GLM dikey modelleri. Yıldız (4 Kasım): 8.461. GLM-5.4 (23 Kasım; TechNode): ilk "Loop Transformer", görsel, 1M; Coding Plan.
  - 2026-11-28 (⚪): İkincil (Reuters 26 Kasım ← The Neuron/Distill): bir sonraki amiral gemisi (Distill: […]
  - 2026-12-04 (🟡): Mistral listesi (2 Aralık): GLM-5.4 — görsel girdi, 1M bağlam (ikincil; z.ai sayfası […]

### 33. Always-on kişisel/iş ajanları (Dots, Muse, Space, Duet, Teammates, Genie, Apple)
- İlk görülme: 2026-10-05 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (10-05/11-13): OpenAI Dots (29 Eylül); Claude Duet (21 Ekim); Perplexity Teammates; ByteDance ajanı; Databricks Genie always-on; n8n Nod. (eski kayıtlar: git)
  - 2026-11-28 (⚪): K3 (25 Kasım; ikincil): Claude Duet Hindistan, Endonezya, Brezilya, Japonya'da.
  - 2026-12-04 (⚪): Dots Plus'a açıldı → #26.

### 34. Frontier güvenlik olayları ve düzenleyici yanıt
- İlk görülme: 2026-09-28 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (09-28/11-22): OpenAI eğitim duraklaması; SI Force, FTC; METR AECI; NY RAISE (1 Ocak 2027); AB 2026/2487 sandbox; Oregon AG – OpenAI; STK tedbir davası; […] (eski kayıtlar: git)
  - 2026-12-04 (🟡): Birincil (openai.com, 3 Aralık): "How we measure alignment" — statik değerlendirme, […]
  - 2026-12-07 (🟡): İkincil (Semafor ← Neuron/AI Weekly; Semafor robots.txt nedeniyle açılamadı, K2): Beyaz Saray AI görev gücü öncü laboratuvarlara ilk güvenlik kontrolü son tarihlerini koydu; AI Weekly: 31 Aralık denetim son tarihi, 6 laboratuvar […]

### 35. ABD açık/lisanslı ağırlık yarışı (Muse Spark Open, Beam, MAI-Base-2, Inkling 2)
- İlk görülme: 2026-10-17 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (10-17/11-07): Reflection Beam (501B/23B, Apache 2.0), MAI-Base-2, Muse Spark Open; Inkling 2 Small (594B/17B). (eski kayıtlar: git)
  - 2026-12-04 (🟡): İkincil: Amazon Ergo (açık ağırlıklı kodlama/ajan modeli; Bedrock'ta 400+ token/s, $1/$3 […]
  - 2026-12-07 (⚪): İkincil (Neuron, 4–5 Aralık): Salesforce SOV-Omni-1-Mini — Gemma tabanlı 31B açık ağırlıklı ses ajanı; CNBC ← Neuron: Amazon ve Nvidia açık ağırlık girişimleri, Çinli geliştiricilerin benimsemesi. Qwen 4 → #6.

### 37. AI destekli zafiyet keşfi (PHP2Shell, Node2Shell, GPT-6 Cyber, Mythos 5.2)
- İlk görülme: 2026-10-23 | Son güncelleme: 2026-11-19 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (10-23/11-10): PHP2Shell CVE'leri; php2shell-checker; Node2Shell (CVSS 9,2); GPT-6 Cyber; Mythos 5.2 CVE Rediscovery %89,6. (eski kayıtlar: git)
  - 2026-11-22 (yıldız, 22 Kasım): php2shell-checker 1.477.
  - 2026-12-01 (yıldız, 1 Aralık): php2shell-checker 1.474.

### 38. Kimi (Moonshot) — K3.1 Pro
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-07 | Durum: Aktif (08-31 arşivlendi, 10-26 geri döndü)
- Özet (07-27/11-22): K3.1 Pro (23 Ekim); ağırlıklar 2,8T / 104B aktif, özel lisans; biyoloji/kimya/ilaç araştırması; Endonezya $150M Nvidia anlaşması iptal (ikincil).
  - 2026-11-28 (⚪): İkincil (Reuters ← The Neuron, 26 Kasım): Moonshot, çip erişimi kaybederse büyük sürümler […]

### 39. AI ile matematik/bilim keşif ve biçimsel doğrulama (RH, Navier–Stokes, ω=9/4, CFSG, FLT, kuantum, protein, kafes kriptografisi)
- İlk görülme: 2026-10-29 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (10-29/11-25): OpenAI ETH, Yang–Mills (Lean); Axiom CFSG; Fable 5.2 FLT (Anthropic iddiası); AlphaProof Code; /teamwork-LEAP Weil sanıları; […] (eski kayıtlar: git)
  - 2026-12-04 (🟡): İkincil (SciAm ← The Neuron, 2 Aralık): OpenAI matris çarpımı üsteli ω'nın tam 2,25 […]
  - 2026-12-07 (🟡): İkincil (AI Weekly, 5 Aralık; GitHub/New Scientist açılmadı): OpenAI'ın herkese açık matematik deposuna "OpenAI" imzalı 177 sayfalık elyazması konuldu (pürüzsüz 4B Poincaré varsayımının çürütüldüğü iddiası; bağımsız doğrulama […]

### 42. AI veri merkezi, enerji ve piyasa etkisi (Nvidia liderlik krizi ve ihracat uyumu dahil)
- İlk görülme: 2026-11-07 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet (11-07/11-25): yerel veri merkezi kısıtları; EIA rekor talep; Huang ayrıldı (15 Kasım), CEO olarak döndü (23 Kasım; nvidianews); […] (eski kayıtlar: git)
  - 2026-12-04 (🟢): Birincil (NYT ← GV Wire; HotHardware, 1 Aralık): Huang 1 Aralık'ta iki Meclis komitesiyle […]
  - 2026-12-07 (🟢): Doğrulandı (NPR/OPB, Roll Call, Axios; 3 Aralık): Senato Bankacılık Komitesi oturumu 3 Aralık'ta yapıldı (~3 saat). NPR: Huang "Maalesef çiplerimizi içeren bilgisayarların kaçırıldığına inanıyorum" dedi; Axios/Roll Call: Megaspeed'in doğrudan yönlendirdiğine inanmıyor, "yol boyunca sızıntı kaynakları var". Lutnick'in Bankacılık Komitesi oturumu 17 Aralık (Roll Call). Önceki "doğrulanamadı" kapandı. […]

### 44. MiniMax H3 ailesi
- İlk görülme: 2026-08-31 öncesi | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif (08-31 arşivlendi, 11-13 geri döndü)
- Özet: 11-13 kayıtları (git geçmişinde)
  - 2026-11-28 (🟡): İkincil (26 Kasım): Apple, MiniMax'in Talkie sohbet botunu dünya genelinde kaldırdı […]
  - 2026-12-07 (🟡): İkincil (Neuron ← MiniMax X; X robots nedeniyle açılamadı; 4 Aralık): MiniMax M4 — 2,74T toplam / 66B aktif, 1M bağlam; HBM bağımlılığını azaltan mimari, AI Weekly: Huawei Ascend için. Doğrulanamadı.

### 45. Ajan ödemeleri ve kişisel finans (ChatGPT Wallet, Gemini/AI Mode + Google Wallet, Claude Personal Finance)
- İlk görülme: 2026-11-16 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif
- Özet: 11-16 kayıtları (git geçmişinde)
  - 2026-11-25 (⚪): İkincil (TechCrunch, 23 Kasım): Google AI Mode'a Drive ve salt-okunur Wallet bağlantısı.
  - 2026-12-04 (⚪): OpenAI Dots ile ABD Plus kullanıcıları ChatGPT Wallet ile satın alma yapabiliyor […]

### 46. Tencent Hunyuan Hy4 ailesi
- İlk görülme: 2026-11-22 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-07 | Durum: Aktif
  - 2026-11-22 (🟡) — İLK TAKİP: K3 (18 Kasım): Hy4 Flash — ~224B / ~12B aktif, 1M, metin+görsel; "Tencent Hy […]
  - 2026-11-28 (🟡): İkincil (X ← The Neuron): DFly2 açık kaynak hızlandırıcı — firma iddiası: Hy4 Flash ajan […]

### 47. Çin'de yerli çiple eğitilen / çip kısıtı altındaki modeller (Xing4.1)
- İlk görülme: 2026-12-01 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-07 | Durum: Aktif
  - 2026-12-01 (⚪) — İLK TAKİP: İkincil (Sam on AI; Hugging Face model kartı açılmadı): Xing4.1-Preview (açık […]

### 48. Model-bağımsız ajan harness'leri (Freehand, DSH)
- İlk görülme: 2026-12-04 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-07 | Durum: Aktif
  - 2026-12-04 (⚪): İkincil (AI Weekly ← Hugging Face): Microsoft Research Freehand — ~200 kelimelik genel […]

### 49. Frontier AI ile kriptografi zayıflığı keşfi ve PQC geçişi (Anthropic–OpenAI ortak bildirisi)
- İlk görülme: 2026-12-07 (bağlam #2/#39'da 12-01'den beri) | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-07 | Durum: Aktif
  - 2026-12-07 (🟢): Birincil (anthropic.com, openai.com, 5 Aralık): iki şirket "internet şifrelemesinin bir kısmında" ayrı ayrı zayıflık buldu; temel matematikte, "hep vardı", NIST PQC standartlarını etkilemiyor; yöntemler yayımlanmayacak; kendi PQC geçişleri 2027'nin ilk yarısına. TechCrunch (5 Aralık): ABD güvenlik kurumları "acil ve yaygın tehdit değil" dedi; Cloudflare CEO'su Prince RSA/eliptik eğri kullanan her şeyin etkilenmiş olabileceğini varsaymayı önerdi; kripto para piyasasında satış. İkincil (Neuron, 4 Aralık): NSA AI laboratuvarlarını temkinli olmaya çağırdı. Aynı hafta 9 şirketin PQC bildirisi → #2.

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
- 2026-12-04 (pencere 2–4 Aralık): +1 konu (#48 Freehand harness); 14 güncelleme; 1 arşiv (#43). Ana olay: Nvidia/Huang Kongre ifadeleri ve 9 şirketlik ortak PQC bildirisi. Sıkıştırma uygulandı (~35 → ~27 KB).
- 2026-12-07 (pencere 5–7 Aralık): +1 konu (#49 kriptografi/PQC); 13 güncelleme (#2, #3, #6, #13, #24, #26, #28, #34, #35, #39, #42, #44, #49); 0 arşiv (#13 21. günde gelişmeyle kurtuldu; sıradaki arşiv adayı #37, 12-10). Ana olay: Anthropic–OpenAI ortak kriptografi bildirisi (5 Aralık); Senato oturumu doğrulandı. Yıldız satırı: #13; forma anomalisi #24. K2: Semafor, MiniMax X, aiweekly 6–7 Aralık, Neuron 5 Aralık açılmadı. BEKLEYEN NOT yoktu. Sıkıştırma (konu başına 2 kayıt; ~28 → ~25 KB, ≤20 KB hedefi tutmadı).

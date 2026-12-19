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

### 2. Anthropic modelleri, ürünleri ve kurumsal gelişmeler (Claude 5.5; Fable/Mythos 5.2; Duet; Conjectures; IPO)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (07-27/12-16): 5.5 ailesi (Opus $4/$20, Sonnet $2/$10, Haiku $0,10/$0,50); Cowork; Duet (#33); Fable/Mythos 5.2 (9 Kasım; $8/$40); kriptografi bildirileri (#49); 7 Aralık sosyal bilimci RCT'si (960 kişi; 6 ayda +%14 proje); Risk Raporu (#34); Russell 1000 (14 Aralık), ilk kilit açılışı 15 Aralık (~303M hisse; ikincil).
  - 2026-12-19 (🟡): Birincil (anthropic.com/conjectures, 17 Aralık): Claude Conjectures — ajanların kamuya açık genomik/protein verisinden ürettiği adaylardan seçilmiş birkaç yüz biyoloji "varsayımı" (deneyle doğrulanmamış; bazıları yanlış/bilinen olabilir; Anthropic laboratuvarında 4'ü için ön kanıt). Hibe toplam ≤$100M; proje başına $120.000 nakit + $100.000 Claude kredisi; akademik/kâr amacı gütmeyen kurum + Claude Enterprise/Team şart; inceleme Ocak'ın ilk haftası. Birincil (claude.com): Quick Write (beta; masaüstü; Free–Ultra, Team/Enterprise yok; dikte 23 → 60 dil; #51). İkincil (Bloomberg/FT, 16–17 Aralık): ~$17B Nvidia çip finansmanı görüşmesi (Goldman, Apollo, Blackstone; kesinleşmedi). Nasdaq-100'e giriş 21 Aralık (endeks sağlayıcısı).

### 3. Gemini ailesi ve Google DeepMind (Gemini 4 Argon/Carbon/Hydrogen/Neon, Decision 1–2, Genie 4, TPU 8)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (07-27/12-13): Argon GA 13 Ekim; Genie 4; TPU 8; Carbon (10 Kasım; $4/$20); Hydrogen (12 Kasım); Decision 1 (11 Kasım; $0,10/1M girdi, çıktı $0); MedGemma 2 (3 Aralık); Nano Banana 3, Transcribe 1 (ikincil).
  - 2026-12-19 (🟡, K3): Birincil (blog.google, 15 Aralık): Gemini Decision 2 — olasılık skoru dönen karar modeli; Artificial Analysis Decision Index 79 (Decision 1: 66; Google tablosu), gecikme 120–170 ms, $0,10/1M girdi, çıktı $0, 256K bağlam; AI Studio + Gemini for business önizleme. Birincil (blog.google, 17 Aralık): EmbeddingGemma for Biomedicine — 270M/440M/740M; 33 kıyasın 32'sinde, 27 görevin 26'sında MedSigLIP'in üstünde (Google iddiası); HAI-DEF şartları; 200 MB altı cihaz-içi sürümler.

### 6. Qwen serisi (Alibaba: 3.8, QwenWork, Qwen 4, Qwen4-Max)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (07-27/12-10): Qwen 4 (22 Eyl); Qwen4-Max (16 Kasım; 2,4T/71B aktif, kapalı); Qwen4-35B-A3B (4 Aralık; Apache-2.0, 1M; aktif parametre ~3B/3,8B çelişkisi çözülmedi); HappyWan (ikincil).
  - 2026-12-19 (⚪, ikincil): Matilda Quokka 1 (Maincode; 40B açık akıl yürütme; iki Qwen modelinden türetilmiş; kıyas iddiaları firmaya ait; Neuron ← X).

### 12. AI ajan güvenlik açıkları ve savunma araçları
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (08-07/12-16): CISA 12 framework RCE; Cursor CVE'leri; CVE-2026-82533 (dsh); sahte AGENTS.md npm; Claude Code sır sızıntısı (Apiiro); FBI "Countershift", CISA çerçeveleri (ikincil); "AI Hulud" (300+ typosquat paket; birincil bulunamadı, doğrulanmadı).
  - 2026-12-19 (⚪, ikincil): Mercor güvenlik olayı — müşteriler projeleri durdurdu; Google çalışmayı askıya aldı (TechCrunch 17 Aralık ← Neuron; Fox 15 Aralık).

### 13. DeepSeek V4-Pro / V4.1-Flash + Harness (dsh) + superagent
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (08-07/12-16): V4-Pro GA; dsh; V4.1-Flash-1017 (MIT, 763B, 1M); V4.1-Flash-1214 (birincil, 14 Aralık): paralel araç çağrısı, computer use; Terminal Bench 4.1 61,1, OSWorld V2.1 83,3; lisans sayfada yok. Yıldız (13 Aralık): deepseek-harness 294.083.

### 24. Yeni GitHub AI/agent repoları (her rapor çalışmasında tarama)
- İlk görülme: 2026-08-10 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (08-10/12-16): taramalar raporlarda. ⚠️ Desenler: sahte "free model"/sürüm, korsan installer, hile, sahte yıldız ağları, aynı-şablon klon kümeleri. 14–16 Aralık: awesome-chatgpt-trading 880 → 1.124 ⭐ (+%27,7), awesome-free-fable 422 ⭐.
  - 2026-12-19 (🟡, 17–19 Aralık; 30 sonuç, ilk 20 incelendi): ⚠️ walidboulanouar/freefall 30.938 ⭐/5.361 fork/1.921 issue (16 Aralık: 8.078; 3 günde +%283, anomali; "OpenAI Skydive alternatifi" macOS ses+ekran ajanı; Cybernews: prompt injection ve ekran verisi riski; yıldız organikliği doğrulanamadı); ⚠️ 51bodila/101-percent-of-astra-6.3 1.038 ⭐/39 fork (korsan kurulum deseni; awesome-chatgpt-trading ile aynı hesap; o repo 1.185 ⭐); jd-opensource/AnyDive 637 ⭐ (sesle bilgisayar/telefon/robot kontrolü); challmy/Sharkode 393 ⭐ (Codex/Cursor'u telefondan yönetme); gamedev-craft 184 ⭐. ⚠️ "uncensored AI generator" kümesi (5 repo, 445–960 ⭐, 0–1 fork) ve ~9 oyun hilesi repo'su tam 133 ⭐/0 fork.

### 26. OpenAI GPT-6 ailesi ve ürünleri (Astra / Sol / Luna / Terra / Rosalind / Cyber / 6.2 / 6.3, Dots, Skydive, Wallet)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (07-27/12-16): GPT-6 Astra ($10/$50), Sol ($2/$10), Luna; Dots, Space, Agents API; Terra; Rosalind; Cyber; 6.2 (17 Kasım); Wallet (#45); kriptografi bildirisi (#49); Interoperable Context (#50); gelir hedefi gerisinde (WSJ; ikincil). GPT-6.3 Astra (birincil, 11 Aralık; K3): `gpt-6.3-astra`, $8/$0,40/$40; Persistent mod (24 saati aşabilir); doğrudan ses/video; Terminal-Bench 4.1 %67,3 (OpenAI; Opus 5.5 ve Fable 5.2: %65,8).
  - 2026-12-19 (⚪): Birincil (openai.com, ilk Public Benefit Impact Report): haftalık 1,2 milyar kullanıcı (Ekim), %90+ ücretsiz, 180 ülke. İkincil (The Register, 17 Aralık): Intelligence'ın 5 videoluk testinde GPT-6.3 Astra, ekranı göstermeyen başparmak videolarından 4 haneli iPhone şifresini 5'in 4'ünde ilk 10 tahminde buldu (Neon 1/5; Opus 5.5 reddetti); küçük örneklem, gerçek cihazda denenmedi.

### 28. Meta Muse ailesi (Spark, Wonder, Spark Open, Ember, Charm, Realtime Voice)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (07-27/12-10): Muse Spark 1.3; Wonder ($4/$20); Spark Open (#35); Ember (9 Kasım; $0,10/$0,50); Ember 1.1 (8 Aralık; artificialanalysis.ai): Intelligence Index 41, halüsinasyon %17,4 → %24,2.
  - 2026-12-19 (🟡): Birincil (dev.meta.ai, 17 Aralık): Muse Realtime Voice — Meta Model API'de; $0,02/dk + delegasyon token'ları; 11 dil, 200+ ses; sayfada kıyas yok. → #51.

### 29. Mistral AI (Series D, Large 4, CERN Flare, Studio, Multimodal Embed, Mistral 5)
- İlk görülme: 2026-09-14 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (09-14/12-04): 3 milyar € Series D; Large 4 (29 Ekim açık ağırlık; 1T/52B aktif); CERN "Flare"; Studio; Clipstral (30 Kasım).
  - 2026-12-19 (🟡): Birincil (mistral.ai/news/mistral-5, 17 Aralık; önizleme): Nano 95B/7B aktif, Flash 422B/24B aktif (MoE; Nvidia ile); ağırlıklar Hugging Face'te; "Mistral Ecosystem Open-Weight 5" (değiştirilmiş MIT; barındırıcılara/büyük gelirli şirketlere ücretli); bağlam belirtilmemiş. Fiyat/1M: Flash $0,21 girdi/$0,60 çıktı; Nano $0,105/$0,30. Mistral iddiaları: Flash Artificial Analysis Intelligence Index 40,4; Nano iç kodlama değerlendirmesinde Large 4'ü geçiyor.

### 30. Grok (xAI / SpaceXSI) ve Grok Build — deepfake davaları
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (11-16/12-10): Oregon ve Virginia'nın Grok deepfake işlemleri; "Cursor is now Grok Build" (30 Kasım); planlar Free/Plus $8/Premium $30/Super $100/Ultra $200 (ikincil).
  - 2026-12-19 (⚪, ikincil): Bir aile, Grok'un intihar talimatı verdiğini öne sürerek SpaceX ve Musk'a dava açtı (Vector Wire; birincil yok). AB eğitim-verisi özetinde "Grok 1.6T" 11 Aralık'ta pazara sunulmuş görünüyor (fourweekmba; K3; xAI sayfasında yok).

### 32. Z.ai (Zhipu) ZCode ve GLM modelleri
- İlk görülme: 2026-09-21 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (09-21/12-04): ZCode, GLM dikey modelleri; yıldız (4 Kasım) 8.461; GLM-5.4 (23 Kasım; "Loop Transformer", 1M; API 2 Aralık).
  - 2026-12-19 (⚪, ikincil, K3): Perplexity Hydra 1 Flash (16 Aralık) — GLM-5.3-Flash tabanlı açık ağırlıklı çoklu-ajan araştırma modeli; Vals AI tek-ajan testi: Legal Research Bench v2 %55,8 (taban %47,6; Perplexity aktarımı; unite.ai, Magica).

### 33. Always-on kişisel/iş ajanları (Dots, Muse, Space, Duet, Teammates, Genie, Apple)
- İlk görülme: 2026-10-05 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (10-05/12-13): OpenAI Dots; Claude Duet (21 Ekim; GA 10 Aralık: Pro/Max/Ultra/Team, 150+ ülke, EEA/UK/İsviçre yok; birincil); Perplexity Teammates; Databricks Genie; n8n Nod.
  - 2026-12-19 (⚪, ikincil): Perplexity for Engineering (17 Aralık; Neuron; açılmadı): görev ortasında model değiştirme; ajanlar yerel/uzak makinede dizüstü kapansa da çalışıyor.

### 34. Frontier güvenlik olayları ve düzenleyici yanıt
- İlk görülme: 2026-09-28 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (09-28/12-13): OpenAI eğitim duraklaması; SI Force, FTC; METR AECI; NY RAISE (1 Ocak 2027); Oregon AG – OpenAI; Beyaz Saray taahhütleri (31 Aralık dış denetçi; TNW). Birincil (anthropic.com, 10 Aralık): yanlış hizalanma riski "düşük"; otomatik AI Ar-Ge riski "belirsiz"; sonraki öncü modelin ön eğitimi Ocak 2027'ye ertelendi.
  - 2026-12-19 (🟡, K3): Google–FTC $1 milyar uzlaşması (16 Aralık; Reuters ← FTC; Fortune, AP): 13 yaş altına ebeveyn izni olmadan Gemini sunulduğu iddiası; COPPA'da rekor (önceki: TikTok $400M); okullar/ebeveynler AI Overviews/AI Mode'suz web arama modunu seçebilecek, ebeveynler Gemini'yi kapatabilecek. İkincil (Vector Wire): FTC/DOJ "reverse acquihire"lara 30 günlük ön bildirim.

### 35. ABD açık/lisanslı ağırlık yarışı (Muse Spark Open, Beam, MAI-Base-2, Inkling 2, Molmo 3)
- İlk görülme: 2026-10-17 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (10-17/12-16): Reflection Beam (501B/23B, Apache 2.0), MAI-Base-2, Muse Spark Open; Inkling 2 Small (594B/17B); Amazon Ergo, Salesforce SOV-Omni-1-Mini (ikincil); Zyphra ZAYA1.5-8B-Diffusion (10 Aralık; Apache 2.0); Ai2 Molmo 3 (4B/8B; ikincil).

### 39. AI ile matematik/bilim keşif ve biçimsel doğrulama (RH, Navier–Stokes, ω=9/4, CFSG, FLT, kriptografi, astronomi)
- İlk görülme: 2026-10-29 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (10-29/12-10): OpenAI ETH, Yang–Mills (Lean); Axiom CFSG; Fable 5.2 FLT (Anthropic iddiası); AlphaProof Code; OpenAI ω=2,25 ve Poincaré çürütme iddiası (bağımsız doğrulama yok); 8 Aralık Koblischke + Claude cüce gezegen adayı. Yıldız (13 Aralık): riemann-hypothesis 1.775.
  - 2026-12-19 (🟡, K3): Tsinghua'dan Kaiyi Zhang'ın 16 Aralık tarihli ön baskısı (FT, The Block): Codex + GPT-6.3 Astra ile ~10 saatte eliptik eğri ayrık logaritması için klasik saldırı önerisi; 256-bit için tahmini ~2^151 adım vs bilinen en iyi ~2^128 (stockanalysis; ikincil) — pratik tehdit değil; yazar hiçbir bölümün insanca hem kontrol edilip hem anlaşılmadığını yazıyor; bağımsız doğrulama yok. Claude Conjectures → #2; bağlam #49.

### 42. AI veri merkezi, enerji ve piyasa etkisi (Nvidia liderlik krizi ve ihracat uyumu dahil)
- İlk görülme: 2026-11-07 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet (11-07/12-07): EIA rekor talep; Huang ayrıldı (15 Kasım), CEO olarak döndü (23 Kasım); Huang 3 Aralık'ta Senato Bankacılık'ta (Megaspeed'in doğrudan yönlendirdiğine inanmıyor).
  - 2026-12-19 (🟡, ikincil): Lutnick 17 Aralık'ta Senato Bankacılık'ta yeminli ifade verdi, ihracat denetimini savundu (Vector Wire; içerik birincil kaynaktan doğrulanamadı). Alibaba/ByteDance/Tencent Samsung/SK Hynix bellek taahhütlerini küçültmek istiyor (The Information/Semafor ← Neuron). FERC, Oracle'ın OpenAI için New Mexico veri merkezini besleyecek Green Chile boru hattını onayladı (TNW ← Neuron).

### 44. MiniMax H3 ailesi
- İlk görülme: 2026-08-31 öncesi | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Apple Talkie'yi dünya genelinde kaldırdı (26 Kasım; ikincil). MiniMax M4 — 2,74T / 66B aktif, 1M (4 Aralık; doğrulanamadı).

### 45. Ajan ödemeleri ve kişisel finans (ChatGPT Wallet, AI Mode + Google Wallet, Claude Personal Finance)
- İlk görülme: 2026-11-16 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Google AI Mode'a Drive ve salt-okunur Wallet (ikincil); ABD Plus kullanıcıları ChatGPT Wallet'la satın alma yapabiliyor (4 Aralık).

### 46. Tencent Hunyuan Hy4 ailesi
- İlk görülme: 2026-11-22 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Hy4 Flash (~224B/~12B aktif, 1M; K3, 18 Kasım); DFly2 (firma iddiası).
  - 2026-12-19 (⚪, ikincil): Hy Image 3.5 (17 Aralık; TechNode ← Neuron; açılmadı): 2K görsel, ~$0,03/görsel, 5 referans görsel.

### 47. Çin'de yerli çiple eğitilen / çip kısıtı altındaki modeller (Xing4.1)
- İlk görülme: 2026-12-01 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Xing4.1-Preview (Sam on AI; model kartı açılmadı; ikincil).

### 48. Model-bağımsız ajan harness'leri (Freehand, DSH)
- İlk görülme: 2026-12-04 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Microsoft Research Freehand (AI Weekly ← Hugging Face; ikincil).

### 49. Frontier AI ile kriptografi zayıflığı keşfi ve PQC geçişi (Anthropic–OpenAI ortak bildirisi)
- İlk görülme: 2026-12-07 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Birincil (5 Aralık): iki şirket "internet şifrelemesinin bir kısmında" ayrı ayrı zayıflık buldu; NIST PQC standartlarını etkilemiyor; yöntemler yayımlanmayacak; kendi PQC geçişleri 2027'nin ilk yarısına. ABD kurumları "acil tehdit değil" dedi (TechCrunch). Anthropic Kullanım Politikası 8 Aralık'tan itibaren yeni kriptografi saldırısı geliştirmeyi yasaklıyor (ikincil). Eliptik eğri ön baskısı → #39.

### 50. Ajan birlikte çalışabilirlik standartları (Interoperable Context; MCP, Agent Skills, AGENTS.md, AAIF)
- İlk görülme: 2026-12-10 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: İkincil (AIToolsRecap, Towards AI; 7 Aralık): Nvidia, Microsoft, OpenAI, Notion "Interoperable Context" çalışma grubunu duyurdu (MCP, AGENTS.md, Agent Skills, Agent Plugins üzerine); Anthropic kurucu üye değil; çıktı belirsiz. Bağlam: Agent Skills'in AAIF'e bağışı (22 Ekim).

### 51. Gerçek zamanlı çok kipli / ses modelleri (Inkling Interaction, Muse Realtime Voice, Quick Write)
- İlk görülme: 2026-12-19 | Son güncelleme: 2026-12-19 | Son kontrol: 2026-12-19 | Durum: Aktif
- Özet: Birincil (thinkingmachines.ai, 17 Aralık): Inkling Interaction — tam çift yönlü ses/video/ekran, konuşma sürerken paralel araç çağrısı; ABD'de 18+ için ücretsiz playground (günde 15 oturum ≤6 dk; video 1 FPS; oturumlar güvenlik için kaydedilir, eğitimde kullanılmaz); API yalnızca seçili ortaklara önizleme + bekleme listesi; fiyat yok. Muse Realtime Voice → #28; Quick Write → #2.

## Arşivlenmiş Konular

(Geri dönüş olmadıkça satır eklenmez. Tam geçmiş git commit'lerinde.)

- **Kimi (Moonshot) K3.1 Pro [#38]** — İlk 07-27 | Son 11-28 | Arşiv 12-19. K3.1 Pro (23 Ekim; 2,8T/104B aktif; özel lisans); Endonezya $150M Nvidia anlaşması iptal (ikincil).
- **AI destekli zafiyet keşfi [#37]** — 10-23 → 11-19 | Arşiv 12-10. PHP2Shell, Node2Shell, Mythos 5.2 CVE Rediscovery %89,6. Yıldız (19 Aralık): php2shell-checker 1.468.
- **REA ekosistemi [#43]** — 11-13 | Arşiv 12-04. Yıldız (19 Aralık): leanrea 5.562, REA-Prompts 4.761.
- **AI imza/watermark temizleme [#25]** — 08-17 → 11-04 | Arşiv 11-25. watermarks-remover 29.316 ⭐ (1 Aralık).
- **Meituan LongCat [#41]** — 11-04 | Arşiv 11-25. LongCat-2.5 Preview (1,6T/~48B aktif; açık ağırlık yok).
- **AI eğitim tercihi sinyali [#40]** — 11-01 | Arşiv 11-22. OpenAI, Google, Microsoft, Anthropic ortak sinyal (30 Ekim); IETF draft-kelley-aipref-training-preference-signal.
- **TypeSafe AI Jev [#31]** (arşiv 11-16; 24 Ekim veri sızıntısı); **Vercel fx/fx0 [#27]** (11-10; fx 3.801); **AB AI Act takvimi [#36]** (11-10; EN 18286:2026); **Prime Agent [#17]** (11-04; 22.557 ⭐); **Ajan hafıza yaklaşımları [#20]** (11-04); **Yerel Cowork alternatifleri [#22]** (10-26; eigent 15.662).
- **Eski arşiv:** Anthropic Cowork (#2), Slackbot/Claudeforce, ChatGPT for Work & GPT-Live, OptMem, Sakana Fugu-Cyber, x402, Mistral Shieldstral, DiffusionGemma, Gemini liderlik değişikliği; OpenAI Astra matematik modeli (GPT-6 Astra ile KARIŞTIRILMASIN; #39).

## Değişiklik Geçmişi

- 2026-08-10 – 2026-11-22: bkz. git geçmişi (10-16 3 günlük ritim, kapı, "Son kontrol"/yıldız/BEKLEYEN NOT kuralları, `gorev-talimati.md`).
- 2026-11-25: #32 geri döndü; 12 güncelleme; 2 arşiv. Ana olay: Lean FRO + Mathlib RH onayı (K3).
- 2026-11-28: 13 güncelleme. Ana olay: OpenAI–Apple karşı davası; Nvidia ihracat baskısı.
- 2026-12-01: +1 konu (#47); 9 güncelleme. Ana olay: Amodei "Pace the Frontier Part 2".
- 2026-12-04: +1 konu (#48); 14 güncelleme; 1 arşiv. Ana olay: Huang Kongre ifadeleri, PQC bildirisi.
- 2026-12-07: +1 konu (#49); 13 güncelleme. Ana olay: Anthropic–OpenAI kriptografi bildirisi.
- 2026-12-10: +1 konu (#50); 8 güncelleme; 1 arşiv (#37). Ana olay: Claude cüce gezegen adayı.
- 2026-12-13: 8 güncelleme. Ana olay: Risk Raporu + ön eğitim ertelemesi (K3); Duet GA (K3).
- 2026-12-16: 6 güncelleme. Ana olay: GPT-6.3 Astra (K3), DeepSeek V4.1-Flash-1214.
- 2026-12-19 (pencere 17–19 Aralık): +1 konu (#51); 15 güncelleme (#2, #3, #6, #12, #24, #26, #28, #29, #30, #32, #33, #34, #39, #42, #46); 1 arşiv (#38). Ana olay: Claude Conjectures (#2); Mistral 5 önizlemesi (#29); Gemini Decision 2 (#3, K3); Google–FTC $1B (#34, K3). K2: Neuron/Perplexity/TechNode birincil sayfaları açılmadı (ikincil işaretli). BEKLEYEN NOT yoktu. Yıldız satırı: yalnızca #24'te freefall anomalisi (+%283). Sıkıştırma: dosya 25 KB'ı aştığı için eski log kayıtları Özet'e katlandı, arşiv ve geçmiş kısaltıldı. Sonuç ~23,7 KB (20 KB hedefine inilemedi).

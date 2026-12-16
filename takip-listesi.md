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
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (07-27/12-13): 5.5 ailesi Opus $4/$20, Sonnet $2/$10, Haiku $0,10/$0,50; Cowork; Duet (#33); Personal Finance; Fable/Mythos 5.2 (9 Kasım; $8/$40); 2 Aralık 9 şirketlik PQC bildirisi; 5 Aralık kriptografi bildirisi (#49); 7 Aralık sosyal bilimci RCT'si (960 kişi; 6 ayda +%14 proje, makale ~%4 anlamlı değil); 8 Aralık QuickBooks plugin'i; 10 Aralık Risk Raporu → #34, Duet GA → #33; Nasdaq-100 girişi 21 Aralık (Nasdaq 3 Aralık; arama özeti). (eski kayıtlar: git)
  - 2026-12-16 (⚪, ikincil): AIToolsRecap (15 Aralık; birincil yok): Anthropic 14 Aralık'ta Russell 1000'e girdi; ilk kilit açılışı 15 Aralık (~303M hisse; toplam 23 adım, sonuncusu 18 Kasım 2027); CoreWeave'in Nasdaq-100'den çıkışı Bloomberg'e atfen, doğrulanamadı.

### 3. Gemini ailesi ve Google DeepMind (Gemini 4 Argon/Carbon/Hydrogen/Neon, Genie 4, Orchestrator, TPU 8, Gemini for Mac)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-13 | Son kontrol: 2026-12-16 | Durum: Aktif (09-28 arşivlendi, 10-05 geri döndü)
- Özet (07-27/12-13): Argon GA 13 Ekim; Genie 4; TPU 8tx/8i Max; Carbon (10 Kasım; $4/$20); Hydrogen (12 Kasım; AA 51); MedGemma 2 (3 Aralık); Gemini 4 Live (ikincil); Nano Banana 3 (8 Aralık; ikincil); Gemini Transcribe 1 (10 Aralık; ikincil; fiyat/dil/hata oranı yok). Decision 1 (11 Kasım; sıfır çıktı token'ı, $0,10/1M girdi; Google dokümanı). (eski kayıtlar: git)

### 6. Qwen serisi (Alibaba: 3.8, QwenWork, Qwen 4, Qwen4-Max)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-16 | Durum: Aktif (10-20 arşivlendi, 11-01 geri döndü)
- Özet (07-27/12-10): 3.8 ailesi, QwenWork; Qwen 4 (22 Eyl); Qwen4-Max (16 Kasım; 2,4T/71B aktif, kapalı ağırlık); Qwen 4 on-device (4 Aralık; Qwen4-35B-A3B, ~3,8B aktif [model kartı 3B; çelişki çözülmedi], 1M, Apache-2.0); HappyWan video modeli (8 Aralık; 45 sn, ikincil). tensorfold-iphone'un 8 GB iPhone iddiası doğrulanamadı. (eski kayıtlar: git)

### 12. AI ajan güvenlik açıkları ve savunma araçları
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (08-07/12-13): CISA 12 framework RCE; Cursor CVE'leri; CVE-2026-82533 (dsh); sahte AGENTS.md npm; Claude Code sır sızıntısı (Apiiro); FBI "Countershift" (ikincil); CISA ajan saldırı çerçeveleri (ikincil); Salesforce–Noma Security ~1,6–1,7 milyar $ görüşmesi (AIToolsRecap ← Calcalist, ~12 Aralık; doğrulanmadı). (eski kayıtlar: git)
  - 2026-12-16 (⚪, ikincil): AIToolsRecap (14 Aralık; birincil yazı bulunamadı): Air Security'ye atfen "AI Hulud" kampanyası — AI kodlama ajanlarını hedefleyen 300+ typosquat npm/PyPI paketi, sürüyor; doğrulanmadı.

### 13. DeepSeek V4-Pro / V4.1-Flash + Harness (dsh) + superagent
- İlk görülme: 2026-08-07 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (08-07/12-07): V4-Pro GA; dsh; V4.1-Flash-1017 (MIT, 763B, 1M); Search/Fetch API; superagent prototipi; Bloomberg ← Neuron (ikincil): gelecekteki açık kaynak sürümleri güvenlik gerekçesiyle sınırlanabilir. Yıldız (13 Aralık): deepseek-harness 294.083 (7 Aralık: 291.677, 6 günde +%0,8). (eski kayıtlar: git)
  - 2026-12-16 (🟡): Birincil (api-docs.deepseek.com/updates, 14 Aralık): V4.1-Flash-1214 — paralel araç çağrısı, uzun görevlerde computer use (DeepSeek Harness, Codex, Claude Code, OpenCode'da destekli), sıfırdan proje inşası; 1017'ye göre Terminal Bench 4.1 61,1, OSWorld V2.1 83,3 (82 görevlik çevrimdışı alt küme). Lisans sayfada yok (MIT bilgisi ikincil, doğrulanmadı).

### 24. Yeni GitHub AI/agent repoları (her rapor çalışmasında tarama)
- İlk görülme: 2026-08-10 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (08-10/12-13): taramalar raporlarda. ⚠️ Tekrarlayan desenler: sahte "free model"/sürüm, korsan installer, hile, muse.ai kayıt araçları, sahte yıldız ağları, aynı-şablon klon kümeleri. wrong-nebula/forma 11.621 ⭐ (7 Aralık; aramada bulunamadı, doğrulanamadı). 8–13 Aralık: awesome-claude-trading 3.777 → 4.449 ⭐ (10–13 Aralık, +%17,8), awesome-chatgpt-trading 880 ⭐/91 fork (~1 günde), OllamaDesktop 592 ⭐/173 fork (~45 dk), local-llm-chat-ui "portable exe" deseni. (eski kayıtlar: git)
  - 2026-12-16 (🟡, 14–16 Aralık; 18 sonuç): ⚠️ awesome-chatgpt-trading 880 → 1.124 ⭐ (3 günde +%27,7, anomali; 135 fork; neden doğrulanamadı); ⚠️ RitOnchain/awesome-free-fable 422 ⭐/57 fork ("Fable 5 izlerinden damıtılmış ücretsiz yerel model" vaadi; awesome-claude-trading ile aynı hesap); ⚠️ freefall 8.078 ⭐/1.401 fork (~1 günde; "OpenAI Skydive alternatifi" macOS ses+ekran ajanı; 623 açık issue; büyüme nedeni doğrulanamadı); ⚠️ AI-HotStuff 282 ⭐/0 fork (reklam), tal-u-no-lx/steinberg-groove-agent-6 (0 fork, korsan deseni). Anlamlı: current/matter 215 ⭐.

### 26. OpenAI GPT-6 ailesi ve ürünleri (Astra / Sol / Luna / Terra / Rosalind / Cyber / 6.2 / 6.3, Dots, Space, Wallet)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (07-27/12-13): GPT-6 Astra ($10/$50), Sol ($2/$10), Luna; DevDay: Dots, 6.1 Sol, Space, Agents API; Terra; Rosalind; GPT-6 Cyber; 6.2; Wallet (#45); Dots Plus'ta dünya çapında (2 Aralık); ortak kriptografi bildirisi → #49; Interoperable Context kurucusu (#50); gelir ~$50B yıllık hız, Q4 hedefinin ~%20 altı (WSJ 3 Aralık ← Neuron/TheNextWeb, ikincil); ChatGPT Health'e Labcorp/Quest sonuçları (9 Aralık; ABD); altı API snapshot'ı (GPT-5 ailesi + iki o3) kaldırılıyor (AIToolsRecap, 11 Aralık; ikincil, tarihler doğrulanmadı). (eski kayıtlar: git)
  - 2026-12-16 (🟢, K3): Birincil (openai.com, 11 Aralık): GPT-6.3 Astra — `gpt-6.3-astra`, $8/$0,40/$40 (6.2 ile aynı); Persistent mod (Codex/Responses API; saatlerce, 24 saati aşabilir); doğrudan ses/video; API hızı +%25; Plus/Pro/Business kullanımı 3×; Terminal-Bench 4.1 %67,3 (OpenAI; Opus 5.5 ve Fable 5.2: %65,8). Bağlam penceresi sayfada yok. İkincil (AIToolsRecap ← WSJ, 13 Aralık): ürün geliri hedefin %42 altında, 2027 halka arz hedefi sürüyor (doğrulanamadı).

### 28. Meta Muse ailesi (Spark, Code, ajan uygulaması, Wonder, Spark Open, Ember, Charm)
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (07-27/12-10): Muse Spark 1.3; ajan uygulaması (8 Eyl); Wonder ($4/$20); Spark Open (#35); Ember (9 Kasım; $0,10/$0,50); Charm $299 (Verizon 5G; ikincil); telefon/saat planları (ikincil); Ember 1.1 (8 Aralık; artificialanalysis.ai): Intelligence Index 41 (+5), $0,07/$0,35, halüsinasyon %17,4 → %24,2. (eski kayıtlar: git)

### 29. Mistral AI (Series D, Large 4, CERN Flare, Studio, Multimodal Embed)
- İlk görülme: 2026-09-14 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-16 | Durum: Aktif (10-05 arşivlendi, 10-12 geri döndü)
- Özet (09-14/12-04): 3 milyar € Series D; Large 4 preview (6 Ekim) ve açık ağırlık (29 Ekim; 1T/52B aktif; $0,70/$2,10); CERN "Flare"; Studio genişletmesi; Multimodal Embed "Clipstral" (30 Kasım; 1,24B, Apache); Crash Dynamics (3 Aralık; yalnızca başlık). (eski kayıtlar: git)

### 30. Grok (xAI / SpaceXSI) ve Grok Build — 4.8; deepfake davaları
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-16 | Durum: Aktif (10-20 arşivlendi, 11-16 geri döndü)
- Özet (11-16/12-10): Oregon ve Virginia, Grok'un rıza dışı cinsel içeriğine karşı harekete geçti (CNBC açılmadı, K2; 23 Kasım); "Cursor is now Grok Build" (grok.com, 30 Kasım; SpaceX'in Cursor satın alması); planlar Free / Plus $8 / Premium $30 / Super $100 / Ultra $200, SuperGrok listeden kalktı (AIToolsRecap, 9 Aralık; ikincil). (eski kayıtlar: git)

### 32. Z.ai (Zhipu) ZCode ve GLM modelleri
- İlk görülme: 2026-09-21 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-16 | Durum: Aktif (11-04 arşivlendi, 11-25 geri döndü)
- Özet (09-21/12-04): ZCode, GLM dikey modelleri. Yıldız (4 Kasım): 8.461. GLM-5.4 (23 Kasım; TechNode): ilk "Loop Transformer", görsel, 1M; Coding Plan (Mistral listesi, 2 Aralık; ikincil). Bir sonraki amiral gemisi söylentisi (Reuters ← Neuron, 26 Kasım).

### 33. Always-on kişisel/iş ajanları (Dots, Muse, Space, Duet, Teammates, Genie, Apple)
- İlk görülme: 2026-10-05 | Son güncelleme: 2026-12-13 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (10-05/12-13): OpenAI Dots (29 Eylül); Claude Duet (21 Ekim; Hindistan, Endonezya, Brezilya, Japonya 25 Kasım); Perplexity Teammates; ByteDance ajanı; Databricks Genie always-on; n8n Nod; Dots Plus'a açıldı (→ #26). Birincil (claude.com, 10 Aralık): Duet araştırma önizlemesinden çıktı — Pro/Max/Ultra/Team, 150+ ülke (EEA/UK/İsviçre yok; Enterprise özel beta), Opus 5.5 varsayılan, 15.000+ bağlayıcı, onay sorusu ~üçte bir az, tarayıcı canlı izleme/devralma, Claude Code oturumlarına mesaj, ortak kullanım limiti.

### 34. Frontier güvenlik olayları ve düzenleyici yanıt
- İlk görülme: 2026-09-28 | Son güncelleme: 2026-12-13 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (09-28/12-13): OpenAI eğitim duraklaması; SI Force, FTC; METR AECI; NY RAISE (1 Ocak 2027); AB 2026/2487 sandbox; Oregon AG – OpenAI; STK tedbir davası; OpenAI "How we measure alignment" (3 Aralık); Beyaz Saray AI görev gücü güvenlik kontrolleri, 31 Aralık denetim (Semafor ← Neuron/AI Weekly; ikincil, K2). Birincil (anthropic.com/news/risk-report-updates, 10 Aralık): yanlış hizalanma kaynaklı felaket riski "çok düşük"ten "düşük"e; otomatik AI Ar-Ge riski "düşük"ten "belirsiz"e (hiçbir öncü geliştiricide ağırlık hırsızlığına karşı yeterli güvenlik yok); iç olay yok; sonraki öncü modelin ön eğitimi Ocak 2027'ye ertelendi; 14 günlük bekleme deneniyor. (eski kayıtlar: git)

### 35. ABD açık/lisanslı ağırlık yarışı (Muse Spark Open, Beam, MAI-Base-2, Inkling 2, Molmo 3)
- İlk görülme: 2026-10-17 | Son güncelleme: 2026-12-16 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (10-17/12-13): Reflection Beam (501B/23B, Apache 2.0), MAI-Base-2, Muse Spark Open; Inkling 2 Small (594B/17B); Amazon Ergo (ikincil); Salesforce SOV-Omni-1-Mini (Gemma tabanlı 31B ses ajanı; ikincil); Amazon ve Nvidia açık ağırlık girişimleri (CNBC ← Neuron); Zyphra ZAYA1.5-8B-Diffusion (10 Aralık; Apache 2.0, 8,8B/1,3B aktif, SWE-bench Verified %61,1 Zyphra iddiası; ikincil). (eski kayıtlar: git)
  - 2026-12-16 (⚪, ikincil): AIToolsRecap (13 Aralık): Ai2 Molmo 3 — 4B ve 8B açık, 3D mekânsal anlama; model kartı açılmadı.

### 38. Kimi (Moonshot) — K3.1 Pro
- İlk görülme: 2026-07-27 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-16 | Durum: Aktif (08-31 arşivlendi, 10-26 geri döndü)
- Özet (07-27/11-28): K3.1 Pro (23 Ekim); ağırlıklar 2,8T / 104B aktif, özel lisans; Endonezya $150M Nvidia anlaşması iptal (ikincil); Moonshot çip erişimi kaybederse büyük sürümler […] (Reuters ← The Neuron, 26 Kasım; ikincil).

### 39. AI ile matematik/bilim keşif ve biçimsel doğrulama (RH, Navier–Stokes, ω=9/4, CFSG, FLT, kuantum, protein, kafes kriptografisi, astronomi)
- İlk görülme: 2026-10-29 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (10-29/12-10): OpenAI ETH, Yang–Mills (Lean); Axiom CFSG; Fable 5.2 FLT (Anthropic iddiası); AlphaProof Code; Weil sanıları; OpenAI ω=2,25 (SciAm ← Neuron; ikincil); OpenAI'ın 177 sayfalık 4B Poincaré çürütme iddiası (bağımsız doğrulama yok); 8 Aralık (anthropic.com/research): Koblischke, Claude ile Neptün ötesi cüce gezegen adayı buldu (700–900 km); MIT TESS TNO-2 (16 Kasım) aynı nesneyi bağımsız bulmuştu. Yıldız (13 Aralık): riemann-hypothesis 1.775 (10 Aralık: 1.756, +%1,1). (eski kayıtlar: git)

### 42. AI veri merkezi, enerji ve piyasa etkisi (Nvidia liderlik krizi ve ihracat uyumu dahil)
- İlk görülme: 2026-11-07 | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet (11-07/12-07): yerel veri merkezi kısıtları; EIA rekor talep; Huang ayrıldı (15 Kasım), CEO olarak döndü (23 Kasım; nvidianews); Huang 1 Aralık'ta iki Meclis komitesiyle; Senato Bankacılık oturumu 3 Aralık (NPR/OPB, Roll Call, Axios; ~3 saat; Huang çiplerin kaçırıldığına inandığını söyledi; Megaspeed'in doğrudan yönlendirdiğine inanmıyor); Lutnick'in Bankacılık Komitesi oturumu 17 Aralık (Roll Call).

### 44. MiniMax H3 ailesi
- İlk görülme: 2026-08-31 öncesi | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-16 | Durum: Aktif (08-31 arşivlendi, 11-13 geri döndü)
- Özet: Apple, Talkie'yi dünya genelinde kaldırdı (26 Kasım; ikincil). MiniMax M4 — 2,74T / 66B aktif, 1M (Neuron ← MiniMax X; X açılamadı; 4 Aralık; doğrulanamadı).

### 45. Ajan ödemeleri ve kişisel finans (ChatGPT Wallet, Gemini/AI Mode + Google Wallet, Claude Personal Finance)
- İlk görülme: 2026-11-16 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: Google AI Mode'a Drive ve salt-okunur Wallet bağlantısı (TechCrunch, 23 Kasım; ikincil); OpenAI Dots ile ABD Plus kullanıcıları ChatGPT Wallet ile satın alma yapabiliyor (4 Aralık).

### 46. Tencent Hunyuan Hy4 ailesi
- İlk görülme: 2026-11-22 | Son güncelleme: 2026-11-28 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: Hy4 Flash — ~224B / ~12B aktif, 1M, metin+görsel (K3, 18 Kasım); DFly2 açık kaynak hızlandırıcı (X ← The Neuron; firma iddiası).

### 47. Çin'de yerli çiple eğitilen / çip kısıtı altındaki modeller (Xing4.1)
- İlk görülme: 2026-12-01 | Son güncelleme: 2026-12-01 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: Xing4.1-Preview (açık […]; Sam on AI; Hugging Face model kartı açılmadı; ikincil).

### 48. Model-bağımsız ajan harness'leri (Freehand, DSH)
- İlk görülme: 2026-12-04 | Son güncelleme: 2026-12-04 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: Microsoft Research Freehand — ~200 kelimelik genel […] (AI Weekly ← Hugging Face; ikincil).

### 49. Frontier AI ile kriptografi zayıflığı keşfi ve PQC geçişi (Anthropic–OpenAI ortak bildirisi)
- İlk görülme: 2026-12-07 (bağlam #2/#39'da 12-01'den beri) | Son güncelleme: 2026-12-07 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: Birincil (anthropic.com, openai.com, 5 Aralık): iki şirket "internet şifrelemesinin bir kısmında" ayrı ayrı zayıflık buldu; temel matematikte, NIST PQC standartlarını etkilemiyor; yöntemler yayımlanmayacak; kendi PQC geçişleri 2027'nin ilk yarısına. TechCrunch (5 Aralık): ABD kurumları "acil ve yaygın tehdit değil" dedi. İkincil: NSA AI laboratuvarlarını temkinli olmaya çağırdı; Anthropic Kullanım Politikası 8 Aralık'tan itibaren yaygın kriptografiye yeni saldırı geliştirmeyi yasaklıyor (opentools.ai; açılmadı). 9 şirketin PQC bildirisi → #2.

### 50. Ajan birlikte çalışabilirlik standartları (Interoperable Context; MCP, Agent Skills, AGENTS.md, AAIF)
- İlk görülme: 2026-12-10 | Son güncelleme: 2026-12-10 | Son kontrol: 2026-12-16 | Durum: Aktif
- Özet: İkincil (AIToolsRecap, 8 Aralık; mektubun kendisi açılmadı): Nvidia, Microsoft, OpenAI ve Notion 7 Aralık'ta "Interoperable Context" çalışma grubunu duyurdu — kurumsal bilgi tabanı, beceri ve talimatların platformlar arası taşınması; MCP, AGENTS.md, Agent Skills üzerine kurulu (yeni protokol değil). Anthropic kurucu üye değil; yönetişim ve çıktı belirsiz. Bağlam: Agent Skills'in Agentic AI Foundation'a bağışı (22 Ekim).

## Arşivlenmiş Konular

(Geri dönüş olmadıkça satır eklenmez. Tam geçmiş git commit'lerinde.)

- **AI destekli zafiyet keşfi (PHP2Shell, Node2Shell, GPT-6 Cyber, Mythos 5.2) [#37]** — İlk 10-23 | Son güncelleme 11-19 | Arşiv 12-10. PHP2Shell CVE'leri; Node2Shell (CVSS 9,2); Mythos 5.2 CVE Rediscovery %89,6. Son yıldız (10 Aralık): php2shell-checker 1.470 (openai/php2shell-checker; 1 Aralık: 1.474; 13 Aralık: 1.470).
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

- 2026-08-10 – 2026-11-16: bkz. git geçmişi (08-10 repoya taşındı; 10-16 3 günlük ritim, kapı, "Son kontrol"/yıldız/BEKLEYEN NOT kuralları, `gorev-talimati.md`).
- 2026-11-19: 0 yeni konu; 9 güncelleme. Yıldız satırları: #13, #25. Sıkıştırma.
- 2026-11-22: +1 konu (#46); 11 güncelleme; 1 arşiv (#40). Ana olay: Alpöge + Claude RH Lean iddiası (#39). Sıkıştırma.
- 2026-11-25: #32 arşivden döndü; 12 güncelleme; 2 arşiv (#25, #41). Ana olay: Lean FRO + Mathlib RH onayı (K3); OpenAI ω=9/4. Sıkıştırma.
- 2026-11-28: 13 güncelleme. Ana olay: OpenAI–Apple karşı davası; Nvidia ihracat baskısı.
- 2026-12-01: +1 konu (#47); 9 güncelleme; 0 arşiv. Ana olay: Amodei "Pace the Frontier Part 2".
- 2026-12-04: +1 konu (#48); 14 güncelleme; 1 arşiv (#43). Ana olay: Huang Kongre ifadeleri, 9 şirketlik PQC bildirisi. Sıkıştırma.
- 2026-12-07: +1 konu (#49); 13 güncelleme; 0 arşiv. Ana olay: Anthropic–OpenAI kriptografi bildirisi; Senato oturumu doğrulandı. Sıkıştırma.
- 2026-12-10 (pencere 8–10 Aralık): +1 konu (#50); 8 gelişme güncellemesi; 1 arşiv (#37). Ana olay: Claude'un cüce gezegen adayı bulgusu (#39); sosyal bilim RCT'si (#2). Sıkıştırma.
- 2026-12-13 (pencere 11–13 Aralık): 0 yeni konu; 8 gelişme güncellemesi (#2, #3, #12, #24, #26, #33, #34, #35); 0 arşiv. Ana olay: Anthropic Risk Raporu güncellemesi + ön eğitimin Ocak 2027'ye ertelenmesi (#34, K3); Duet GA (#33, K3). K2: aitoolsrecap 13 Aralık, Neuron 11–12 Aralık açılamadı. Sıkıştırma: yalnızca eski tarihli kayıtlar Özet'e katlandı.
- 2026-12-16 (pencere 14–16 Aralık): 0 yeni konu; 6 gelişme güncellemesi (#2, #12, #13, #24, #26, #35); 0 arşiv. Ana olay: GPT-6.3 Astra (#26, K3; 11 Aralık) ve DeepSeek V4.1-Flash-1214 (#13). K2: AIToolsRecap 16 Aralık sayfası açılamadı; "Gemini Decision 2" ve Anthropic ~43.000 iç ajan iddiaları doğrulanamadı, yazılmadı. BEKLEYEN NOT yoktu. Yıldız satırı: yalnızca #24'te awesome-chatgpt-trading anomalisi (+%27,7). Sıkıştırma: 12-13 kayıtları Özet'e katlandı, uzun Özetler kısaltıldı.

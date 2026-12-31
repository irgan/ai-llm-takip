# AI/LLM Takip Listesi

Bu dosya AI/LLM özeti otomasyonunun **dizin ve kural dosyasıdır**. Her rapor çalışmasında okunur ve güncellenir. Konuların ayrıntısı `konular/` klasöründeki dosyalarda, kaynak listesi `kaynaklar.md`'de, raporlar `raporlar/YYYY-AA-GG.md`'dedir. Görev talimatının referans kopyası `gorev-talimati.md`'dir. Talimatla bu dosya çelişirse **bu dosyadaki kural geçerlidir**.

> 2026-12-20'de yeniden düzenlendi: eski tek dosyalı yapı, boyut sınırı yüzünden metinleri anlaşılmaz hale getirdiği için konu başına dosyaya geçildi. Eski yapının tamamı git geçmişindedir.

## Çalışma Ritmi

- **Tetikleme:** Zamanlayıcı her gün tetiklenir; rapor 3 günde bir üretilir. `raporlar/` klasöründeki en son tarihli dosyadan bu yana 3 gün geçmediyse çalışma hiçbir şey yazmadan biter.
- **`raporlar/` klasöründe yalnızca `YYYY-AA-GG.md` dosyaları bulunur.** Kapı en son tarihi bu dosya adlarından okur.
- **Tarama penceresi:** son rapor tarihinden sonraki gün → çalışma günü (dahil). Çalışma kaçarsa pencere kendiliğinden genişler; bu, raporun başındaki notta yazılır.
- **Haftalık keşif:** Son keşif tarihinden bu yana 7 gün veya daha fazla geçtiyse, o rapor çalışmasında ek olarak keşif yapılır (bkz. Kurallar → Haftalık keşif). **Son keşif: 2026-12-31** (bir sonraki keşif 2027-01-07 veya sonrasındaki ilk rapor çalışması).
- **GitHub erişilemezse:** 2026-10-17'den bu yana geçen gün sayısı 3'e tam bölünen günlerde, takip dosyaları olmadan bir rapor üretilir; dosyalar güncellenmez, başka yere kopya yazılmaz.
- **Aynı gün ikinci çalışma:** mevcut rapor silinmez; yeni bulgularla güncellenir ve başındaki nota "aynı gün ikinci çalışma" eklenir.

## Kurallar

### Yazım
- Rapor ve konu dosyaları **tam cümlelerle, sade Türkçeyle** yazılır. Kısaltma kodları (K1, K2, K3 vb.), ok işaretleriyle zincirlenmiş kaynak gösterimleri ve telgraf dili kullanılmaz.
- Her gelişme için şu üç şey açıkça yazılır: ne oldu, neden önemli, ne kadar güvenilir.

### Doğrulama
- Bir gelişmenin güvenilirliği üç düzeyden biriyle yazılır:
  1. **Birincil kaynak:** şirketin kendi duyurusu, teknik belgesi, model kartı, API dokümanı ya da resmî kurum açıklaması.
  2. **İki bağımsız haber kaynağı:** birbirinden alıntı yapmayan iki yayın.
  3. **Tek ikincil kaynak (doğrulanmadı):** yalnızca bir bülten veya haber sitesi.
- Raporun ana bölümlerine yalnızca 1. ve 2. düzey gelişmeler girer. 3. düzey gelişmeler raporun "Doğrulanamayanlar" bölümüne yazılır; konu dosyasına da "doğrulanmadı" ibaresiyle eklenebilir ama **konunun "Son güncelleme" tarihini değiştirmez**.
- Sayısal iddialar (parametre, benchmark, fiyat) yalnızca birincil kaynaktan alınır. Şirketin kendi ölçtüğü benchmark "şirketin kendi ölçümü" diye belirtilir. GitHub yıldızları yalnızca API'nin `stargazers_count` alanından alınır.
- Bir kaynağı "erişilemedi" diye yazmadan önce `kaynaklar.md`'deki adımlar uygulanır. Denenmemiş kaynak "denenmedi" diye ayrı yazılır.

### Konular
- Konular iki tiptir:
  - **Laboratuvar (kalıcı):** büyük model geliştiricileri. Haber çıkmasa da arşivlenmez.
  - **Tema:** ürün kategorileri, düzenleme, güvenlik, araştırma alanları gibi konular. "Son güncelleme"si 21 gün veya daha eski olan tema arşive taşınır; arşivdeki tema yeniden gündeme gelirse geri döner.
- "Son güncelleme" yalnızca doğrulanmış (1. veya 2. düzey) bir gelişmede değişir. "Son kontrol" her rapor çalışmasında, aşağıdaki dizinde, bütün aktif konular için bugüne çekilir.
- Bir çalışmada 0–3 yeni konu makuldür; fazlası mevcut konularla birleştirilir.
- **Konu dosyası biçimi** (`konular/NN-ad.md`):
  - Başlık ve bir bilgi satırı (tip, ilk görülme, son güncelleme).
  - **Şu anki durum:** 3–6 tam cümle. Konuda gelişme olduğunda baştan yeniden yazılır.
  - **Kronoloji:** tarihli maddeler, yeniden eskiye. Her madde 1–3 tam cümle ve kaynağın adı/güvenilirlik düzeyi.
  - **İzlenecekler:** açık sorular, beklenen tarihler.
- Konu dosyası 15 KB'ı geçerse en eski kronoloji maddeleri "Eski dönem özeti" başlıklı bir paragrafta, yine tam cümlelerle birleştirilir. Bu dizin dosyasında boyut sınırı yoktur.
- Gelişme olmayan konunun dosyasına dokunulmaz; yalnızca dizindeki "Son kontrol" güncellenir.

### Takip edilen GitHub repoları
- Yıldızı düzenli izlenen repolar aşağıdaki tabloda tutulur. Liste başka hiçbir yerden kopyalanmaz.
- Her rapor çalışmasında tablonun tamamı tek bir API sorgusuyla (`repo:a/b repo:c/d ...`) tazelenir. "Önceki" sütununa eski değer taşınır, "Son" sütununa yeni değer yazılır.
- Bir önceki değere göre ±%25'i aşan değişim anomali sayılır ve ilgili konunun kronolojisine not edilir. Yalnızca yıldız artışı "Son güncelleme"yi değiştirmez.
- Tabloya bir repo, bir konuyla ilişkisi ve neden önemli olduğu yazılarak eklenir. Spam, sahte yıldız şüphesi doğrulanmış ya da ilgisini yitirmiş repolar çıkarılır. Şüpheli (⚠️) bir repo en fazla iki rapor izlenir, sonra tutulup tutulmayacağına karar verilir.

### GitHub taraması (#24)
- Rapor penceresinde açılmış repolar API ile aranır (`created:<pencere> stars:>100`, yıldıza göre sıralı) ve GitHub trending sayfasına bakılır.
- Spam desenleri elenir: yetişkin içerik reklamı, oyun hilesi, korsan kurulum, aynı saatte açılmış ve aynı yıldız sayısına sahip repo kümeleri, sıfır fork'la yüzlerce yıldız. Bu desenler raporda tek cümleyle özetlenir, tek tek listelenmez.
- Raporda en fazla 5 anlamlı repo, her biri için ne işe yaradığını anlatan bir cümleyle verilir.

### Haftalık keşif
- Amaç, sabit kaynak listesinin kaçırdığı gelişmeleri bulmaktır. `kaynaklar.md`'nin 3. bölümündeki kaynaklar taranır ve son 7 günün raporlarıyla karşılaştırılır.
- Raporda "Haftalık keşif" bölümü açılır: kaçırılan önemli gelişmeler (doğrulanarak) ve her birini hangi kaynağın yakaladığı.
- Kaçırılan her gelişme `kaynaklar.md`'nin 4. bölümüne not edilir. Aynı kaynak iki keşifte kaçırılan gelişme yakalarsa sabit listeye taşınır.
- Keşif bitince yukarıdaki "Son keşif" tarihi güncellenir.

### Rapor biçimi
- Başlık: `# AI/LLM Özeti — GG Ay YYYY (pencere: GG–GG Ay)`. Okuma süresi yaklaşık 4–5 dakika.
- Bölümler: Kısa özet (en önemli 3 gelişme) · 1. Haberler · 2. Yeni modeller ve araçlar · 3. GitHub · 4. AI ile çalışma yöntemleri · 5. Takip edilen konulardaki gelişmeler · 6. Haftalık keşif (yalnızca keşif çalışmasında) · 7. Doğrulanamayanlar · Kaynak erişimi notu.
- Her madde: kalın başlık ve tarih, ardından 2–3 tam cümle (ne oldu, neden önemli, kaynak ve güvenilirlik). Bağlantılar yalnızca gerçekten açılmış ya da arama sonucunda görülmüş sayfalara verilir.
- Boş bölüme "Bu dönemde kayda değer gelişme yok" yazılır; boşluk zayıf haberle doldurulmaz.

## Konu Dizini

Tip: L = laboratuvar (kalıcı), T = tema. "Son kontrol" her rapor çalışmasında bütün satırlar için güncellenir.

| # | Konu | Tip | İlk görülme | Son güncelleme | Son kontrol | Dosya |
|---|---|---|---|---|---|---|
| 2 | Anthropic (Claude modelleri, ürünler, şirket) | L | 2026-07-27 | 2026-12-31 | 2026-12-31 | konular/02-anthropic.md |
| 3 | Google / DeepMind (Gemini ailesi) | L | 2026-07-27 | 2026-12-31 | 2026-12-31 | konular/03-google-gemini.md |
| 6 | Alibaba / Qwen | L | 2026-07-27 | 2026-12-31 | 2026-12-31 | konular/06-qwen.md |
| 13 | DeepSeek (V4 ailesi, Harness) | L | 2026-08-07 | 2026-12-31 | 2026-12-31 | konular/13-deepseek.md |
| 26 | OpenAI (GPT-6 ailesi, ürünler) | L | 2026-07-27 | 2026-12-28 | 2026-12-31 | konular/26-openai.md |
| 28 | Meta (Muse ailesi) | L | 2026-07-27 | 2026-12-19 | 2026-12-31 | konular/28-meta.md |
| 29 | Mistral AI | L | 2026-09-14 | 2026-12-31 | 2026-12-31 | konular/29-mistral.md |
| 30 | xAI / SpaceXSI (Grok, Grok Build) | L | 2026-07-27 | 2026-12-10 | 2026-12-31 | konular/30-xai-grok.md |
| 32 | Z.ai / Zhipu (GLM) | L | 2026-09-21 | 2026-12-28 | 2026-12-31 | konular/32-zai-glm.md |
| 38 | Moonshot (Kimi) | L | 2026-07-27 | 2026-12-25 | 2026-12-31 | konular/38-kimi.md |
| 44 | MiniMax | L | 2026-08-31 öncesi | 2026-12-07 | 2026-12-31 | konular/44-minimax.md |
| 46 | Tencent Hunyuan | L | 2026-11-22 | 2026-12-31 | 2026-12-31 | konular/46-tencent-hunyuan.md |
| 52 | Perplexity | L | 2026-12-20 | 2026-12-19 | 2026-12-31 | konular/52-perplexity.md |
| 53 | Microsoft (MAI modelleri, Copilot, araştırma) | L | 2026-12-20 | 2026-12-22 | 2026-12-31 | konular/53-microsoft.md |
| 12 | AI ajan güvenliği (açıklar, tedarik zinciri, savunma) | T | 2026-08-07 | 2026-12-31 | 2026-12-31 | konular/12-ajan-guvenligi.md |
| 24 | GitHub taramaları (yeni repolar ve spam desenleri) | T (kalıcı süreç) | 2026-08-10 | 2026-12-31 | 2026-12-31 | konular/24-github-taramalari.md |
| 33 | Sürekli çalışan kişisel/iş ajanları | T | 2026-10-05 | 2026-12-13 | 2026-12-31 | konular/33-surekli-ajanlar.md |
| 34 | Frontier güvenlik olayları ve düzenleme | T | 2026-09-28 | 2026-12-31 | 2026-12-31 | konular/34-guvenlik-duzenleme.md |
| 35 | ABD açık ağırlıklı model yarışı | T | 2026-10-17 | 2026-12-28 | 2026-12-31 | konular/35-abd-acik-agirlik.md |
| 39 | AI ile matematik ve bilimsel keşif | T | 2026-10-29 | 2026-12-31 | 2026-12-31 | konular/39-matematik-bilim.md |
| 42 | AI çipleri, ihracat denetimi, veri merkezleri ve enerji | T | 2026-11-07 | 2026-12-31 | 2026-12-31 | konular/42-cip-veri-merkezi.md |
| 49 | AI ile kriptografi zayıflıkları ve kuantum sonrası geçiş | T | 2026-12-07 | 2026-12-28 | 2026-12-31 | konular/49-kriptografi.md |
| 51 | Gerçek zamanlı ses ve çok kipli modeller | T | 2026-12-19 | 2026-12-31 | 2026-12-31 | konular/51-gercek-zamanli-ses.md |
| 54 | Kodlama ajanları ve ajan çerçeveleri (Claude Code, Codex, Gemini CLI, Grok Build, DSH) | T | 2026-12-20 | 2026-12-25 | 2026-12-31 | konular/54-kodlama-ajanlari.md |
| 55 | Kısıtlı ve kademeli model erişimi, araştırma engelleri (Voyager, Daybreak, Fairwind, ön eğitim engeli) | T | 2026-12-22 | 2026-12-31 | 2026-12-31 | konular/55-kisitli-erisim.md |

Notlar: #50 (Ajan birlikte çalışabilirlik standartları) 31 Aralık'ta arşivlendi (21 gün kuralı). #45 (Ajan ödemeleri) 25 Aralık'ta arşivlendi. #55 22 Aralık'ta açıldı (kısıtlı erişim ve araştırma engelleri; #2, #3, #26, #53'ten ayrıştırıldı). #38 Kimi 19 Aralık'ta arşivlenmişti; laboratuvarlar artık kalıcı olduğu için geri alındı. #47 (Çin'de yerli çiple eğitilen modeller) #42'ye, #48 (model-bağımsız ajan çerçeveleri) #54'e birleştirildi. #52, #53 ve #54 yeni açıldı; "Son güncelleme" sütunları, içlerine taşınan en son doğrulanmış gelişmenin tarihidir.

## Takip Edilen GitHub Repoları

| Repo | Konu | Neden izleniyor | Son (tarih) | Önceki (tarih) |
|---|---|---|---|---|
| anthropics/claude-code | #54 | Anthropic'in resmî kodlama ajanı | 161.035 (2026-12-31) | 160.713 (2026-12-28) |
| openai/codex | #54 | OpenAI'ın resmî kodlama ajanı | 140.752 (2026-12-31) | 140.317 (2026-12-28) |
| google-gemini/gemini-cli | #54 | Google'ın resmî terminal ajanı | 110.458 (2026-12-31) | 110.321 (2026-12-28) |
| deepseek-ai/deepseek-harness | #13, #54 | DeepSeek'in eklenti tabanlı ajan çerçevesi | 303.046 (2026-12-31) | 301.253 (2026-12-28) |
| deepseek-ai/dsh-superagent-prototype | #13 | DeepSeek'in özerk ajan prototipi | 25.889 (2026-12-31) | 25.819 (2026-12-28) |
| morluto/rea | #54 | Ajanlarla tersine mühendislik aracı; çok büyük topluluk | 517.342 (2026-12-31) | 512.833 (2026-12-28) |
| sybil-solutions/skill-distill | #54 | Kapalı model oturumunu açık modelin izleyebileceği beceriye dönüştürme | 1.710 (2026-12-31) | 1.683 (2026-12-28) |
| GoogleChrome/modern-web-guidance | #54 | Kodlama ajanlarına güncel web pratikleri | 32.113 (2026-12-31) | 31.912 (2026-12-28) |
| perplexityai/hydra | #52 | Perplexity'nin açık çoklu-ajan araştırma sistemi | 151 (2026-12-31) | 149 (2026-12-28) |
| leanprover-community/riemann-hypothesis | #39 | Riemann Hipotezi'nin Lean formalizasyonu | 1.840 (2026-12-31) | 1.828 (2026-12-28) |
| AxiomMath/CFSG | #39 | Sonlu basit grupların sınıflandırmasının Lean formalizasyonu | 189 (2026-12-31) | 190 (2026-12-28) |
| constantterm/gln | #39 | Anonim, yapay zekâ destekli Langlands kanıtı iddiasının Lean deposu (29 Aralık'ta açıldı; 531 fork, 247 açık issue); MIT'den Sutherland'ın 8 kontrolünden 5'i geçti, doğruluğu doğrulanmadı | 2.566 (2026-12-31) | — (yeni) |
| walidboulanouar/freefall | #24 | 3 günde 8 binden 31 bine, sonraki üç günde 38 bine, 25 Aralık'ta 42 bine, 28 Aralık'ta 45,5 bine, 31 Aralık'ta 47,8 bine çıkan ses+ekran ajanı. Üç günlük büyüme %10,6'dan %6,3'e, şimdi %5,1'e yavaşladı; fork 7.806, açık issue 1.917'ye (2.556'dan) geriledi. ⚠️ işareti kaldırılmıştı, ekranı gören ajanların istem enjeksiyonu riski sürüyor. | 47.814 (2026-12-31) | 45.505 (2026-12-28) |

Listeden çıkarılanlar (2026-12-31): `modelcontextprotocol/modelcontextprotocol` (bağlı olduğu #50 arşivlendi; son değer 10.050 yıldız).

Listeden çıkarılanlar (2026-12-20): `awesome-chatgpt-trading`, `awesome-claude-trading`, `awesome-free-fable` (sahte yıldız ve korsan kurulum deseni gösteren aynı hesaplar), `php2shell-checker`, `leanrea`, `REA-Prompts` (arşivlenmiş konulara bağlı, değişim yok), `wrong-nebula/forma` (API'de bulunamıyor).

## Arşivlenmiş Konular

Arşivdeki bir tema yeniden gündeme gelirse dosyası `konular/` altında yeniden açılır ve dizine eklenir. Eski ayrıntılar git geçmişindedir.

- **Ajan birlikte çalışabilirlik standartları (#50)** — 10 Aralık; 31 Aralık'ta arşivlendi (21 gün kuralı). Standartlar Linux Foundation bünyesindeki Agentic AI Foundation'da toplanıyor: Model Context Protocol (MCP), AGENTS.md, Agent Skills ve Open Responses. 7 Aralık'ta Nvidia, Microsoft, OpenAI ve Notion, talimat, beceri ve bilgi tabanlarının platformlar arasında taşınması için "Interoperable Context" çalışma grubunu kurdu; Anthropic kurucular arasında değil. MCP spesifikasyon deposu 31 Aralık'ta 10.050 yıldızdaydı.
- **Ajan ödemeleri ve kişisel finans (#45)** — 16 Kasım–4 Aralık; 25 Aralık'ta arşivlendi. OpenAI'ın ChatGPT Wallet'ı ajanların kullanıcı onayıyla tokenize kartla satın almasını sağlıyor (4 Aralık'ta Dots ile ABD'de Plus kullanıcılarına açıldı); Gemini ve Google AI Mode, Google Wallet'a salt okunur bağlanıyor; Anthropic'in Personal Finance özelliği betada. Hepsi ABD ile sınırlı.
- **AI destekli zafiyet keşfi (#37)** — 23 Ekim–19 Kasım; 10 Aralık'ta arşivlendi. PHP2Shell ve Node2Shell açıklarını birden fazla AI aracı bağımsız olarak buldu; Claude Mythos 5.2, bilinen CVE'leri yeniden keşfetme testinde %89,6 başarı bildirdi.
- **Ajanlarla tersine mühendislik / REA ekosistemi (#43)** — 13 Kasım; 4 Aralık'ta arşivlendi. Claude ve Codex'in ajanları IoT cihazlarına yönelten kullanıcıları engellediği bildirildi. REA aracı artık #54 altında izleniyor.
- **AI filigranı ve filigran temizleme araçları (#25)** — 17 Ağustos–4 Kasım; 25 Kasım'da arşivlendi. Anthropic 3 Kasım'da metin filigranı kullandığını açıkladı.
- **Meituan LongCat (#41)** — 4 Kasım; 25 Kasım'da arşivlendi. LongCat-2.5 Preview 1,6 trilyon parametreyle duyuruldu, ağırlıklar açılmadı.
- **AI eğitim tercihi sinyali (#40)** — 1 Kasım; 22 Kasım'da arşivlendi. OpenAI, Google, Microsoft ve Anthropic, yayıncıların içeriklerinin eğitimde kullanılmasını reddedebileceği ortak bir sinyal üzerinde anlaştı (IETF taslağı).
- **TypeSafe AI Jev (#31)**, **Vercel fx (#27)**, **AB AI Act uygulama takvimi (#36)**, **Prime Agent (#17)**, **ajan hafıza yaklaşımları (#20)**, **yerel Cowork alternatifleri (#22)** — Ekim–Kasım arasında arşivlendi.
- **Daha eski arşiv:** Anthropic Cowork, Salesforce Slackbot, ChatGPT for Work, OptMem, Sakana Fugu-Cyber, x402, Mistral Shieldstral, DiffusionGemma, Gemini liderlik değişikliği, OpenAI'ın Astra matematik modeli (GPT-6 Astra ile karıştırılmamalı).

## Değişiklik Geçmişi

- 2026-08-10 – 2026-12-16: bkz. git geçmişi.
- 2026-12-19 (pencere 17–19 Aralık): 1 yeni konu (#51), 15 güncelleme, Kimi (#38) arşivlendi. Ana olaylar: Claude Conjectures, Mistral 5 önizlemesi, Gemini Decision 2, Google–FTC uzlaşması.
- 2026-12-20: **Yapı değişikliği** (Kerem'in isteğiyle). Tek dosyalı takip listesi; dizin dosyası, `konular/` klasörü ve `kaynaklar.md` olarak bölündü. Boyut sınırı ve sıkıştırma kaldırıldı; tam cümle kuralı, üç düzeyli doğrulama, kalıcı laboratuvar konuları, açık repo takip tablosu ve haftalık keşif eklendi. Kimi geri alındı; #47 ve #48 birleştirildi; #52 Perplexity, #53 Microsoft ve #54 kodlama ajanları açıldı. 19 Aralık raporu yeni biçimde yeniden yazıldı.
- 2026-12-22 (pencere 20–22 Aralık; ilk haftalık keşif): 1 yeni konu (#55), 12 güncelleme (#2, #3, #12, #24, #26, #34, #39, #42, #46, #53, #54, #55), arşivlenen yok. Ana olaylar: Claude Opus 5.6 ve Sonnet 5.6, Anthropic'in ön eğitim araştırması engeli ve tepki, OpenAI EIM1 olayı, Voyager/GPT-Ada ve GPT-6.2 Cyber, Kongre'nin çip ihracat denetimi paketi, Pluto Security'nin IDE açığı. Keşif: 19 Aralık raporunda eksik kalan Gemini Helium, Gemini Titanium, Anthropic'in 18 Aralık engel duyurusu ve Tencent Hy sayfası bulundu.
- 2026-12-25 (pencere 23–25 Aralık): 0 yeni konu, 9 güncelleme (#3, #24, #26, #29, #34, #38, #39, #54, #55; ayrıca #2'ye doğrulanmamış bir not), 1 arşiv (#45 Ajan ödemeleri, 21 gün kuralı). Ana olaylar: OpenAI'ın EIM-1 geriye dönük raporu, Moonshot'ın Kimi K3.2 Flash'ı (22 Aralık; geç yakalandı), Google'ın Helium for cyber sürümü, Alpöge'ye boykot çağrısı, Mistral Discovery. `freefall` izleme süresini doldurdu ve listede tutuldu. Tatil haftası olduğu için laboratuvar duyuruları seyrekti.
- 2026-12-28 (pencere 26–28 Aralık): 0 yeni konu, 12 güncelleme (#2, #3, #6, #12, #24, #26, #32, #34, #35, #39, #46, #49), 0 arşiv. Pencerenin kendi gelişmeleri az (tatil haftası): Google'ın Gemini için kriptografi kısıtı (27 Aralık) ve Epoch AI'ın küçük açık modeller analizi. Önceki raporlarda eksik kalıp bu çalışmada doğrulanan geç yakalananlar: OpenAI'ın BSD (rank) kanıtı (19 Aralık), METR'in Anthropic raporları (22 Aralık), Tencent Hy World 3 (22 Aralık), Z.ai GLM-5.4 ağırlıkları (23 Aralık), Alibaba HappyShrimp 2.0 (25 Aralık), poisonless poisoning (20 Aralık). Keşif çalışması değildi; bir sonraki keşif 29 Aralık veya sonraki ilk rapor çalışması.
- 2026-12-31 (pencere 29–31 Aralık; ikinci haftalık keşif): 0 yeni konu, 13 güncelleme (#2, #3, #6, #12, #13, #24, #29, #34, #39, #42, #46, #51, #55), 1 arşiv (#50, 21 gün kuralı). Ana olaylar: Google'ın Gemini 4 Hydrogen ve Carbon kodunun test ortamından çalındığını açıklaması, Anthropic'in Claude Desktop'taki gizli cihaz denetimi testini (Umber Finch) kabul edip kapatması ve Opus 5.6 için 30 günlük saklama varsayılanı, anonim bir Langlands kanıtı iddiası (5/8 kontrol geçti, doğrulanmadı), ABD Meclisi'nde 9 Şubat 2027'de beş CEO'lu oturum duyurusu, Qwen-Image-3.5 ve ByteDance SeedWorld. Keşifte 28 Aralık raporunda eksik kalan altı gelişme bulundu: Mistral'in Vibe kum havuzu olayı, Çin'in taslak yapay zekâ yasası, Trump'ın çip yasası kararı, Megaspeed suçlaması, DeepSeek Search API görsel arama ve Tencent Hy4.1 flash. 31 Aralık sabahı üretildi; o günün haberleri henüz çıkmamıştı.

# #24 GitHub taramaları — yeni repolar ve spam desenleri

Tip: Tema (kalıcı süreç; arşivlenmez) · İlk görülme: 2026-08-10 · Son güncelleme: 2026-12-22

## Şu anki durum

Her rapor çalışmasında pencerede açılmış repolar ve GitHub trending taranıyor. Son haftalarda yıldıza göre sıralanan sonuçların büyük kısmı spam: yetişkin içerik reklamları, oyun hileleri, "ücretsiz model" vaat eden korsan kurulumlar ve aynı saatte açılıp aynı yıldız sayısına ulaşan repo kümeleri. Anlamlı repolar genellikle şirket hesaplarından ya da gerçek kullanıcı etkileşimi (fork, issue, katkı) olan projelerden çıkıyor. Takip edilen repoların listesi `takip-listesi.md`'deki tabloda.

## Kronoloji

- **2026-12-22 — 20–22 Aralık taraması (41 sonuç, ilk sayfadaki 30 repo incelendi).** `walidboulanouar/freefall` 38.722 yıldıza çıktı (üç günde 30.938'den +%25,2); 6.515 fork ve 2.339 açık issue var. Repo en fazla bir rapor daha (25 Aralık) izlenecek. Anlamlı yeni repolar: Anthropic'in ön eğitim engeline tepki olarak açılan, "bilinen Anthropic kaynak ağlarını engelle" listesi `LEXUGE/robotic` (836 yıldız, 258 fork; içeriğini incelemedim); ChatGPT Skydive'a telefon ekranını WebRTC ile aktaran Rust aracı `qybaihe/skyphone` (418; ekran görüntüsünü üçüncü tarafa gönderdiği için ⚠️); ESP32 ile tek çipli LTE baz istasyonu kurduğunu söyleyen `whstudio123/ChipCell` (661; "korumalı laboratuvarda test edildi" diyor ama sahte baz istasyonu riski nedeniyle ⚠️); Windows için yerel görüntü modelli sesli ajan `deegolol/echo` (128); yerel ses stüdyosu `Hajimi0721owo/HachiMic` (157). Spam desenleri sürüyor: GTA VI, Sea of Thieves ve Minecraft hile/indirme repoları (0 fork), "NemesIIS" açığı için 0 fork'lu ama 415 yıldızlı sözde "mitigation" aracı, jailbreak koleksiyonu `math-fournity/jailbreaks` (327 yıldız; ⚠️ model kısıtlarını aşma listesi). Sonuçların yaklaşık dörtte biri anlamlı.
- **2026-12-19 — 17–19 Aralık taraması (30 sonuç, ilk 20 incelendi).** En dikkat çekici repo, OpenAI Skydive'a açık kaynak alternatif olarak sunulan macOS ses ve ekran ajanı `walidboulanouar/freefall` oldu: üç günde 8.078'den 30.938 yıldıza çıktı (+%283), 5.361 fork ve 1.921 açık issue var. Cybernews, ekranı gören bir ajanın istem enjeksiyonu (prompt injection) ve veri sızıntısı riski taşıdığına dikkat çekti; yıldız artışının gerçekliği doğrulanamadı, bu yüzden repo en fazla iki rapor daha izlenecek. `51bodila/101-percent-of-astra-6.3` ("GPT-6.3 Astra'yı %101 aç" vaadi, PowerShell kurulumu) daha önce sahte yıldız deseni gösteren hesaptan geldi. Anlamlı yeni repolar: JD'nin sesle bilgisayar/telefon/robot kontrolü çerçevesi `jd-opensource/AnyDive` (637), Codex ve Cursor oturumlarını telefondan yönetmeye yarayan `challmy/Sharkode` (393) ve oyun geliştirme becerileri sunan `ndragun92/gamedev-craft` (184). Sonuçların yaklaşık dörtte üçü yetişkin içerik reklamı ve tam 133 yıldızlı, sıfır fork'lu oyun hilesi repolarıydı.
- **2026-12-16 — 14–16 Aralık taraması.** `awesome-chatgpt-trading` üç günde %27,7 büyüdü; aynı hesabın sahibi "Fable 5'ten damıtılmış ücretsiz yerel model" vaat eden `awesome-free-fable`'ı açtı. Bu hesaplar 20 Aralık'ta takip listesinden çıkarıldı.
- **Eski dönem özeti (Ağustos–Aralık).** Tekrarlayan spam desenleri: sahte "ücretsiz model" ve sürüm repoları, korsan masaüstü kurulumları, oyun hileleri, muse.ai kayıt/davet kodu taklitleri, dakikalar içinde açılmış onlarca aynı-şablon kopya (ör. Kasım'daki ~20 "Gemini-Config-Checker" kopyası) ve sahte yıldız ağları.

## İzlenecekler

- `freefall`'ın yıldız artışının sürüp sürmediği ve projeye gerçek katkı olup olmadığı (en geç 25 Aralık raporunda karar).
- `LEXUGE/robotic` gibi protesto araçlarının büyümesi (#2).

# #26 OpenAI — GPT-6 ailesi ve ürünler

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-07-27 · Son güncelleme: 2026-12-19

## Şu anki durum

OpenAI'ın amiral gemisi 11 Aralık'ta çıkan GPT-6.3 Astra'dır. Model önceki sürüm 6.2'ye gelen olumsuz tepkilerin ardından geldi; tek bir istekte bir günü aşabilen "Persistent" çalışma modu, sesi ve videoyu doğrudan işleme ve daha yüksek kullanım hakları getirdi. Astra'nın yeteneklerinin yan etkileri de tartışılıyor: bir araştırmacı onunla eliptik eğri kriptografisine teorik bir saldırı geliştirdi (#39) ve küçük bir testte telefon şifresini başparmak hareketinden tahmin edebildiği görüldü. Ürün tarafında Dots, Space, Wallet ve Skydive gibi ajan ürünleri var. Şirketin ilk kamu yararı raporuna göre haftalık 1,2 milyar kullanıcıya ulaşılıyor.

## Kronoloji

- **2026-12-19 — İlk Kamu Yararı Etki Raporu.** OpenAI, ilk "Public Benefit Impact Report"unu yayımladı. Rapora göre Ekim 2026 itibarıyla haftada 1,2 milyar kişi OpenAI ürünlerini kullanıyor, bunların %90'ından fazlası ücretsiz kullanıcı ve 180 ülke ve bölgeye yayılıyor; haftada 300 milyondan fazla kişi sağlıkla ilgili soru soruyor. Kaynak: openai.com (birincil; sayfada kesin yayın tarihi yok).
- **2026-12-19 — Astra ile şifre tahmini testi (17 Aralık; tek ikincil kaynak).** The Register'ın aktardığı küçük bir testte, kıyaslama platformu Intelligence, ekranı görünmeyen başparmak hareketi videolarından dört haneli iPhone şifresi tahmin ettirdi. GPT-6.3 Astra beş videonun dördünde doğru şifreyi ilk on tahmin içinde buldu; Gemini 4 Neon beşte bir başardı, Claude Opus 5.5 önce görevi reddetti, sonra hiçbirini bulamadı. Örneklem çok küçük, yalnızca dört haneli şifreler denendi ve gerçek cihazda giriş yapılmadı; OpenAI yorum yapmadı.
- **2026-12-16 — GPT-6.3 Astra (11 Aralık).** API adı `gpt-6.3-astra`; fiyat 1 milyon token için 8 dolar girdi, 0,40 dolar önbellekli girdi, 40 dolar çıktı. Persistent mod (Codex ve Responses API), doğrudan ses/video işleme, %25 daha hızlı API ve Plus/Pro/Business planlarında üç kat kullanım hakkı getirdi. OpenAI'ın kendi ölçümüne göre Terminal-Bench 4.1'de %67,3 (Claude Opus 5.5 ve Fable 5.2: %65,8). Kaynak: openai.com (birincil); Reuters, Fortune.
- **2026-12-10 — ChatGPT Health'e laboratuvar sonuçları (9 Aralık).** ABD'de ChatGPT Health, Labcorp ve Quest laboratuvar sonuçlarını içe aktarabiliyor.
- **2026-12-04 — Gelir hedefi (doğrulanmadı).** WSJ'ye atfen yapılan haberlere göre OpenAI'ın yıllıklandırılmış geliri yaklaşık 50 milyar dolar, planın gerisinde; WSJ'nin kendisi açılmadı.
- **2026-11-16 — ChatGPT Wallet (13 Kasım).** Ajanlar, kullanıcı onayıyla tokenize kartla satın alma yapabiliyor (#45).
- **2026-11-07 — GPT-6 Cyber (5 Kasım).** Saldırı amaçlı güvenlik testine izin veren model, yalnızca seçilmiş "Daybreak Red" programı katılımcılarına açıldı.
- **Eski dönem özeti (Temmuz–Kasım).** GPT-6 ailesi Astra (10/50 dolar), Sol (2/10 dolar) ve Luna ile başladı. DevDay'de sürekli çalışan ajan Dots (29 Eylül), GPT-6.1 Sol, Space ve Agents API tanıtıldı; ardından Terra, Rosalind Research ve 17 Kasım'da GPT-6.2 Astra geldi. Ekim'de güvenlik nedeniyle kısa bir eğitim duraklaması yaşandı (#34).

## İzlenecekler

- Astra'nın video anlama yeteneğinin gizlilik açısından yarattığı tartışma ve olası kısıtlamalar.
- OpenAI'ın 2027 halka arz planı ve gelir hedefleri.

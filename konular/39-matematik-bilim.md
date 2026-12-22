# #39 AI ile matematik ve bilimsel keşif

Tip: Tema · İlk görülme: 2026-10-29 · Son güncelleme: 2026-12-22

## Şu anki durum

AI modelleri artık matematik ispatlarını biçimsel olarak doğrulanabilir (Lean) hale getirmede ve yeni hipotez üretmede ciddi işler yapıyor; ancak "yeni sonuç" iddialarının çoğu henüz bağımsız uzmanlarca doğrulanmış değil. Aralık'ta birkaç önemli örnek oldu: bir Tsinghua araştırmacısı GPT-6.3 Astra ile eliptik eğri kriptografisine teorik bir saldırı önerdi; Anthropic ajanların ürettiği yüzlerce biyoloji hipotezini deneyle test ettirmek için hibe programı başlattı (#2); OpenAI, fizikçilerin GPT-Ada ile iki ön baskıda ilerleme kaydettiğini bildirdi (21 Aralık, hakem değerlendirmesi yok); Tencent ise Hy4 modelinin 140 açık matematik probleminden 65'ini çözdüğünü söylüyor (şirket iddiası). Riemann Hipotezi'nin Lean formalizasyonu Lean topluluğunda temizlenmeye devam ediyor.

## Kronoloji

- **2026-12-22 — GPT-Ada ile iki fizik ön baskısı (21 Aralık).** OpenAI'a göre fizikçiler G. Bruno De Luca, Eva Silverstein ve Gonzalo Torroba, GPT-Ada'nın yardımıyla M-teorisinde, Casimir kuvvetiyle ekstra boyutları kararlı tutan, kararlı hızlanan genişlemenin "şimdiye dek en basit modelini" kurdu; Nathaniel Craig ise Standart Model'i sürekli zamanlı kafes üzerinde gerçek zamanlı benzetmeye izin verebilecek bir yöntem bildirdi ve GPT-Ada'nın, istenmeyen "eş" parçacıkların düşük enerjide bastırılabileceğine dair bir ispat ürettiğini söyledi. Bu sonuçlar OpenAI'ın blogundan ve hakem değerlendirmesinden geçmemiş ön baskılardan geliyor; bağımsız doğrulama yok. Kaynak: openai.com (birincil). Bkz. #26.
- **2026-12-22 — Tencent Hy4 ve açık matematik problemleri (2 Aralık).** Tencent, 140 açık matematik problemini 7 öncü modelle denediğini, Hy4'ün 65 tanesini çözdüğünü ve Hammer nokta kaynaklı X-ışını probleminde onlarca yıldır açık kalan bir vakayı aştığını yazdı; yanıtları, Hy4'ün ham düşünce izlerini ve HyProver çoklu ajan sistemini açık yayımladı. Bunlar şirketin kendi iddiaları; bağımsız doğrulama yok. Kaynak: hunyuan.tencent.com (birincil). Bkz. #46.
- **2026-12-19 — Eliptik eğri saldırısı önerisi (16 Aralık ön baskısı).** Tsinghua Üniversitesi'nden Kaiyi Zhang, Codex üzerinde GPT-6.3 Astra ile yaklaşık 10 saatlik bir çalışmada, eliptik eğri ayrık logaritma problemini kuantum bilgisayar olmadan çözmeye yönelik yeni bir algoritma önerdi. Tahmine göre 256 bitlik bir anahtar için yaklaşık 2^151 adım gerekiyor; bilinen en iyi yöntem yaklaşık 2^128 adımda çözdüğü için pratik bir tehdit yok. Yazar, ön baskının hiçbir bölümünün henüz bir insan tarafından hem kontrol edilip hem anlaşılmadığını açıkça yazıyor; Bitcoin Core geliştiricisi Matt Corallo bunu "önemli bir teorik çatlak" olarak nitelendirdi. Kaynak: The Block, Decrypt, FT aktarımları (birden fazla bağımsız haber); bağımsız matematiksel doğrulama yok.
- **2026-12-10 — Claude ile cüce gezegen adayı (8 Aralık).** Toronto'da doktora öğrencisi N. Koblischke, Claude ile gökyüzü arşivlerini tarayarak Neptün ötesinde 700–900 km çaplı bir cüce gezegen adayı buldu; MIT'den bir ekip aynı nesneyi 16 Kasım'da bağımsız olarak bulmuştu. Kaynak: anthropic.com/research (birincil).
- **2026-11-25 — Riemann Hipotezi'nin Lean formalizasyonu.** Alpöge'nin Claude ile yaptığı formalizasyon Lean topluluğu ve Mathlib tarafından incelemeye alındı; `leanprover-community/riemann-hypothesis` deposunda temizleniyor.
- **Eski dönem özeti (Ekim–Kasım).** OpenAI, Yang–Mills ile ilgili sonuçları Lean'de yayımladı ve matris çarpımı üssünde ω=9/4 iddiasında bulundu; Axiom sonlu basit grupların sınıflandırmasını Lean'e aktarıyor; Anthropic 1.000 Fable 5.2 ajanının Fermat'nın Son Teoremi ispatını 30 saatte formalize ettiğini açıkladı (şirket iddiası); Google AlphaProof Code ve Antigravity ile Weil sanılarını uçtan uca formalize etti. OpenAI'ın 4 boyutlu Poincaré sanısıyla ilgili 177 sayfalık çürütme iddiası bağımsız olarak doğrulanmadı.

## İzlenecekler

- Zhang ön baskısının uzmanlarca incelenmesi (#49 ile ilişkili); Claude Conjectures'tan ilk deney sonuçları.
- GPT-Ada fizik ön baskılarının hakem değerlendirmesi; Tencent'in matematik çözümlerinin bağımsız kontrolü.

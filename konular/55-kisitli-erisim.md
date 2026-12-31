# #55 Kısıtlı ve kademeli model erişimi, araştırma engelleri

Tip: Tema · İlk görülme: 2026-12-22 (daha önce #2, #3, #26, #34 ve #53 altında dağınıktı) · Son güncelleme: 2026-12-31

## Şu anki durum

Öncü laboratuvarlar en güçlü modellerini ya da bazı yeteneklerini herkese açmak yerine kademeli ve kısıtlı veriyor. OpenAI, GPT-Ada'yı yalnızca başvuruyla seçilen ortaklara açan "Voyager" programını başlattı ve siber güvenlik için GPT-6.2 Cyber'i seçilmiş Daybreak Red müşterilerine verdi; Google, Gemini Titanium'u onaylı kurumlar için yeni bir "Fairwind Beacon" kademesinde tutuyor ve 23 Aralık'tan beri Gemini Helium'un siber savunma sürümünü de yalnızca onaylı Fairwind Programı hesaplarına açıyor. Anthropic ise bir sonraki Opus modelinden başlayarak LLM ön eğitim araştırmasını tüm kullanıcılar için engelliyor (kendi araştırma modelleri hariç) ve Opus 5.6'da biyoloji, siber güvenlik ve kriptografi isteklerini önceki bir modele yönlendiriyor. Microsoft CEO'su Nadella siber modellerin işlem gücü maliyetine yakın fiyatlanmasını önerdi. Bu uygulamalar bağımsız araştırmacıların, geliştiricilerin ve savunmacıların erişimini kimin belirlediği tartışmasını büyütüyor. Anthropic ayrıca Opus 5.6'yı "kapsanan model" sayıp sıfır veri saklamayı genel olarak kapattı: 30 günlük saklama varsayılan, eski sözleşmeli uygun şirketler için koşullu istisna var (#2).

## Kronoloji

- **2026-12-31 — Opus 5.6'da sıfır veri saklama kısıtı (Aralık sonu).** Opus 5.6 kapsanan model sayıldığı için 30 günlük saklama varsayılan; sıfır veri saklama yalnızca eski sözleşmesi olan uygun şirketlerde, kullanıcıların model istemi veremediği ürünlerde ve iç kullanımda sürüyor. Ayrıntılar #2'de. Kaynak: support.claude.com (birincil), The Decoder.
- **2026-12-25 — Gemini Helium for cyber (23 Aralık).** Google, Helium'un siber savunma sürümünü yalnızca onaylı Fairwind Programı hesaplarına API ile açtı; CodeMender ve Wiz Red Agent erişimi sonra. Ayrıntılar #3'te. Kaynak: blog.google (birincil).
- **2026-12-25 — Voyager ile animasyon önizlemesi (23 Aralık).** OpenAI, GPT-Ada'nın düzenlenebilir animasyonlar üretmesini seçilmiş ortaklara açık Voyager programı üzerinden gösterdi. Ayrıntılar #26'da. Kaynak: openai.com (birincil).
- **2026-12-22 — Opus 5.6'da yönlendirme ve ön eğitim engeli (21 Aralık).** Anthropic, bazı alanlardaki istekleri önceki modele yönlendiren sınıflandırıcıları bilerek sıkı tuttuğunu söylüyor; ön eğitim sınıflandırıcısı yalnızca Opus 5.6'da. Ayrıntılar #2'de. Kaynak: anthropic.com (birincil).
- **2026-12-22 — Voyager ve GPT-6.2 Cyber (21 Aralık).** OpenAI, GPT-Ada'yı başvuru üzerine seçilen ortaklara açtı; GPT-6.2 Cyber yalnızca Daybreak Red müşterilerinde ve GPT-6.3 Astra'nın normalde reddedeceği yetkili saldırı amaçlı testlere izin veriyor, ama hesap güvenliği ve izleme kontrolleriyle. Ayrıntılar #26'da. Kaynak: openai.com (birincil).
- **2026-12-22 — Gemini Titanium (16 Aralık).** Google, siber savunma modelini yalnızca onaylı kritik altyapı işletmecileri, müttefik hükümetler ve yetkili red-team sağlayıcıları için Fairwind Beacon kademesinde sundu. Ayrıntılar #3'te. Kaynak: blog.google (birincil).
- **2026-12-22 — Nadella: savunmacılara erken erişim ve maliyetine fiyat (20–21 Aralık).** Ayrıntılar #53'te. Kaynak: TechCrunch ve The Decoder.
- **2026-12-22 — Dokuz haneli özel erişim anlaşmaları iddiası (doğrulanmadı).** The Decoder, Axios'a dayanarak OpenAI ve Anthropic'in seçilmiş ortaklara yayımlanmamış modellere özel erişim için yüz milyonlarca dolarlık sözleşmeler önerdiğini yazdı; bazı şirketler bunu baskı aracı olarak görüyor. Axios sayfası açılmadı, tek ikincil kaynak.

## İzlenecekler

- Voyager'ın ilk ortakları ve GPT-Ada'nın genel erişime açılma planı; Titanium ve Helium for cyber'in Gemini for business ve CodeMender'a açılışı.
- Anthropic'in ön eğitim engeli ve yönlendirme sınıflandırıcıları üzerinde geri adım atıp atmayacağı; bağımsız güvenlik testçilerinin erişimi (Transluce'un testçi engelleri iddiası doğrulanmadı).
- Anthropic'in saklama kuralındaki istisnaları genişletip genişletmeyeceği ve kuralın gelecek modellere uygulanıp uygulanmayacağı.

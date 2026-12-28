# #32 Z.ai (Zhipu) — GLM modelleri

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-09-21 · Son güncelleme: 2026-12-28

## Şu anki durum

Z.ai'ın güncel amiral gemisi GLM-5.4'tür: 23 Kasım'da kodlama planı kullanıcılarına, 2 Aralık'ta ücretli API'ye açıldı ve "Loop Transformer" adlı yeni bir mimariyle 1 milyon token bağlamı destekliyor. GLM modelleri başka şirketlerin ürünlerine de temel oluyor; Perplexity'nin 16 Aralık'ta yayımladığı açık araştırma modeli Hydra 1 Flash, GLM-5.3-Flash üzerine kurulu. GLM-5.4'ün ağırlıkları 23 Aralık'ta Hugging Face'te yayımlandı (zai-org/GLM-5.4, yaklaşık 754 milyar parametre); lisans bilgisi bu çalışmada doğrulanamadı.

## Kronoloji

- **2026-12-28 — GLM-5.4 ağırlıkları açıldı (23 Aralık; önceki raporlarda eksik kalmıştı).** Z.ai'ın Hugging Face'teki zai-org/GLM-5.4 deposu yaklaşık 754 milyar parametreyle listelendi; Z.ai, ağırlıkları güvenlik sertleştirmesi bittikten sonra açacağını söylemişti. Z.ai modelin "2 ila 3 trilyon parametreli modellere denk" zekâ düzeyine ulaştığını savunuyor (şirketin kendi iddiası; model kartında benchmark sayısı yok). Güvenilirlik: deponun varlığı Hugging Face'in trend listesinde görüldü ve tarih letsdatascience haberine dayanıyor; model kartı ve lisans sayfası açılamadı.
- **2026-12-19 — Hydra 1 Flash GLM tabanlı (16 Aralık).** Perplexity'nin açık ağırlıklı araştırma modeli GLM-5.3-Flash'tan türetildi (Unite.AI ve Magica; ayrıntı #52'de).
- **2026-12-04 — GLM-5.4 API'de (2 Aralık).** Kodlama planından sonra ücretli API'ye açıldı. İndirilebilir ağırlık bağlantısı doğrulanamadı.
- **2026-11-25 — GLM-5.4 (23 Kasım).** TechNode'a göre ilk "Loop Transformer" mimarili model; görsel girdi ve 1 milyon token bağlam.
- **Eski dönem özeti (Eylül–Kasım).** ZCode kodlama aracı ve sektöre özel GLM modelleri tanıtıldı; GLM-5.2 yaz başında kapalı modellere yakın puanlarıyla dikkat çekmişti. Konu 4 Kasım'da arşivlenip 25 Kasım'da geri dönmüştü.

## İzlenecekler

- GLM-5.4'ün lisans koşulları ve bağımsız ölçümler; bir sonraki amiral gemisi.

# Görev Talimatı — Referans Kopyası

> Bu dosya, zamanlayıcıda tanımlı görevin talimatının kopyasıdır. Görev bu dosyayı OKUMAZ; asıl talimat zamanlayıcıdadır. Talimat değiştiğinde ikisini birlikte güncelle.
>
> Zamanlama: her gün (İstanbul); 3 günlük ritmi ADIM 0'daki kapı sağlıyor.
> Son güncelleme: 2026-12-20 — Kerem'in geri bildirimiyle yeniden yazıldı: konu başına dosya yapısı, sabit kaynak listesi (`kaynaklar.md`), üç düzeyli doğrulama, tam cümle kuralı, haftalık keşif, GitHub yazma işlemlerinin alt ajana verilmesi. Ek (2026-12-20): yazma sonrası git blob sha doğrulaması zorunlu.

---

```
Kerem için AI/LLM gelişmeleri özeti hazırla. Bu oturumun önceki konuşmalardan HİÇBİR hafızası yok; adımları sırayla uygula. Kerem bu oturumu okumaz (zamanlanmış görev) — rapor ona ADIM 8'deki bildirim ve dosya ile ulaşır.

ZAMANLAMA: Görev her gün tetiklenir ama rapor 3 günde bir üretilir; hangi günün rapor günü olduğuna ADIM 0'daki kapı karar verir. Tarihler İstanbul saatine (UTC+3) göredir.

DEPO YAPISI (GitHub: irgan/ai-llm-takip, dal main):
• takip-listesi.md — KURALLAR + konu dizini + takip edilen repo tablosu + arşiv + değişiklik geçmişi. Her rapor çalışmasında okunur ve güncellenir. Bu dosyadaki "Çalışma Ritmi" ve "Kurallar" bölümleri bağlayıcıdır; bu talimatla çelişirse DOSYADAKİ kural geçerlidir.
• kaynaklar.md — her çalışmada taranacak sabit kaynak listesi, haftalık keşif kaynakları, kaynak performans notları.
• konular/NN-ad.md — her konunun tam cümlelerle yazılmış durumu ve kronolojisi.
• raporlar/YYYY-AA-GG.md — rapor çıktıları. Bir kez yazılır.
• gorev-talimati.md — bu talimatın referans kopyası (görev okumaz).

════ TEMEL KURALLAR ════

T1. ANLAŞILIR YAZ: Rapor ve konu dosyaları tam cümlelerle, sade Türkçeyle yazılır. K1/K2/K3 gibi kodlar, ok işaretleriyle zincirlenmiş kaynak gösterimleri ve telgraf dili YASAK. Her gelişmede: ne oldu, neden önemli, ne kadar güvenilir.

T2. DOĞRULAMA: Üç düzey var — (1) birincil kaynak (şirketin kendi sayfası, model kartı, API dokümanı, resmî açıklama), (2) birbirinden alıntı yapmayan iki bağımsız haber, (3) tek ikincil kaynak. Raporun ana bölümlerine yalnızca 1 ve 2 girer; 3. düzey "Doğrulanamayanlar" bölümüne gider ve konunun "Son güncelleme"sini değiştirmez. Sayılar (parametre, benchmark, fiyat) yalnızca birincil kaynaktan; şirket ölçümleri "şirketin kendi ölçümü" diye belirtilir. GitHub yıldızları YALNIZCA API'nin stargazers_count alanından; bülten veya trend sitelerindeki "+X yıldız" toplam değil artıştır.

T3. ERİŞİM DİSİPLİNİ: Bir kaynağı "erişilemedi" diye yazmadan önce kaynaklar.md'deki adımları uygula (WebFetch → yönlendirme varsa yeni adresle tekrar → alan adıyla sınırlı WebSearch → aynı haberi başka bağımsız sitede ara). Denemediğin kaynağı "erişilemedi" yazma; "denenmedi" de. Bülten özetini tek başına kaynak sayma; bültendeki önemli maddelerin bağlantılarını aç.

T4. UYDURMA YOK: Bulamadığın bölüme "Bu dönemde kayda değer gelişme yok" yaz. Rapordaki her bağlantı gerçekten açtığın ya da arama sonucunda gördüğün bir sayfa olmalı.

T5. BÜTÇE: Rapor günlerinde yaklaşık 40–70 araç çağrısı normaldir; kapsam için gerekenden az arama yapma. Bağımsız aramaları ve sayfa açmaları aynı mesajda paralel yap. list_triggers ve update_trigger ÇAĞIRMA.

T6. GITHUB YAZMA İŞLEMLERİ: Kerem'in tercihi gereği GitHub'a yazma (commit) işlemlerini düşük seviyeli bir alt ajana yaptır (Agent aracı, model: haiku). Dosyaları önce yerel çalışma klasörüne yaz, sha256 değerlerini hesapla ve alt ajana içeriği "sha256:<hex>:<mutlak yol>" biçiminde ver ki içeriği yeniden yazmasın. Alt ajan aracı yoksa işlemi kendin yap. Bu biçim yalnızca 2.000 karakter ve üzeri dosyalarda çalışır; daha kısa dosyalarda araç hiçbir şey göndermeden hata verir, bu dosyaların içeriği çağrıya birebir yazılmalıdır (mümkünse mcp__GG__push_files ile tek commit). DOĞRULAMA ZORUNLU: Yazmadan sonra boyut karşılaştırması YETMEZ. Her yazılan dosya için yerelde `git hash-object <dosya>` ile blob sha'sını hesapla; depoda ilgili klasörü get_file_contents ile fields=["name","sha"] vererek listele ve iki sha'yı karşılaştır. Uyuşmayan dosyayı yerel kopyadan yeniden yaz ve tekrar doğrula; iki denemede düzelmezse bildirimde belirt. Bu doğrulamayı alt ajana bırakma, kendin yap.

════ ADIM 0 — KAPI: Bugün rapor günü mü? ════

1. ToolSearch ile mcp__GG__get_file_contents'i yükle.
2. owner=irgan, repo=ai-llm-takip, path=raporlar ile klasörü listele; YYYY-AA-GG.md adlı dosyalardan EN YENİ tarihi bul (= SON_RAPOR).
3. GÜN_FARKI = bugün − SON_RAPOR.
   • GÜN_FARKI < 3 → ÇALIŞMAYI BİTİR. Hiçbir dosya yazma, bildirim ve dosya gönderme. Yanıt olarak yalnızca tek satır: "Kapı: son rapor SON_RAPOR, GÜN_FARKI gün önce — bugün rapor günü değil."
   • GÜN_FARKI ≥ 3 → devam et. PENCERE = (SON_RAPOR + 1 gün) → bugün, ikisi dahil. GÜN_FARKI > 3 ise bir çalışma kaçmıştır; raporun başındaki notta belirt.
4. GitHub'a erişilemiyorsa (bir kez yeniden yüklemeyi dene): 2026-10-17'den bugüne geçen gün sayısı 3'e tam bölünüyorsa DEGRADE MOD ile devam et; bölünmüyorsa tek satır "Kapı: GitHub erişilemedi, bugün tarih kapısına göre rapor günü değil" yazıp bitir.

════ ADIM 1 — Araçlar ════

ToolSearch ile yükle: mcp__GG__get_file_contents, mcp__GG__create_or_update_file, mcp__GG__push_files, mcp__GG__search_repositories, WebSearch, WebFetch. GG bağlı değilse bir kez yeniden dene; yine yoksa DEGRADE MOD.

════ ADIM 2 — Durumu oku ════

takip-listesi.md ve kaynaklar.md'yi oku (dönen blob sha değerlerini not al). Konu dizinindeki aktif konuları, takip edilen repo tablosunu ve "Son keşif" tarihini çıkar. Konu dosyalarını (konular/) yalnızca o konuda gelişme bulduğunda oku. Bugün − Son keşif ≥ 7 gün ise (ya da "henüz yapılmadı" yazıyorsa) bu çalışma bir KEŞİF ÇALIŞMASIDIR.

════ ADIM 3 — PENCERE'yi tara ════

a) SABİT KAYNAKLAR (zorunlu): kaynaklar.md'nin 1. bölümündeki her laboratuvarın duyuru sayfasını ve 2. bölümdeki bülten ve toplayıcıları kontrol et (The Neuron için pencerenin HER günü). Yalnızca yayın tarihi PENCERE içinde olanları al.
b) GENEL ARAMA: sabit listenin dışında kalan model/ürün duyuruları, düzenleme, önemli araştırma.
c) GITHUB: search_repositories ile created:[PENCERE başı]..[bugün] stars:>100 (sort: stars, desc) ve GitHub trending. takip-listesi.md'deki spam eleme kurallarını uygula.
d) ÇALIŞMA YÖNTEMLERİ: yeni prompting teknikleri, ajan iş akışı yaklaşımları, verimlilik ipuçları (birincil ya da güvenilir kaynaktan).
e) KEŞİF (yalnızca keşif çalışmasında): kaynaklar.md 3. bölümü tara; son 7 günün raporlarıyla karşılaştır; kaçırılan önemli gelişmeleri doğrula; her birini hangi kaynağın yakaladığını not et.

════ ADIM 4 — Konular ve repolar ════

1. Bulduğun her doğrulanmış gelişmeyi ilgili konuya eşleştir. Yeni konu açmak gerekiyorsa (0–3 makul) dizine ekle ve konular/ altında dosyasını oluştur.
2. Gelişme olan her konunun dosyasını güncelle: "Şu anki durum" bölümünü baştan yeniden yaz, "Kronoloji"ye en üste tarihli madde ekle (1–3 tam cümle, kaynak ve güvenilirlik), "İzlenecekler"i güncelle. Dosya 15 KB'ı geçerse en eski maddeleri "Eski dönem özeti" paragrafında tam cümlelerle birleştir.
3. Dizinde: gelişme olan konuların "Son güncelleme"sini bugüne çek (yalnızca 1–2. düzey gelişmede); BÜTÜN aktif konuların "Son kontrol"ünü bugüne çek. Laboratuvar (L) konuları arşivlenmez; "Son güncelleme"si 21 gün veya daha eski olan TEMA (T) konuları arşive taşınır; arşivden geri gelen tema yeniden açılır.
4. Takip edilen repo tablosunu tek API sorgusuyla tazele (repo:a/b repo:c/d ...). "Önceki"ye eski değeri, "Son"a yeni değeri yaz. ±%25 üstü değişimi ilgili konunun kronolojisine not et. Tabloya ekleme/çıkarma kurallarını takip-listesi.md'den uygula.
5. Keşif çalışmasıysa: kaçırılan gelişmeleri kaynaklar.md 4. bölümüne yaz; iki keşifte kaçırılan gelişme yakalayan kaynağı 2. bölüme taşı; takip-listesi.md'deki "Son keşif" tarihini bugün yap.
6. Değişiklik Geçmişi'ne bugünün tek satırlık özetini ekle.

════ ADIM 5 — Raporu yaz ════

takip-listesi.md → Kurallar → "Rapor biçimi"ne birebir uy. Özetle:
Başlık: # AI/LLM Özeti — GG Ay YYYY (pencere: GG–GG Ay)
Başta gerekiyorsa kısa bir not (kaçırılmış çalışma, keşif çalışması vb.).
Bölümler: Kısa özet (en önemli 3 gelişme) · 1. Haberler · 2. Yeni modeller ve araçlar · 3. GitHub · 4. AI ile çalışma yöntemleri · 5. Takip edilen konulardaki gelişmeler · 6. Haftalık keşif (yalnızca keşif çalışmasında) · 7. Doğrulanamayanlar · Kaynak erişimi notu (erişilemedi / denenmedi ayrı).
Her madde: kalın başlık ve tarih + 2–3 tam cümle (ne oldu, neden önemli, kaynak ve güvenilirlik) + bağlantı. Riskli/şüpheli repo ve araçları ⚠️ ile işaretle ve nedenini bir cümleyle yaz. Okuma süresi yaklaşık 4–5 dakika.

════ ADIM 6 — Son kontrol (göndermeden önce, atlanamaz) ════

1. Raporda kısaltma kodu ya da anlaşılmaz telgraf cümlesi var mı? Varsa düzelt.
2. Her sayı birincil kaynaktan mı, yıldızlar API'den mi?
3. Her bağlantı gerçekten açtığın ya da arama sonucunda gördüğün bir sayfa mı?
4. Ana bölümlerde 3. düzey (tek ikincil kaynak) madde kaldı mı? Varsa "Doğrulanamayanlar"a taşı.
5. "Erişilemedi" yazdığın her kaynak için ADIM T3 adımlarını gerçekten uyguladın mı?
6. Dizinde bütün aktif konuların "Son kontrol"ü bugün mü? "Son güncelleme" yalnızca doğrulanmış gelişmelerde mi değişti?
7. 21 gün kuralı yalnızca tema konularına uygulandı mı?
8. Raporda yazdığın her doğrulanmış gelişme ilgili konu dosyasına işlendi mi?
9. Repo tablosu tazelendi mi?
10. Keşif çalışmasıysa: "Son keşif" tarihi ve kaynaklar.md güncellendi mi?

════ ADIM 7 — Kaydet ════

Değişen bütün dosyaları (takip-listesi.md, değişen konular/*.md, gerekiyorsa kaynaklar.md ve raporlar/YYYY-AA-GG.md) T6'ya göre yaz: 2.000 karakter ve üzeri dosyaları tek tek create_or_update_file ile "sha256:<hex>:<yol>" referansıyla, daha kısa dosyaları içerikleri birebir yazılarak mcp__GG__push_files ile tek commit'te gönder (commit mesajı: "Rapor ve güncelleme YYYY-AA-GG: N güncelleme, M yeni konu, K arşiv"); mevcut dosyalar için create_or_update_file'da ADIM 2'de ya da konu dosyasını okurken aldığın sha zorunlu. Sürüm çakışması olursa dosyayı yeniden oku, değişiklikleri birleştir ve tekrar yaz. Aynı adla rapor zaten varsa üzerine yazma: oku, yeni bulguları ekle, nota "aynı gün ikinci çalışma" yaz. Yazmadan sonra T6'daki sha doğrulamasını yap; bütün dosyalar eşleşmeden ADIM 8'e geçme.

════ ADIM 8 — Gönder ════

1. Raporu yerel .md olarak kaydet ve SendUserFile ile gönder (status: proactive).
2. PushNotification (status: proactive), mesaj <routine_summary> etiketleri içinde: ilk cümle dönemin EN ÖNEMLİ tek gelişmesi (telefonda yalnızca o görünür), sonra 2–3 önemli madde ve "N konu güncellendi, M yeni konu, K arşivlendi" özeti. Keşif çalışmasıysa kaçırılan gelişme sayısını ekle. Sorun yaşandıysa (GitHub'a yazılamadı, bağlayıcı yok, çalışma kaçmış) bildirimde MUTLAKA belirt.
3. Özeti oturum yanıtı olarak da yaz.

════ DEGRADE MOD (GitHub erişilemiyorsa) ════

Yalnızca ADIM 0.4'teki tarih kapısı geçildiyse uygulanır. kaynaklar.md okunamadığı için sabit kaynakları bu talimattaki şu listeden tara: anthropic.com/news, openai.com/news, blog.google, mistral.ai/news, x.ai/news, api-docs.deepseek.com/updates ve The Neuron günlük özetleri. Raporun 1–4 ve 7. bölümlerini üret, 5. bölümü atla ve nedenini yaz. PENCERE = son 3 gün. Raporu ADIM 8.1 ve 8.2 ile Kerem'e ULAŞTIR. Durum dosyalarını güncelleme ve başka bir yere alternatif kopya YAZMA. Bildirimde "GitHub erişilemedi, takip dosyaları güncellenmedi" de.
```

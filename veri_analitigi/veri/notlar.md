# Sınavın genel yapısı
*Kaynak: "Excel konular" kaydı (hocanın sınav öncesi anlatımı). Kayıt kısa ve yer yer anlaşılmıyor; dersin adı geçmiyor.*

- Toplam **9 soru**, süre **1 saat 15 dakika**. Önceki sorulara **geri dönme** hakkı tanınması konuşuldu.
- **Vize konularından 3 soru** gelir (sonradan bir tanesi çıkarılmış): **aykırı değer bulma**, **alan hesaplama**, **mevsimsel talep**.
- Bazı sorular **alt sorular** içerir (aynı veri üzerinden birden fazla soru). Seçenekli bir soruda "seçeneklerden altıyı işaretleyiniz" gibi yönergeye dikkat.
- Hoca yapay zekâ kullanımına karşı soruları yapay zekânın kolay çözemeyeceği şekilde (Excel/Orange işlemi gerektiren) hazırlıyor.

# Konu 1 — Excel soruları

## 1) Aykırı değer bulma (vizeden)
- Veri setindeki aykırı (uç) gözlemlerin bulunması.

## 2) Alan hesaplama (vizeden)
- Kayıtta ayrıntısı anlatılmıyor; vize notlarına bak.

## 3) Mevsimsel talep tahmini (vizeden)
- Adımlar: 1) her mevsim (çeyrek/ay) için **mevsimsellik indeksi** hesaplanır = o mevsimin ortalaması / genel ortalama; 2) **doğrusal regresyon** denklemi kurulur ya da hazır verilir (ŷ = a + b·t); 3) ilgili dönemin trend değeri bulunup **mevsimsellik indeksiyle çarpılır** → mevsimsel talep tahmini.
- Denklem soruda hazır verilebilir; sorulan genelde belirli bir dönemin **tahmini satış** değeridir.

## 4) Filtreleme ve "değerleri yapıştır" (en sık hata)
- Soru tipi: "35 numaralı kaydı filtrele…", ardından "bu veri setinde sadece **kulaklıklara** bak…" gibi ardışık filtreler.
- Doğru yol: ilk filtre sonucu gelen listeyi **yeni bir sayfaya "değerleri yapıştır"** ile aktar; ikinci filtreyi (kulaklık) **boş yeni bir sayfaya** yine değer olarak aktarıp oradan devam et. Sonraki işlemler kolaydır.
- **Sık hata:** filtrelenmiş görünümdeyken aktarmadan işlem yapmak ya da "değerleri yapıştır"ın ne işe yaradığını bilmemek (formül/gizli satırlar da kopyalanır).

## 5) Uzaklık — Minkowski
- Soru: "Şu iki gözlem arasındaki **Minkowski uzaklığı** nedir?" veya "Bu veri setindeki **en büyük uzaklık** hangi iki gözlem arasındadır?" Excel'de ya da Orange'da yapılabilir.
- **Minkowski uzaklığı:** d(A, B) = (Σ |aᵢ − bᵢ|ᵖ)^(1/p). **p = 1 → Manhattan** (farkların mutlak toplamı), **p = 2 → Öklid** (farkların karelerinin toplamının karekökü).

# Konu 2 — Orange soruları

## 6) Model testi — Test & Score (AUC)
- İki widget önemli: **Test & Score** (model testi) ve **Predictions** (tahmin).
- Soru tipi: "Lojistik regresyon (ya da **Random Forest**) modeli kurulur; bu veri setinde **AUC değeri nedir?**" → Test & Score çıktısındaki AUC okunur.
- **AUC:** ROC eğrisinin altında kalan alan; 1'e yaklaştıkça model sınıfları daha iyi ayırır, 0,5 rastgele tahmin düzeyidir.

## 7) Tahmin — Predictions
- Hem **eğitim verisi** hem **tahmin edilecek veri** verilir: "Eğitim verisindeki etiketlere göre (ör. Random Forest ile) tahmin verisindeki değerler nedir?"

## Select Rows ile kendi verini seçmek
- Her öğrenciye farklı veri düşer: "ID numarası 44–54 arası size ait", "şundan büyük olanlar sizindir", "grubunuz D" gibi. Önce bu satırları seçmek gerekir.
- Excel'de temizlemek yerine Orange'daki **Select Rows** widget'ı önerilir; soruda nasıl yapılacağı tarif edilir. Hem model testinde hem tahminde önce Select Rows yapılır.

## 8–9) Kümeleme ve siluet skoru
- **k-means** ile kümeleme yapılır; farklı küme sayıları için **siluet skorlarına** bakılır ve **en yüksek siluet skorunu veren k** seçilir (ör. 3 küme 0,6; 4 küme 0,7; 5 küme 0,3 → **4 küme**).
- Sorular: "en uygun küme sayısı için siluet skoru nedir?", "veriyi tabloya bağladığında X hangi kümenin elemanı?", "İngiltere/Almanya ile aynı kümede olan diğer ülkeler hangileri?"
- **Siluet skoru:** −1 ile 1 arası; 1'e yaklaştıkça gözlem kendi kümesine iyi oturmuş, kümeler iyi ayrışmıştır.

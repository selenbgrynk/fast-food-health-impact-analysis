# Fast Food Tüketiminin Sağlık Üzerindeki Etkisi (Regresyon Analizi)

**Canlı Rapor:** [İnteraktif HTML Raporunu Görüntülemek İçin Tıklayın](https://selenbgrynk.github.io/fast-food-health-impact-analysis/)

Bu proje, fast food tüketimi ve yaşam tarzı alışkanlıklarının genel sağlık skoru (`Overall_Health_Score`) üzerindeki etkisini R dili kullanarak çoklu doğrusal regresyon analizi ile incelemektedir.

## Projenin Amacı ve Kapsamı
* Veri setindeki eksik gözlemlerin kontrolü ve değişkenler arası korelasyonların incelenmesi
* %80 eğitim (train) ve %20 test (test) ayrımı ile model performansının değerlendirilmesi
* Çift yönlü (both) stepwise yöntemi ile en uygun değişkenlerin seçilmesi
* Model varsayımlarının (sabit varyans, normallik, çoklu doğrusallık) test edilmesi
* Aykırı değer analizi (Cook's Distance) ve normallik varsayımını iyileştirmek adına logaritmik dönüşüm uygulanması

## Kullanılan Yöntemler ve R Paketleri
* **Regresyon ve Değişken Seçimi:** `stats` (`lm`, `step`), `caret`
* **Varsayım Testleri:** `lmtest` (Breusch-Pagan), `stats` (Shapiro-Wilk), `faraway` (VIF)
* **Veri İnceleme ve Raporlama:** `mice`, `dplyr`, `broom`, `ggplot2`, `ggpubr`, R Markdown

## Öne Çıkan Bulgular
* **Değişken Seçimi:** Çift yönlü stepwise yöntemi ile kurulan `model2`, tüm değişkenleri içeren `model1`'e kıyasla daha düşük AIC (3080.7) ve BIC (3089.6) değerleri vermiştir.
* **Varsayım Kontrolleri:**
  * Breusch-Pagan testi (p = 0.657 > 0.05) sonucunda değişen varyans problemi tespit edilmemiştir.
  * Shapiro-Wilk testi ile normallik varsayımında sapma görülmesi üzerine Cook's Distance (4/n eşik değeri) ile aykırı gözlemler temizlenmiş ve bağımlı değişkene `log` dönüşümü uygulanmıştır.
  * Nihai modelde (`model2rem1`) VIF değerlerinin tümü 5'in altındadır; çoklu doğrusallık problemi bulunmamaktadır.
* **Nihai Model:** Test seti üzerinde geri dönüştürülmüş tahminlerle hesaplanan $R^2$, RMSE ve MAE metrikleri doğrultusunda `model2rem1` nihai model olarak seçilmiştir.

## Dosya Yapısı
* `proje.Rmd`: Analizin tüm R kodlarını ve açıklamalarını içeren R Markdown dosyası
* `index.html`: GitHub Pages üzerinden yayınlanan interaktif HTML raporu
* `fastfood.csv`: Analizde kullanılan veri seti

## Katkıda Bulunanlar
* Melda Taçyıldız
* Selen Bağrıyanık
* Kutay Kabak

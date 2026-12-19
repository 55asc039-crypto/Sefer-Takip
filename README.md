# Sefer Takip – Android APK

Bu depo, çevrimdışı çalışan Sefer Takip Android uygulamasının kaynak kodudur.

## APK oluşturma

1. Bu klasördeki tüm dosyaları GitHub deposunun ana dizinine yükleyin. `.github/workflows/build-apk.yml` dosyasını ve `.github` klasörünü de yükleyin.
2. GitHub deposunda **Actions** sekmesini açın.
3. **Sefer Takip APK Oluştur** iş akışını seçin.
4. **Run workflow** düğmesine basın.
5. İşlem tamamlandığında sayfanın altındaki **Artifacts** bölümünden `Sefer-Takip-APK` dosyasını indirin.
6. ZIP içindeki `Sefer-Takip.apk` dosyasını Android telefona kurun. İlk kurulumda tarayıcı/dosya yöneticisi için bilinmeyen uygulama yükleme izni gerekebilir.

## Rapor dışa aktarma

- **PDF / Yazdır:** Android'in sistem yazdırma ekranını açar. Buradan “PDF olarak kaydet” seçilebilir.
- **JPG:** Raporu JPEG görüntüsü olarak üretir ve Android dosya kaydetme penceresiyle seçilen konuma kaydeder.
- **Excel:** Gerçek `.xlsx` çalışma kitabı oluşturur; başlık satırı biçimlendirilmiştir ve ilk satır sabitlenmiştir.

Rapor dosyaları cihazda seçilen konuma kaydedilir. Uygulama kayıtları ve rapor hesaplamaları cihazın yerel depolamasında çalışır; internet bağlantısı rapor üretmek için gerekmez.

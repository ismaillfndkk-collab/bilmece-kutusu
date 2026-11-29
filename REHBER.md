# 🍁 Bilmece Kutusu: Sesli Oyunlar — Yayınlama ve Kurulum Rehberi 🌰

Tüm dosyalarınız eksiksiz olarak hazırlandı ve bu klasöre toplandı. Bu rehber, uygulamanızı hiçbir teknik bilgiye ihtiyaç duymadan Google Play Store'da yayına almanızı sağlayacak adımları içerir.

---

## 📂 Klasördeki Dosyalar Nelerdir?

1. **`index.html`**: Uygulamanın kendisi! 300 özgün bilmece ve "Bil Bakalım!" sorusu, 12 temalı paket, 14 hayvan rozeti, Yolculuk Modu ve Ebeveyn Kilidi'ni içerir.
   - *Hemen denemek için:* Dosyaya çift tıklayın; Chrome veya Edge tarayıcınızda doğrudan açılır ve oynanabilir.
2. **`ikon_512x512.png`**: Google Play Store için zorunlu olan 512×512 piksel, tam kare, çınar yaprağı ve fındık detaylı uygulama ikonu.
3. **`kapak_1024x500.png`**: Google Play vitrini için zorunlu olan 1024×500 piksel özellik grafiği (Feature Graphic).
4. **`gizlilik_politikasi.html`**: Google Play Aile Politikası (Families Policy) için zorunlu Türkçe ve İngilizce gizlilik politikası.
5. **`google_play_magaza_metinleri.txt`**: Uygulama adı, kısa ve tam açıklama, PEGI 3 / IARC anket cevapları ve ret yememeniz için form kopyaları.
6. **`bilmece_kutusu_ses_uretici_300.ipynb`**: Google Colab üzerinden tek tıkla 990 Türkçe MP3 sesini üreten hazır araç.
7. **`bilmece_kutusu_300_icerik.csv`**: 300 sorunun ve şıklarının yer aldığı yedek veri tablosu.

---

## 🚀 Kalan 3 Adım (Sırayla Yapılacaklar)

### 1. Adım: 990 Türkçe MP3 Sesini Üretme (~10 Dakika)

Uygulamanız şu an bilgisayardaki Türkçe sesle çalışabilir durumdadır. Ancak mağazada profesyonel, çocuk masal anlatıcısı sıcaklığında bir ses olması için sesleri üretmeniz önerilir:

1. **OpenAI Hesabı Açın & Bakiye Yükleyin:**
   - Tarayıcınızdan [platform.openai.com](https://platform.openai.com) adresine gidin ve Google hesabınızla giriş yapın.
   - Sağ üstteki dişli simgesinden **Settings > Billing** sekmesine gidin.
   - **Add to credit balance** diyerek minimum tutar olan **5 $** (~255 TL) yükleyin (300 sorunun tamamı yaklaşık 1 $ harcar, kalan bakiye hesabınızda kalır).
2. **API Anahtarı Alın:**
   - Sol menüden **API keys** sekmesine girip **Create new secret key** butonuna tıklayın.
   - İsim olarak `BilmeceKutusu` yazıp oluşturun ve ekranda çıkan `sk-...` kodunu kopyalayın.
3. **Google Colab'da Sesleri İndirin:**
   - [colab.research.google.com](https://colab.research.google.com) adresine gidin.
   - **Yükle (Upload)** sekmesinden bu klasördeki `bilmece_kutusu_ses_uretici_300.ipynb` dosyasını seçin.
   - **1. Adım:** `API_ANAHTARI` kutusuna `sk-...` anahtarınızı yapıştırın ve solundaki ▶ (Oynat) tuşuna basın.
   - **2. Adım:** ▶ tuşuna basarak 1 örnek soruyu dinleyin (isteğe göre `coral`, `nova`, `shimmer` seslerini seçebilirsiniz).
   - **3. Adım:** ▶ tuşuna basın; 6–10 dakika içinde tüm 990 ses üretilip `bilmece_kutusu_sesler_300.zip` olarak bilgisayarınıza otomatik iner.
4. **Sesleri Klasöre Çıkarın:**
   - İnen ZIP dosyasını bu klasörün içine `sesler` adıyla çıkartın (yani `index.html` ile `sesler/` klasörü yan yana olmalıdır).

---

### 2. Adım: Gizlilik Politikasını Ücretsiz Yayınlama (~2 Dakika)

Google Play, çocuk uygulamaları için çalışan bir gizlilik politikası web linki ister:

1. Bu klasördeki `gizlilik_politikasi.html` dosyasını Not Defteri ile açın.
2. İçindeki `[E-POSTA_ADRESINIZ@GMAIL.COM]` yazan **iki yere** kendi Gmail adresinizi yazıp kaydedin.
3. [app.netlify.com/drop](https://app.netlify.com/drop) adresine gidin (ücretsiz hesap açın).
4. `gizlilik_politikasi.html` dosyasının adını `index.html` yapıp tek bir boş klasörün içine koyun ve bu klasörü Netlify Drop sayfasına sürükleyip bırakın.
5. Sayfanın size verdiği `https://....netlify.app` linkini kopyalayın. Artık Play Console'daki "Gizlilik Politikası" kutusuna yapıştıracağınız linkiniz hazır!

---

### 3. Adım: Android Uygulamasına (.aab) Dönüştürme ve Mağaza

1. `index.html` dosyasını ve `sesler` klasörünü tek bir ZIP dosyası yapın.
2. [WebIntoApp.com](https://www.webintoapp.com) veya ücretsiz GitHub Actions aracıyla ZIP dosyasını yükleyin; isim olarak **Bilmece Kutusu**, ikon olarak `ikon_512x512.png` dosyasını seçin ve Google Play için hazır **`.aab`** dosyanızı indirin.
3. Google Play Console ($25 tek seferlik kayıt) açıp:
   - Uygulama metinlerini `google_play_magaza_metinleri.txt` dosyasından kopyalayıp yapıştırın.
   - İkon (`ikon_512x512.png`) ve kapak görselini (`kapak_1024x500.png`) yükleyin.
   - `.aab` dosyasını Kapalı Test bölümüne yükleyin.
   - 14 günlük test süreci sonunda mağazada yayına gönderin!

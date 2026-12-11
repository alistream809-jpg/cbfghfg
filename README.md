# YourAI — Android AI Asistanı

Kotlin · Jetpack Compose · Material 3 · MVVM · Room · DataStore · Android Keystore · Gemini API

## APK nasıl alınır?

**A) GitHub Actions (önerilen, bilgisayar gerekmez)**
1. Bu klasörü bir GitHub deposuna yükle (`main` dalı).
2. Depoda **Actions → Build YourAI APK** çalışır (veya *Run workflow* ile elle başlat).
3. Bittiğinde çalışma sayfasının altındaki **Artifacts** bölümünden `YourAI-debug-apk` indir, telefona kur.
4. `v1.0.0` gibi bir etiket (tag) gönderirsen APK otomatik **GitHub Release**'e eklenir.

İmzalı sürüm için (isteğe bağlı) depo *Secrets* alanına: `KEYSTORE_B64` (base64 .jks), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

**B) Android Studio**
Klasörü aç → Gradle sync → *Run* veya `Build > Build APK(s)`. (Studio, Gradle wrapper'ı kendisi oluşturur.)

## İlk kullanım
1. https://aistudio.google.com/apikey adresinden ücretsiz Gemini API anahtarı al.
2. Uygulamada anahtarı yapıştır → **Bağlan** (anahtar doğrulanır, modeller listelenir).
3. Konuş veya yaz: "Pilimi kontrol et", "YouTube'u aç", "Wi-Fi ayarlarına götür", "Parlaklığı %60 yap".

## Mimari
```
core/    SecureStore (Keystore AES-GCM), SettingsRepo (DataStore), Entitlements (Free/Premium)
data/    Room: sohbetler, mesajlar, hafıza
ai/      AiProvider arayüzü + GeminiProvider (akış, doğrulama, hata eşleme, web araştırması)
agent/   ToolRegistry (katı doğrulamalı araç şemaları) + AgentRunner (planla → doğrula → onayla → yürüt → doğrula → açıkla)
phone/   PhoneController (resmi Android API'leri; her işlem sonrası okuyup doğrular)
voice/   SpeechRecognizer + TextToSpeech
ui/      Tema, cam efekti bileşenleri, AI küresi, 13 ekran
vm/      MainViewModel (bağlantı/ayar/hafıza), ChatViewModel (sohbet/ajan/ses)
```
Yeni sağlayıcı (OpenAI, Anthropic): `AiProvider` arayüzünü uygulayıp `AppContainer`'da değiştir.

## Android'in gerçek sınırları (aşılamaz, uygulama dürüstçe söyler)
- Wi-Fi / Bluetooth / uçak modu / mobil veri Android 10+ sürümlerinde uygulamalarca doğrudan açılıp kapatılamaz → ilgili ayar sayfası açılır.
- Parlaklık için kullanıcı "Sistem ayarlarını değiştirme" iznini sistem ekranından kendisi verir.
- Uygulama kurma/silme, başka uygulamaların içini kontrol, ekran görüntüsü alma, duvar kâğıdını sessizce değiştirme yoktur (duvar kâğıdı seçici açılır; kullanıcı onaylar).
- Uygulama bazlı depolama kullanımı üçüncü taraf uygulamalara kapalıdır → Ayarlar > Depolama açılır.
- Model hiçbir zaman kod/kabuk komutu çalıştıramaz; yalnızca `Tools.kt` içindeki doğrulanmış araçları çağırabilir.

## İstemci tarafı API anahtarı uyarısı
Anahtar cihazda çözülüp Google'a doğrudan gönderilir. Rootlu cihaz veya trafik analiziyle ele geçirilebilir. Ticari sürümde: kendi sunucunda bir proxy kullan, anahtara kota/kısıt koy.

## Premium / Abonelik
Yetki sistemi (`Entitlements`) hazırdır; **Google Play Billing henüz bağlı değildir** ve sahte satın alma yoktur. Billing Library ekleyip satın alma sonucunda `K.PLAN = "premium"` yazman yeterlidir (sunucu doğrulaması önerilir).

## Bilinen eksikler / yapılacaklar
- Gizlilik politikası ve kullanım şartları taslaktır; yayından önce hukuki inceleme gerekir.
- Uygulama arayüzü şimdilik Türkçedir (strings.xml'e taşınabilir).
- Proje bu ortamda derlenip cihazda test edilmedi; ilk derlemede çıkan hatalar düzeltilmelidir.

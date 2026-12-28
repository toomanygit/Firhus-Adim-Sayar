# Firhus Adımsayar — Android APK Oluşturma Rehberi

Bu klasör, **Firhus Adımsayar** uygulamasını Capacitor ile Android `.apk` dosyasına dönüştürmek için hazırdır.

## Yöntem 1: Android Studio olmadan ücretsiz APK alma (GitHub Actions)

1. [GitHub](https://github.com/new) üzerinden yeni bir depo (repository) oluşturun.
2. Bu klasörün **içindeki tüm dosyaları** (`.github/workflows/build-apk.yml` dahil) depoya yükleyin.
3. Deponun üst menüsünden **Actions** sekmesine tıklayın.
4. **Build Firhus Adımsayar APK** iş akışı otomatik çalışır (çalışmazsa sağdan **Run workflow** deyin).
5. İşlem yeşil tik ile bitince içine girip alttaki **Artifacts** bölümünden **`firhus-adimsayar-debug-apk`** dosyasını indirin.
6. İnen zip dosyasının içindeki **`app-debug.apk`** dosyasını Android telefonunuza gönderip kurun (telefon sorarsa "Bilinmeyen uygulamalara izin ver" seçeneğini onaylayın).

## Yöntem 2: Bilgisayarda Android Studio ile APK alma

Gereksinimler: Node.js 20+ ve Android Studio.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio açıldıktan sonra üst menüden:
**Build > Build Bundle(s) / APK(s) > Build APK(s)** yolunu izleyin.

> **iOS notu:** Aynı proje macOS ve Xcode üzerinde `npx cap add ios && npx cap open ios` komutlarıyla iPhone'a da derlenebilir.

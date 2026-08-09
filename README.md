# Jarvis Sesli Asistan

## Kurulum
1. Android Studio'da projeyi aç.
2. `BuildConfigKeys.kt` içindeki `CLAUDE_API_KEY` değerini kendi Anthropic API anahtarınla değiştir.
   API anahtarını https://console.anthropic.com adresinden alabilirsin.
3. Uygulamayı çalıştır, mikrofon iznini ver, "Jarvis'i Başlat" butonuna bas.
4. "Jarvis, [komut]" diyerek konuş. Örnek: "Jarvis, hava durumu nasıl?"

## Nasıl çalışıyor
- `VoiceAssistantService`: Foreground service, sürekli mikrofonu dinler,
  "jarvis" kelimesini duyunca sonrasını komut olarak alır.
- `ClaudeClient`: Komutu Claude API'ye gönderir, konuşma geçmişini tutar.
- Cevap TextToSpeech ile sesli okunur.

## Önemli sınırlar (bunlar Android'in kendi kısıtları, atlatılamaz)
- Android 8+ arka plan servisleri foreground bildirim olmadan birkaç dakikada öldürülür - bu yüzden bildirim kalıcı.
- Bazı üreticiler (Xiaomi, Huawei, Samsung agresif pil modu) ek olarak
  "pil optimizasyonundan muaf tut" izni ister - kullanıcı ayarlardan manuel vermeli.
- Sürekli mikrofon dinleme pil tüketir; gerçek bir wake-word motoru (Porcupine, Vosk vb.)
  kullanmak SpeechRecognizer'ın sürekli açık kalmasından çok daha verimli olur.
- SMS okuma, arama yapma, diğer uygulamaları kontrol etme gibi ek yetkiler
  her biri ayrı runtime permission ister ve Play Store'da açıklama gerektirir.

## Sıradaki adımlar (istersen ekleyebilirim)
- Gerçek wake-word motoru entegrasyonu (Porcupine ücretsiz tier)
- Bildirim okuma / özel komutlar (alarm kur, müzik çal, uygulama aç)
- API anahtarını EncryptedSharedPreferences'ta güvenli saklama

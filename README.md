<p align="center">
  <img src="sessizkopru_banner.png" alt="Sessiz Köprü" width="100%" />
</p>

<h1 align="center">Sessiz Köprü</h1>
<p align="center"><i>İşitme, konuşma ve hareket engelli depremzedeler için ESP32 tabanlı afet iletişim sistemi</i></p>

---

## Bu proje ne yapıyor?

Bir depremde enkaz altında kalan işitme veya konuşma engelli bir birey, sesle yardım
isteyemez; bir kurtarıcının seslenmesini de duyamaz. Sessiz Köprü, bu boşluğu dolduran
iki parçalı bir sistem:

- **Bileklik (ESP32-C3)** — tek butonla SOS gönderir, kurtarıcı yaklaştıkça otomatik
  olarak titreşir/uyarır
- **Kurtarıcı modülü (ESP32-S3)** — SOS'u ekranda ve buzzer ile bildirir, sinyal gücüne
  göre mesafe tahmini gösterir

## Öne çıkan özellikler

- 🚨 Tek butonla SOS gönderimi, kurtarıcıdan 3 titreşimli onay
- 📡 Bluetooth sinyal gücüne (RSSI) göre otomatik yakınlık uyarısı — çığ dedektörü mantığı
- 🩺 Kayıtlı kan grubu / alerji bilgisinin SOS ile birlikte otomatik iletimi
- 🔋 Kritik pil seviyesinde otomatik son uyarı sinyali
- ✅ Gerçek saha testi: 2 duvar arkasından kesintisiz çalıştığı doğrulandı

## Görseller

<p align="center">
  <img src="crop_bileklik_govde.png" width="45%" />
  <img src="crop_kurtarici_govde.png" width="45%" />
</p>
<p align="center"><i>Sol: bileklik gövdesi · Sağ: kurtarıcı gövdesi (3D baskıya hazır tasarımlar)</i></p>

## Teknoloji yığını

| Katman | Teknoloji |
|---|---|
| Mikrodenetleyici | ESP32-C3 (bileklik), ESP32-S3 (kurtarıcı) |
| Haberleşme | Bluetooth Low Energy (BLE) |
| Ekran | SSD1306 OLED (128×32) |
| Güç | LiPo pil, TP4056 şarj devresi, MT3608 boost converter |
| 3D tasarım | Özel muhafaza kutuları (STL) |

## Neden kaynak kod burada değil?

Bu proje aktif geliştirme aşamasında ve tasarımın korunması için kaynak kodu şu an
paylaşılmıyor. Bu repo, projenin kapsamını ve gerçekten çalıştığını göstermek için bir
vitrin niteliğinde. Teknik detaylar, mimari ve kullanım senaryoları için detaylı proje
dosyasına bakabilirsiniz.

📄 **Detaylı teknik dosya:** *(başvuru dosyasındaki PDF'e bağlantı buraya eklenecek)*

---

<p align="center"><i>Bu proje, Kıvanç tarafından üniversite başvurusu kapsamında geliştirilmektedir.</i><br>
📧 kivanckarahasan04@gmail.com</p>

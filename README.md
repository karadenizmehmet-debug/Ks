# Şifre Kasası (Ks)

Telefonda çalışan, tek ana şifreyle şifrelenmiş yerel şifre kasası (PWA).

- **Adres:** https://karadenizmehmet-debug.github.io/Ks/
- **Şifreleme:** ana şifreden PBKDF2-SHA256 (600.000 tur) ile anahtar türetilir, kayıtlar AES-GCM-256 ile şifrelenip bu cihazın tarayıcısında saklanır. Google Drive yedeği açılırsa yalnız şifreli kasa kendi Drive'ına gönderilir (`drive.file` izni).
- **Desen kilidi (isteğe bağlı):** kasa anahtarı, desen ve cihazdan dışarı aktarılamayan bir anahtarla sarılıp yalnız bu cihazda (IndexedDB) durur; yedeğe girmez. 5 yanlış denemede silinir, ana şifre istenir.
- **Kilit:** 3 dakika hareketsizlikte ya da 5 dakikadan uzun arka planda kalınca kasa kilitlenir.
- **Yedek:** kasayı düzenli dışa aktar. Tarayıcı verisi silinirse ya da telefon değişirse yedek olmadan kayıtlar geri gelmez.
- **Ana şifre kurtarılamaz:** unutulursa kasadaki kayıtlar açılamaz.

## Sürüm

Sürüm `index.html` içindeki `VER` sabitinde ve `sw.js` önbellek adında tutulur; ikisi birlikte artırılır.

## Lisans

© Mehmet Karadeniz, 2026-2027. Tüm hakları saklıdır. Ayrıntı için [LICENSE](LICENSE) dosyasına bak.

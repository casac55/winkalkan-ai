# Güvenlik Politikası (Security Policy) — WinKalkan AI

- WinKalkan AI yalnızca kullanıcının açık onayıyla Windows işlemlerini çalıştırır.
- Tehlikeli sistem komutları (`Format-Volume`, `bcdedit /delete`, antivirüs/güvenlik duvarını tamamen kapatma, `IEX`) yerleşik güvenlik motoru tarafından engellenir.
- 3. parti uygulama kurulumlarında Windows Defender gerçek zamanlı koruma kontrolü ve kurulum sonrası hızlı tarama zorunludur.
- Ebeveyn şifreleri düz metin saklanmaz; tuzlanmış `PBKDF2-HMAC-SHA256` özeti kullanılır.
- Bir güvenlik açığı tespit ederseniz lütfen herkese açık Issue açmak yerine depo sahibine doğrudan özel olarak bildirin.

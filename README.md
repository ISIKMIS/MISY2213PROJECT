# MISY2213 Project

FMV Işık Üniversitesi **MISY2213** dersi dönem projesi.

## Teknoloji Yığını
- **Frontend:** HTML, CSS
- **Backend:** Java

## Ekip Çalışma Kuralları (Conflict Önleme)
1. **Her işe `main`'i güncelleyerek başla:**
   ```bash
   git checkout main
   git pull origin main
   ```
2. **Kendi görevin için yeni branch aç (`main`'e direkt push atma):**
   ```bash
   git checkout -b feat/gorev-adi
   ```
3. **Küçük ve odaklı commit'ler at, pushla:**
   ```bash
   git add .
   git commit -m "feat: kısa açıklama"
   git push -u origin feat/gorev-adi
   ```
4. **GitHub üzerinden `main` branch'ine Pull Request (PR) aç:**
   - Senden önce başka bir PR birleştirildiyse, merge etmeden önce PR sayfasındaki **Update branch** butonuna bas.
   - Merge sonrası eski branch otomatik silinir; yeni görev için tekrar `main`'den yeni branch aç.
5. **Aynı dosyayı aynı anda düzenleme:** HTML/CSS/Java dosyalarını görev bazlı bölüşün; ortak dosyalarda değişiklik yapmadan ekibe haber verin.

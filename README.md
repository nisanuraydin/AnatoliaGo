# Anatolia Go 🌍 (ibp-project)

Internet Based Programming dersi için geliştirilen, kullanıcıların Türkiye içindeki şehirleri, tarihi yerleri, müzeleri ve yeme-içme mekanlarını keşfedebileceği etkileşimli harita tabanlı web projesi.

## 🚀 Teknolojiler
- **Frontend:** HTML5, CSS3, Bootstrap 5, Vanilla JavaScript
- **Harita API:** Leaflet.js & OpenStreetMap
- **Backend:** PHP (PDO ile Veritabanı bağlantısı)
- **Veritabanı:** MySQL

## 🛠️ Kurulum ve Çalıştırma (XAMPP)
1. Bilgisayarınıza **XAMPP** kurun.
2. Projeyi XAMPP'ın kurulu olduğu dizindeki htdocs klasörünün içine taşıyın veya klonlayın (C:\xampp\htdocs\ibp-project).
3. XAMPP Control Panel'den **Apache** ve **MySQL** servislerini başlatın ("Start").
4. Tarayıcıdan http://localhost/phpmyadmin adresine gidin.
5. turkey_routes adında yeni bir veritabanı oluşturun (Karakter Seti: utf8mb4_general_ci).
6. Şema + veri için database/seed.sql dosyasını **İçe Aktar (Import)** ile yükleyin. Yalnızca şema gerekiyorsa database/schema.sql dosyasını içe aktarın.
7. Eğer MySQL şifreniz varsa includes/db_connect.php dosyasını kendinize göre güncelleyin.
8. Tarayıcınızdan http://localhost/ibp-project/public/index.php adresine giderek projeyi çalıştırın.

## 📌 Durum ve Analiz Özeti
- Frontend arayüz ve sayfa tutarlılığı büyük ölçüde tamamlandı (TR dil birliği sağlandı).
- Harita sayfası Leaflet entegrasyonu stabil ve çalışır durumda.
- Arama akışı (ana sayfa + explore) hazır; sonuçlar şehir öncelikli filtreleniyor.
- Backend tarafında temel DB bağlantısı ve örnek arama API’leri mevcut.
- CRUD, auth, admin işlemleri ve standart hata/validasyon katmanı eksik.
- Veritabanı şeması güncellendi; seed veri hazır.

## 🔜 Önerilen Sıradaki Adımlar
1. Seed veriyi yükle ve schema ile uyumu doğrula.
2. Konum liste/detay endpoint’lerini yaz (locations).
3. Rota liste/detay endpoint’lerini yaz (routes).
4. Frontend kartlarını API verisine bağla (index, explore, map, routes).
5. Auth + admin CRUD süreçlerini başlat.

## 👨‍💻 Ekip Çalışması İçin Git Kuralları
**Lütfen kodları doğrudan main dalına (branch) göndermeyin!** Ekip arkadaşlarınızla kodların karışmaması için aşağıdaki adımları uygulayın:

1. Kendi çalışma dalınızı (branch) oluşturun ve o dala geçin:
   `git checkout -b isminiz-goreviniz`
2. Değişikliklerinizi yapıp test ettikten sonra kaydedin:
   `git add .`
   `git commit -m "Harita sayfası tasarımı güncellendi"`
3. Yaptığınız değişiklikleri GitHub'a kendi dalınızla gönderin:
   `git push -u origin dal-adiniz`

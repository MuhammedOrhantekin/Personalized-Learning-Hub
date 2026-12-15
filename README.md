# Personalized Learning Hub

Eğitim merkezlerinde öğrenci, eğitmen ve yönetici süreçlerini yöneten web uygulamasıdır.

## 📖 Genel bakış
- Öğrenciler, eğitmenler ve yöneticiler için rol bazlı ayrı paneller sunar.
- Ders oluşturma ve ders rezervasyonu yapmayı sağlar.
- Yetkinlik değerlendirmesi ve ilerleme takibi sunar.
- Kaynak ve ödev paylaşımı yapılmasını sağlar.
- Devamsızlık uyarıları üretir.

## 📑 İçindekiler
- [Gereksinimler](#-gereksinimler)
- [Kurulum](#-kurulum)
- [Çalıştırma](#-çalıştırma)
- [Yapılandırma](#-yapılandırma)
- [Test](#-test)
- [Proje yapısı](#-proje-yapısı)

## 📋 Gereksinimler
- Elle çalıştırma için: JDK 17, Node.js ve npm, PostgreSQL
- Maven kurulumu gerekmez; depodaki `mvnw` kullanılır
- Testler için: JDK 17 (backend), Node.js ve npm (frontend)

## 📦 Kurulum
```sh
git clone <depo-adresi>
cd Personalized-Learning-Hub/personalized_learning_hub_frontend_react
npm install
```
Ardından `personalized-learning-hub-backend/src/main/resources/application.properties` dosyasında veritabanı bağlantısını (adres, kullanıcı adı, parola) kendi PostgreSQL kurulumuna göre düzenle.

## 🚀 Çalıştırma
### Elle, parça parça
1. **Veritabanı**: PostgreSQL'i başlat; varsayılan bağlantı `localhost:5432` üzerindeki `postgres` veritabanıdır.
2. **Backend** (ayrı terminalde): REST API'yi `http://localhost:8080/api` adresinde açar.
```sh
cd personalized-learning-hub-backend
./mvnw spring-boot:run
```
3. **Frontend** (ayrı terminalde): React arayüzünü `http://localhost:3000` adresinde açar.
```sh
cd personalized_learning_hub_frontend_react
npm start
```
- İlk açılışta varsayılan yönetici hesabı `admin@gmail.com` e-postasıyla oluşturulur.

## 🔧 Yapılandırma
Ayarlar `application.properties` dosyasındadır:
- `spring.datasource.url`: veritabanı adresi (varsayılan `jdbc:postgresql://localhost:5432/postgres`)
- `spring.datasource.username`: veritabanı kullanıcısı (varsayılan `postgres`)
- `spring.datasource.password`: veritabanı parolası
- `spring.jpa.properties.hibernate.default_schema`: kullanılan şema (varsayılan `personalized-learning-hub`)
- Diğer: `server.servlet.context-path=/api`, dosya yükleme sınırı 20MB, tablolar `ddl-auto=update` ile oluşturulur.
- Frontend'in API adresi kodda sabittir (`http://localhost:8080/api`); backend yalnızca `http://localhost:3000` kaynağına CORS izni verir.

## 🧪 Test
```sh
cd personalized-learning-hub-backend
./mvnw test                  # backend birim testleri
```
```sh
cd personalized_learning_hub_frontend_react
npm test                     # frontend testleri
```

## 📁 Proje yapısı
- `personalized-learning-hub-backend/`: Spring Boot REST API (Maven)
- `personalized_learning_hub_frontend_react/`: React arayüzü

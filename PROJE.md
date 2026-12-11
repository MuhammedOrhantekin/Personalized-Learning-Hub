# Personalized Learning Hub

## İçindekiler
- [1. Özet](#1-özet)
- [2. Problem ve amaç](#2-problem-ve-amaç)
- [3. Kapsam](#3-kapsam)
- [4. Mimari](#4-mimari)
  - [4.1 Genel yapı](#41-genel-yapı)
  - [4.2 İstemci](#42-istemci)
  - [4.3 Sunucu](#43-sunucu)
  - [4.4 Sunucu veritabanı](#44-sunucu-veritabanı)
  - [4.5 Dosya deposu](#45-dosya-deposu)
- [5. Temel akışlar](#5-temel-akışlar)
  - [5.1 Yetenek değerlendirmesinden oturuma](#51-yetenek-değerlendirmesinden-oturuma)
  - [5.2 Ders rezervasyonu ve değerlendirme](#52-ders-rezervasyonu-ve-değerlendirme)
  - [5.3 Ödev yükleme ve notlandırma](#53-ödev-yükleme-ve-notlandırma)
- [6. Teknoloji](#6-teknoloji)
- [7. Önemli tasarım kararları](#7-önemli-tasarım-kararları)
- [8. Terimler](#8-terimler)

## 1. Özet
- Eğitim merkezlerinde öğrenci, eğitmen ve yönetici işlerini yürüten bir web uygulamasıdır.
- Öğrencinin yetenek değerlendirmesini eğitmenlerin profiliyle eşleştirir, ders rezervasyonlarını ve ödevleri yönetir, ilerlemeyi puanlarla gösterir.

## 2. Problem ve amaç
- Öğrenci ile uygun eğitmeni bulmak, ders saatlerini planlamak, ödev ve materyal paylaşmak ve ilerlemeyi izlemek dağınık yürütülür.
- Amaç, bu süreçleri rol bazlı üç ayrı panelde (öğrenci, eğitmen, yönetici) tek yerde toplamaktır.

## 3. Kapsam
- Öğrenci ve eğitmen kaydı, e-posta ve parola ile giriş, parola ve e-posta güncelleme.
- Öğrencinin konu, öğrenme stili, dil, fiyat aralığı, hedef ve müsait saatleri girdiği yetenek değerlendirmesi.
- Değerlendirmeye göre en uygun eğitmeni otomatik seçip onay bekleyen oturum (belirli bir süre boyunca süren ders programı) açma.
- Eğitmenin oturumu onaylaması ya da iptal etmesi.
- Oturum içinde tek tek ders saatlerinin (rezervasyon) oluşturulması, işaretlenmesi ve puanlanması.
- Eğitmenin materyal ve ödev yüklemesi, öğrencinin ödev çözümü yüklemesi, eğitmenin ödevi notlandırması, dosya indirme.
- Öğrenci ve eğitmen için ilerleme listeleri; öğrenci ve eğitmen profil işlemleri.
- Yöneticinin eğitmenleri, ödemeleri ve devamsızlık uyarılarını listelemesi.

## 4. Mimari
### 4.1 Genel yapı
Uygulama dört parçadan oluşur: tarayıcıda çalışan istemci, REST API sunan sunucu, ilişkisel veritabanı ve yüklenen dosyaların durduğu klasör. İstemci her işlemi sunucuya HTTP ile gönderir; sunucu veriyi veritabanında, dosyaları disk klasöründe saklar.

```mermaid
flowchart LR
    A["İstemci"] -->|"JSON isteği"| B["Sunucu"]
    B -->|"JSON yanıtı"| A
    B -->|"kayıt ve okuma"| C["Sunucu veritabanı"]
    B -->|"dosya yazma ve okuma"| D["Dosya deposu"]
```

- **İstemci:** Kullanıcıya rol bazlı ekranları gösterir ve her işlemi sunucuya iletir.
- **Sunucu:** İş kurallarını uygular, veriyi veritabanına yazar, dosyaları dosya deposuna kaydeder.
- **Sunucu veritabanı:** Kullanıcıları, oturumları, rezervasyonları ve diğer kayıtları saklar.
- **Dosya deposu:** Eğitmenin ve öğrencinin yüklediği dosyaları tutar.
- **İletişim:** İstemci ile sunucu arasında JSON gövdeli HTTP istekleri gider; dosya yüklemeleri çok parçalı form (multipart) olarak gider.

### 4.2 İstemci
İstemci, kullanıcı giriş yaptıktan sonra rolüne göre üç ayrı ekran grubundan birine yönlenir. Her ekran, ilgili hizmet modülü üzerinden sunucuya istek atar. Giriş yapan kullanıcının bilgisi tarayıcının yerel depolamasında (localStorage) tutulur ve sayfa yenilense de korunur.

```mermaid
flowchart TB
    A["Yönlendirici"] --> B["Öğrenci ekranları"]
    A --> C["Eğitmen ekranları"]
    A --> D["Yönetici ekranları"]
    A --> E["Giriş ve kayıt"]
    B --> F["Hizmet modülleri"]
    C --> F
    D --> F
    E --> F
    E --> G["Oturum bilgisi"]
    F -->|"HTTP isteği"| H["Sunucu"]
```

- **Yönlendirici:** Adresi ekran grubuna eşler; kök adresi giriş sayfasına yönlendirir.
- **Öğrenci ekranları:** Ana sayfa, yetenek değerlendirmesi, ders rezervasyonu, ilerleme, kaynak kütüphanesi, uyarılar, ödemeler ve profil sayfalarını içerir.
- **Eğitmen ekranları:** Ana sayfa, atanmış öğrenciler, ders rezervasyonu, ilerleme, kaynak kütüphanesi, ödemeler ve profil sayfalarını içerir.
- **Yönetici ekranları:** Ana sayfa, kullanıcı yönetimi, devamsızlık uyarıları ve sistem ayarları sayfalarını içerir.
- **Giriş ve kayıt:** Kullanıcı e-posta ve parolayla giriş yapar ya da öğrenci veya eğitmen olarak kayıt olur.
- **Oturum bilgisi:** İstemci giriş yanıtındaki kimlik, e-posta, ad, rol ile öğrenci veya eğitmen kimliğini saklar; çıkışta siler.
- **Hizmet modülleri:** Her sunucu kaynağı için ayrı bir modül vardır; hepsi ortak bir HTTP istemcisi kullanır ve sunucu adresi bu istemcide sabittir.

### 4.3 Sunucu
Sunucu katmanlı çalışır: denetleyici isteği alır, hizmet katmanı iş kuralını uygular, veri erişim katmanı veritabanına yazar ya da okur. Nesne dönüştürücüler varlıkları ve istek ile yanıt nesnelerini birbirine çevirir. Eğitmen eşleştirme ve dosya saklama ayrı yardımcı hizmetlerdir.

```mermaid
flowchart TB
    A["Denetleyiciler"] --> B["İş hizmetleri"]
    B --> C["Nesne dönüştürücüler"]
    B --> D["Veri erişimi"]
    B --> E["Eğitmen eşleştirme"]
    B --> F["Dosya saklama"]
    B --> G["Tarih yardımcısı"]
    D --> H["Sunucu veritabanı"]
    F --> I["Dosya deposu"]
```

- **Denetleyiciler:** Kimlik doğrulama, yönetici, öğrenci, eğitmen, oturum, rezervasyon, yetenek değerlendirmesi ve kaynak için ayrı denetleyiciler isteği karşılar.
- **İş hizmetleri:** Kayıt, giriş, oturum durumu, puan hesabı, rezervasyon ve ödev kurallarını uygular.
- **Nesne dönüştürücüler:** Varlıkları yanıt nesnesine, istek nesnelerini varlığa çevirir.
- **Veri erişimi:** Her varlık için bir depo arayüzü veritabanı okuma ve yazmasını yapar.
- **Eğitmen eşleştirme:** Yetenek değerlendirmesine en yüksek puanı alan eğitmeni seçer (kuralları 5.1'de).
- **Dosya saklama:** Gelen dosyayı dosya deposuna yazar, indirme isteğinde okur ve klasör dışına çıkan dosya adlarını reddeder.
- **Tarih yardımcısı:** "tarih,gün,saat aralığı" biçimindeki metni tarihe çevirir ve oturum başlangıcına ay ekleyerek bitiş tarihini hesaplar.
- **Başlangıç kayıtları:** Sunucu açılırken yönetici, örnek öğrenci ve örnek eğitmen hesapları yoksa bunları oluşturur.

### 4.4 Sunucu veritabanı
Sunucu veritabanı ilişkisel bir veritabanıdır ve belirli bir şemada çalışır. Tablolar sunucu açılırken varlık sınıflarından otomatik güncellenir. Oturum, öğrenci ile eğitmeni bağlayan merkezî kayıttır.

```mermaid
erDiagram
    KULLANICI ||--o| OGRENCI : "profil taşır"
    KULLANICI ||--o| EGITMEN : "profil taşır"
    OGRENCI ||--o{ DEGERLENDIRME : "doldurur"
    OGRENCI ||--o{ OTURUM : "katılır"
    EGITMEN ||--o{ OTURUM : "yürütür"
    OTURUM ||--o{ REZERVASYON : "ders saati içerir"
    OTURUM ||--o{ KAYNAK : "materyal ve ödev içerir"
```

- **Kullanıcı:** Sistem her kullanıcının e-postasını, şifrelenmiş parolasını, adını ve rolünü (öğrenci, eğitmen, yönetici) saklar; e-posta tekildir.
- **Öğrenci:** Sistem öğrencinin adını, e-postasını, telefonunu, tamamlanan oturum sayısını, toplam puanını ve favori konusunu saklar.
- **Eğitmen:** Sistem eğitmenin uzmanlık konularını, tercih ettiği stilleri, dillerini, saatlik ücretini, puan ortalamasını, toplam ders ve öğrenci sayısını ile müsait saatlerini saklar.
- **Değerlendirme:** Sistem öğrencinin konu, stil, dil, tercih edilen eğitmen puanı, fiyat aralığı, hedef, süre, başlangıç tarihi ve müsait saatlerini saklar.
- **Oturum:** Sistem konuyu, dili, saatlik ücreti, süreyi, başlangıç ve bitiş tarihini, durumu, toplam ders, fiyat, puan ve devamsızlık sayısını saklar; öğrenciye ve eğitmene bağlıdır. Oturuma bağlı devamsızlık uyarıları (tip, açıklama, zaman) da bu kaydın altında tutulur.
- **Rezervasyon:** Sistem ders saatini, durumunu, puanını ve eğitmen değerlendirme notunu saklar. Rezervasyona bağlı ödeme (tutar, tarih, durum: bekliyor, tamamlandı, başarısız) da bu kaydın altında tutulur.
- **Kaynak:** Sistem materyal ya da ödevin adını, açıklamasını, kategorisini, eğitmen ve öğrenci dosya adlarını, tipini, son teslim tarihini, notunu ve durumunu saklar.
- **Bütünlük:** Kullanıcı silinince bağlı öğrenci ya da eğitmen kaydı da silinir; öğrenci ve eğitmen silinince oturumları da silinir.

### 4.5 Dosya deposu
Dosya deposu, sunucunun çalıştığı dizindeki bir klasördür. Sunucu yüklenen dosyaları özgün adıyla buraya yazar ve indirmelerde aynı adla okur.

- **Klasör:** Eğitmen materyalleri ve öğrenci ödev çözümleri aynı klasöre yazılır.
- **Ad kuralı:** Aynı adlı dosya gelirse eski dosyanın üzerine yazılır; klasörün dışına çıkan ad reddedilir.
- **Veritabanı bağlantısı:** Kaynak kaydı yalnızca dosya adını tutar; dosyanın kendisi bu klasördedir.

## 5. Temel akışlar
### 5.1 Yetenek değerlendirmesinden oturuma
Öğrenci değerlendirme formunu gönderir; sunucu eğitmen seçer ve eğitmen onayına açık bir oturum yaratır.

```mermaid
sequenceDiagram
    participant S as İstemci
    participant V as Sunucu
    participant D as Sunucu veritabanı
    S->>V: değerlendirme gönderir
    V->>D: değerlendirmeyi kaydeder
    V->>D: eğitmenleri okur
    V->>V: en uygun eğitmeni seçer
    V->>D: onay bekleyen oturumu kaydeder
    V-->>S: değerlendirme yanıtı
    S->>V: eğitmen oturumu onaylar
    V->>D: durum onaylandı olur
```

- **Zorunlu eşleşme:** Eğitmenin uzmanlık konusu, tercih ettiği stil ve fiyatı öğrencinin istediğiyle uyuşmalıdır; dil, uzmanlık, stil ve saatlik ücret alanları dolu olmalıdır. Fiyat aralıkları 0-250, 250-500, 500-750 ve 750-1000'dir.
- **Puanlama:** Ortak her müsait saat 5 puan, eğitmen puanının öğrencinin tercihinden yüksek olması 3 puan, eşit olması 2 puan ekler; en yüksek puan kazanır.
- **Eşleşme yoksa:** Sunucu "uygun öğretmen bulunamadı" hatası döner; değerlendirme yine de kaydedilmiştir.
- **Oturum alanları:** Saatlik ücret eğitmenden, başlangıç tarihi değerlendirmeden gelir; bitiş tarihi başlangıca süre kadar ay ekleyerek hesaplanır.
- **Onay:** Onayda eğitmenin öğrenci sayısı bir artar; iptalde bir azalır.

### 5.2 Ders rezervasyonu ve değerlendirme
Oturum içinde ders saati rezerve edilir; ders tamamlanınca puanlar ve eğitmen notu işlenir. Bu akış 5.1'den sonra, onaylı oturumda gerçekleşir.

```mermaid
sequenceDiagram
    participant S as İstemci
    participant V as Sunucu
    participant D as Sunucu veritabanı
    S->>V: ders saati seçer
    V->>D: bekleyen rezervasyonu kaydeder
    S->>V: rezervasyonu tamamlandı yapar
    V->>D: eğitmen puanını günceller
    V->>D: oturum ve öğrenci puanını günceller
    V-->>S: güncel rezervasyon
```

- **Saat biçimi:** Ders saati "yyyy-MM-dd,gün,saat aralığı" metniyle gelir; gün adı Türkçedir ve başlangıç saati alınır.
- **Tamamlama kuralı:** Puanlama yalnızca durum tamamlandı ve eğitmen değerlendirme notu 0'dan büyükken çalışır.
- **Eğitmen puanı:** Yeni not, eski ortalamaya ders sayısı ağırlığıyla katılır ve ders sayısı bir artar.
- **Oturum ve öğrenci:** Oturumun puanı rezervasyon puanı kadar, ders sayısı bir, toplam fiyatı saatlik ücret kadar artar; öğrencinin toplam puanı rezervasyon puanı kadar artar.

### 5.3 Ödev yükleme ve notlandırma
Eğitmen oturuma ödev ekler, öğrenci çözümü yükler, eğitmen not verir.

```mermaid
sequenceDiagram
    participant E as İstemci
    participant V as Sunucu
    participant F as Dosya deposu
    participant D as Sunucu veritabanı
    E->>V: ödev dosyası ve bilgisi
    V->>F: dosyayı yazar
    V->>D: kaynağı oturuma bağlar
    E->>V: çözüm dosyası
    V->>F: dosyayı yazar
    V->>D: durum incelendi olur
    E->>V: not verir
    V->>D: durum tamamlandı, puan işlenir
```

- **Ödevin başlangıç durumu:** Yeni kaynak teslim bekleyen durumla açılır.
- **Çözüm yükleme:** Öğrencinin dosya adı kaynağa yazılır ve durum incelendi olur.
- **Not verme:** Not kaynağa yazılır, durum tamamlandı olur ve not hem oturumun hem öğrencinin toplam puanına eklenir.

## 6. Teknoloji
- **Sunucu:** Java 17 ve Spring Boot 3.4.5; web katmanı, veri erişimi (Spring Data JPA) ve güvenlik kütüphanesi (parola şifreleme) için.
- **Yardımcı kod üretimi:** Lombok erişim metotlarını ve kurucuları üretmek için.
- **API belgeleme:** springdoc-openapi ile Swagger arayüzü.
- **Veritabanı:** PostgreSQL; ilişkisel veri için.
- **İstemci:** React 19, React Router, Axios; ekran, yönlendirme ve HTTP istekleri için. Arayüz için Bootstrap ve React Bootstrap, grafikler için Chart.js ve Recharts, seçim kutuları için react-select.
- **Test:** Sunucuda JUnit 5, Mockito ve AssertJ; istemcide Testing Library.

## 7. Önemli tasarım kararları
- **Parolalar BCrypt ile saklanır:** Veritabanında düz parola bulunmaz; giriş ve parola değişikliğinde karşılaştırma şifreli değerle yapılır.
- **Tablolar varlık sınıflarından otomatik güncellenir:** Ayrı bir şema betiği gerekmez; bedeli, şemanın kod değişikliğiyle birlikte yönetilmesidir.
- **Sunucu tüm isteklere kimlik doğrulaması istemeden izin verir:** Giriş yalnızca kullanıcı bilgisini döner, sunucu tarafında oturum ya da belirteç yoktur; bedeli, rol ayrımının sunucuda zorlanmamasıdır.
- **Sunucu yalnızca belirli bir istemci adresinden gelen çapraz kaynak isteklerine izin verir:** Böylece geliştirme ortamındaki istemci sunucuya erişir.
- **Dosyalar özgün adıyla saklanır:** Basit bir yapı sağlar; bedeli, aynı adlı dosyanın üzerine yazılmasıdır.
- **Eğitmen eşleştirme kural tabanlıdır:** Zorunlu ölçütler ve puanlama kodda sabittir; böylece sonuç öngörülebilir olur.

## 8. Terimler
| Bizim ad | Standart ad | Açıklama |
|---|---|---|
| Oturum | Ders programı (course enrollment) | Bir öğrenci ile eğitmen arasında belirli süre boyunca süren ders ilişkisi. |
| Rezervasyon | Ders randevusu (booking) | Oturum içindeki tek bir ders saati. |
| Değerlendirme | Yetenek değerlendirmesi (skill assessment) | Öğrencinin konu, tercih ve müsait saatlerini girdiği form. |
| Kaynak | Materyal ve ödev (resource) | Eğitmenin yüklediği materyal ya da ödev kaydı. |
| Dosya deposu | Dosya saklama alanı (file storage) | Yüklenen dosyaların tutulduğu klasör. |

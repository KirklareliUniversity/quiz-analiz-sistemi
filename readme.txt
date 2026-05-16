OEQAAS - Online Eğitim Quiz ve Analiz Sistemi
Proje Konusu
Öğrencilerin online testler çözebildiği, yöneticilerin ise soru ve kullanıcı yönetimini gerçekleştirebildiği bir sınav yönetim sistemidir. Java tabanlı bu uygulama, kullanıcıların test sonuçlarını kaydederek istatistiksel analizler sunar.

Kurulum Kılavuzu
Gereksinimler
JDK 21 veya üzeri

Maven (Bağımlılık yönetimi için)

Microsoft SQL Server

IntelliJ IDEA veya benzeri bir Java IDE'si

Microsoft SQL Server Kurulumu ve Yapılandırma
Microsoft SQL Server Management Studio (SSMS) üzerinden yeni bir veritabanı oluşturun.

Veritabanı bağlantı bilgilerini (URL, Kullanıcı Adı, Şifre) projenin DatabaseManager.java dosyasındaki ayarlara göre düzenleyin.

Uygulama başlatıldığında Flyway kütüphanesi, src/main/resources/db/ altındaki SQL scriptlerini kullanarak gerekli tabloları otomatik olarak oluşturacaktır.

Alternatif olarak, V1__Initial_Schema.sql dosyasındaki komutları kullanarak tabloları manuel olarak oluşturabilirsiniz:

Kullanicilar tablosu (Kullanıcı verileri ve rolleri için).

Sonuclar tablosu (Sınav sonuçları ve başarı takibi için).

Sisteme ilk giriş için varsayılan Admin hesabı:

Email: admin@email.com

Şifre: 123

Proje Kurulumu
Projeyi IDE'nizle açın ve Maven bağımlılıklarını (JavaFX, MSSQL JDBC, Flyway, Gson) yükleyin.

Launcher.java veya EQAASApplication.java dosyasını çalıştırın.

Uygulama açıldığında veritabanı güncellemeleri otomatik olarak kontrol edilecektir.

Projenin Yapısı
Proje toplamda birden fazla Java sınıfı ve FXML arayüz dosyasından oluşmaktadır:

├── controllers/       # İş mantığı ve UI kontrolü
│   ├── AdminController.java
│   ├── LoginController.java
│   └── UserTestController.java
├── models/            # Varlık (Entity) sınıfları
│   ├── User.java
│   └── Question.java
├── utils/             # Veritabanı ve yardımcı araçlar
│   ├── DatabaseManager.java
│   └── SceneManager.java
├── resources/         
│   ├── db/            # MSSQL Şema dosyaları
│   ├── tests/         # JSON formatlı test soruları
│   └── com/example/oeqaas/ (Arayüz tasarımları)
└── EQAASApplication.java # Ana çalıştırma sınıfı
Teknik Detaylar
Kullanılan Veritabanı ve Teknolojiler
Veritabanı: Microsoft SQL Server.

JDBC: mssql-jdbc sürücüsü kullanılmıştır.

Arayüz: JavaFX 21.

Veri Yönetimi: Flyway ile veritabanı migrasyonu ve Gson ile JSON veri işleme.

Mimari
Katmanlı Mimari: DAO yapısına benzer şekilde veritabanı işlemleri utils altında, iş kuralları ise controllers altında toplanmıştır.

Kapsülleme: Kullanıcı ve sonuç verileri private değişkenler ve getter/setter metodları ile yönetilir.

Projenin Özellikleri
Kullanıcı kaydı, girişi ve şifre sıfırlama işlemleri.

Öğrenci ve Yönetici (Admin) rolleri.

Dinamik test seçimi ve çözme ekranı.

MSSQL üzerinde kalıcı olarak saklanan sınav sonuçları ve tarih takibi.

Geliştirmek İçin Neler Yapılabilir?
Güvenlik: Şifreler veritabanına kaydedilmeden önce hashleme (BCrypt vb.) işleminden geçirilebilir.

Raporlama: Sınav sonuçları için PDF veya Excel çıktı alma özelliği eklenebilir.

Modern Arayüz: JavaFX CSS dosyaları geliştirilerek daha modern bir görünüm sağlanabilir.

Hazırlayanlar
Türker ,Semih ,Yunus ,Yunus Emre

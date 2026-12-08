# 🐾 PawMetrics — Akıllı Stok Tahmini ve Bütçe Sapma Karar Destek Sistemi

Halkbank Data Force 8 haftalık eğitim programı süresince öğrendiğim algoritmik düşünme, Python, Yapay Zeka (GenAI), Veri Okuryazarlığı, SQL ve Veri Görselleştirme yetkinliklerini gerçek hayat problemine uyarlayarak hafta hafta geliştirdiğim uçtan uca veri projesi.

## 🎯 Projenin Amacı
Evcil hayvan bakım giderlerini, mama/kum tüketim hızını ve aylık bütçe sapmalarını analiz ederek kritik stok seviyeleri için erken uyarı üreten ve bütçe optimizasyonu sağlayan bir karar destek mekanizması kurgulamak.

---

## 🗺️ Geliştirme Günlüğü

| Hafta & Tarih | Modül & Eğitmen | Müfredat Odağı | Projeye Eklenen Katman |
| :--- | :--- | :--- | :--- |
| **1. Hafta** <br> *(10 & 12 Kas 2026)* | **Temel Yazılım ve Algoritma I & II** <br> *(M. Burak Şentürk)* | Karmaşık iş problemlerini algoritmik bir düzleme taşıma, süreçleri mantıksal akışlarla modelleme, Google Colab ile temel Python yapıları ve Low-Code (`n8n`) otomasyon mantığı. | **v1.0:** Tüm Evet/Hayır karar dallarını içeren akış şeması, Python kural motoru (`list`, `for`, `if/else`), İz Tablosu (*Trace Table*) ve `n8n` tetikleyici kurgusu. |
| **2. Hafta** <br> *(17 & 19 Kas 2026)* | **AI Okuryazarlığı I & II** <br> *(Hakan Giray)* | LLM çalışma mantığı, Context Engineering, yapılandırılmış Prompt Engineering (`XML Delimiters`, `Few-Shot`), halüsinasyon kontrolü (`"BELİRSİZ"` kuralı) ve `Agent = Model + Harness` mimarisi. | **v2.0:** Python/n8n *Harness* katmanından gelen doğrulanmış özet sapma verilerini okuyan, dışarıdan marka/fiyat uydurmasını yasaklayan halüsinasyon kontrollü AI karar destek modülü. |
| **3. Hafta** <br> *(24 & 26 Kas 2026)* | **Veri Okuryazarlığı I & II** <br> *(Ömer Emirhan Temizkol)* | Ham veriden stratejik karara giden hiyerarşi (*Veri $\rightarrow$ Bilgi $\rightarrow$ Bulgu $\rightarrow$ İçgörü $\rightarrow$ Aksiyon*), ETL süreçleri, 5 temel veri kalitesi denetimi, betimsel istatistikler (*Ortalama vs. Medyan, IQR*) ve doğru grafik okuma. | **v3.0:** 5 boyutlu veri kalite denetimi (`pandas`), sağa çarpık tüketim verisinde Medyan (`Q2`) merkezli stok ömrü hesabı ve `Q3 + 1.5 × IQR` aykırı değer (*outlier*) analiz grafiği. |
| **4. Hafta** <br> *(1 & 3 Ara 2026)* | **SQL Dünyası I & II** <br> *(Ömer Emirhan Temizkol)* | İlişkisel veritabanı mimarisi (*Primary/Foreign Key*), filtreleme, metin fonksiyonları (`LIKE`), gruplama (`GROUP BY`), tablo birleştirme (`LEFT/INNER JOIN`), set operatörleri (`UNION ALL`), koşullu sınıflandırma (`CASE WHEN`), ara sorgular (`WITH` / CTE) ve pencere fonksiyonları (`PARTITION BY`, `LAG`). | **v4.0:** `pawmetrics.db` SQLite veritabanı şeması, kritik eşiğe göre otomatik `"ACİL SİPARİŞ VER"` uyarı sorgusu, CTE tabanlı aylık bütçe sapma analizi ve `LAG` ile tüketim aralığı takibi. |

---

## 📌 Hafta 1: Teknik Kavram Çantası (`PawMetrics_v1_Hafta1.ipynb`)

### 🐍 Python Temelleri ve Bilinmesi Gereken Terimler
* **`print()`:** Ekrana bilgi, metin veya hesaplama sonucu yazdırma fonksiyonu.
* **Değişken (`Variable`):** Verileri hafızada tutan etiketler (`=` operatörü ile değer atanır; büyük/küçük harf duyarlıdır ve PEP 8 okunabilirlik standartlarına uyulur).
* **Veri Tipleri (`str`, `int`, `float`):** Metin (`"Mama"`), tam sayı (`15`) ve ondalıklı sayı (`12.5`) tipleri. *(Kritik Kural: Python'da sayılarda binlik ayracı olarak nokta `.` kullanılmaz; `100.000` yerine `100000` yazılır.)*
* **Tip Dönüşümleri (`int()`, `float()`, `str()`):** Farklı veri tiplerini matematiksel işlem veya metin birleştirme için birbirine dönüştürme.
* **Listeler (`list` - `[]`):** Birden fazla veriyi tek bir yapıda sıralı olarak tutan veri yapısı (`kalemler = ["Mama", "Kum", "Vitamin"]`).
* **`len()`:** Bir listenin veya metnin içinde kaç eleman olduğunu sayan fonksiyon.
* **`for` Döngüsü:** Listedeki her bir eleman için aynı hesaplama veya kontrol işlemini sırayla tekrarlayan döngü yapısı.
* **`if / elif / else`:** Belirli bir koşul doğruysa (`True`) veya yanlışsa (`False`) farklı karar dallarını çalıştıran mekanizma.

### ⚡ Low-Code & n8n Mantığı
* **Workflow (İş Akışı):** Birbirine bağlı adımlardan oluşan otomatik süreç şeması.
* **Trigger (Tetikleyici):** Akışı başlatan ilk olay (örneğin belirli bir saatte çalışan `Schedule Trigger` veya yeni veri girişi).
* **Node (Düğüm):** Akış içindeki her bir işlem kutucuğu (veri okuma, hesaplama, e-posta/bildirim gönderme).
* **IF Node:** Koşullu dallanma (`True / False`) ile kritik stok veya bütçe aşımı uyarılarının otomatik yönlendirilmesi.

### 🔍 1. Hafta Algoritma İz Tablosu (Trace Table)
`for` döngüsünün her adımında (`i = 0, 1, 2`) değişkenlerin bellekte aldığı değerler ve `if/else` koşul kontrollerinin (`True / False`) adım adım takibi:

| i | urun | kalan_gun | kalan_gun <= 15 | butce_farki | butce_farki > 0 | Çıktı (`print`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | Somonlu Mama (15kg) | 52 | `False` | +250 | `True` | Stok: Yeterli / Bütçe: Aşım |
| **1** | Bentonit Kum (20L) | 30 | `False` | -70 | `False` | Stok: Yeterli / Bütçe: İçi |
| **2** | Ödül & Vitamin | 20 | `False` | +20 | `True` | Stok: Yeterli / Bütçe: Aşım |

### ⚡ 1. Hafta Low-Code Otomasyonu (n8n)
Python kural motorunun her Pazar akşamı otomatik tetiklenmesi ve bütçe aşımı/kritik stok durumunda uyarı göndermesi için kurgulanan ve çalıştırılan n8n iş akışı (`Schedule Trigger` $\rightarrow$ `Code` $\rightarrow$ `IF` $\rightarrow$ `Gmail`):

![n8n Otomasyon Akışı](n8n_akis.png)

* 📄 **İş Akışı Kaynak Dosyası:** `pawmetrics_v1_n8n_workflow.json`

---

## 📌 Hafta 2: Teknik Kavram Çantası (`PawMetrics_v2_Hafta2.ipynb`)

### 🧠 Üretken Yapay Zeka (GenAI) ve LLM Mimarisi Terimleri
* **Token & Autoregressive Üretim:** Büyük Dil Modellerinin (LLM) metni kelime kelime değil, *token* adı verilen parçalara bölerek ve olasılık dağılımına göre bir sonraki token'ı tahmin ederek üretmesi.
* **Temperature & Sampling:** Model çıktısının tutarlılık/yaratıcılık dengesini belirleyen parametre (düşük `temperature` = deterministik ve kararlı kararlar).
* **Stateless Yapı & Knowledge Cutoff:** Modellerin doğası gereği durumsuz (*stateless*) olması, sohbet hafızasının uygulama katmanı tarafından sağlanması ve model bilgisinin eğitim kesim tarihiyle sınırlı kalması.
* **Context Engineering & Context Rot:** Modelin dikkat bütçesini (*attention budget*) korumak ve bağlam bozulmasını (*Context Rot / Lost in the Middle*) önlemek için modele yalnızca doğrulanmış, gerekli özet verilerin verilmesi.
* **Yapılandırılmış Prompt (`XML Delimiters` & `Few-Shot`):** Talimat ile veriyi kesin sınırlarla ayırma ve soyut kurallar yerine somut girdi-çıktı örnekleriyle modeli yönlendirme.
* **Halüsinasyon & Sycophancy Kontrolü (`"BELİRSİZ"` Kuralı):** Modelin uydurma bilgi üretmesini veya kullanıcıyı onaylama eğilimini engellemek için veride karşılığı olmayan durumlarda doğrudan `"BELİRSİZ"` çıktısı üretmesini zorunlu kılma.
* **`Agent = Model + Harness` Mimarisi:** Dil ve akıl yürütme motoru olan *Model* ile döngüyü, hafızayı, araçları (*tools*) ve veri akışını yöneten *Harness* (Python/n8n) katmanının iş birliği.

### 🤖 2. Hafta Halüsinasyon Kontrollü AI Karar Çıktısı
1. haftadaki İz Tablosundan gelen doğrulanmış sayısal sapma verilerini okuyan ve dışarıdan marka/piyasa fiyatı eklemesini yasaklayan yapılandırılmış sistem talimatı (`System Instruction`) ve AI karar destek çıktısı:

![PawMetrics v2.0 AI Karar Çıktısı](pawmetrics_v2_ai_cikti.png)

* 📓 **2. Hafta Notebook Dosyası:** `PawMetrics_v2_Hafta2.ipynb`

---

## 📌 Hafta 3: Teknik Kavram Çantası (`PawMetrics_v3_Hafta3.ipynb`)

### 🧭 Veri Okuryazarlığı ve Analitik Düşünce Terimleri
* **Veriden Karara Hiyerarşisi:** Ham **Veri** (*işlem/fatura kaydı*) $\rightarrow$ **Bilgi** (*yüzdelik değişim*) $\rightarrow$ **Bulgu** (*kırılım tespiti*) $\rightarrow$ **İçgörü** (*kök neden yorumu*) $\rightarrow$ **Aksiyon** (*karar ve ölçüm*) akışı.
* **Veri Biçimleri & ETL Süreci:** Yapılandırılmış (*SQL tabloları*), yarı yapılandırılmış (*JSON uygulama kayıtları*) ve yapılandırılmamış (*serbest metin*) verilerin **Extract (Al) $\rightarrow$ Transform (Temizle/Standartlaştır) $\rightarrow$ Load (Yükle)** adımlarıyla analize hazırlanması.
* **5 Temel Veri Kalitesi Denetimi:**
  * *Eksik Veri (`NaN`):* Zorunlu alanlardaki boşlukların tespiti ve medyan/kaynak ile doldurulması.
  * *Doğruluk:* Raporlanan değerin ana kaynakla (*fatura/sistem kaydı*) birebir eşleşmesi.
  * *Tutarlılık:* Aynı bilginin her satırda standart biçimde yazılması (`"somonlu mama"` $\rightarrow$ `"Somonlu Mama"`).
  * *Çoklama (`Duplicate`):* Aynı işlem ID'sine sahip mükerrer satırların sayımdan çıkarılması.
  * *Geçerlilik:* Alan kurallarına aykırı değerlerin (`-50 gr` negatif tüketim gibi) filtrelenmesi.
* **Nicel vs. Nitel Veri:** Ölçüm/sayım belirten sürekli değişkenler (`tutar_tl`, `gunluk_gr`) ile kategorik sınıflandırma değişkenlerinin (`urun`, `kanal`) ayrımı.

### 📈 Betimsel İstatistik, Aykırı Değer ve Grafik Okuma
* **Ortalama vs. Medyan (`Q2`):** Aykırı yüksek değerlerin bulunduğu sağa çarpık dağılımlarda ortalamanın yukarı çekilmesi nedeniyle, merkezi eğilim ölçüsü olarak sıralı verinin tam ortasındaki **Medyan** değerinin tercih edilmesi.
* **Çeyrekler (`Q1`, `Q3`) ve `IQR` (Çeyrekler Açıklığı):** Verinin orta `%50`'lik yayılımını ölçen `IQR = Q3 - Q1` farkı ve uç değer tespiti için kullanılan **`Q3 + 1.5 × IQR`** üst sınır kuralı.
* **Aykırı Değer (`Outlier`) & `P95`:** Normal tüketim düzeninden sapan tekil kayıtların (*örneğin toplu stok veya misafir kedi kaynaklı yüksek gramaj*) istatistiksel olarak ayrıştırılması.
* **Korelasyon vs. Nedensellik & Eksen Kontrolü:** İki değişkenin birlikte hareket etmesinin doğrudan neden-sonuç ilişkisi anlamına gelmemesi ve sütun grafiklerinde görsel yanıltmayı önlemek için Y ekseninin **`0`**'dan başlatılması.

### 📊 3. Hafta Veri Kalitesi ve İstatistik Çıktıları
Ham işlem kayıtları üzerindeki ETL temizlik raporu, `IQR` aykırı değer tespiti ve ekseni `0`'dan başlatılan tüketim analiz grafiği:

![PawMetrics v3.0 Veri Kalite ve İstatistik Raporu](pawmetrics_v3_rapor.png)
---
![PawMetrics v3.0 Tüketim ve Aykırı Değer Grafiği](pawmetrics_v3_grafik.png)

* 📓 **3. Hafta Notebook Dosyası:** `PawMetrics_v3_Hafta3.ipynb`
  
## 📌 Hafta 4: Teknik Kavram Çantası (`PawMetrics_v4_Hafta4.ipynb`)

### 🗄️ İlişkisel Veritabanı Mimarisi ve Temel SQL Terimleri
- **İlişkisel Şema & Normalizasyon (`CREATE TABLE`):** Tek parça düz veri yerine tekrarları önleyen ve veri bütünlüğünü koruyan çok tablolu veritabanı yapısı (`urunler`, `stok_hareketleri`, `butce_hedefleri`).
- **Birincil ve Yabancı Anahtar (`PRIMARY KEY` & `FOREIGN KEY`):** Her satırı benzersiz kılan kimlik sütunu (`urun_id`) ile işlem tablosundaki kayıtları ana ürün tablosuna bağlayan referans ilişkisi.
- **Kısıtlar (`NOT NULL`, `CHECK`, `DEFAULT`):** Veritabanına hatalı veya eksik kayıt girişini engelleyen alan kuralları (`islem_turu IN ('GIRIS', 'TUKETIM')`).
- **Metin Standartlaştırma ve Filtreleme (`UPPER`, `TRIM`, `LIKE`):** Ürün isimlerindeki boşluk ve büyük/küçük harf farklarını temizleme ve belirli desenlere (`LIKE '%Kedi%'`) göre kayıt filtreleme.
- **Tablo Birleştirme (`INNER JOIN` & `LEFT JOIN`):** Ana tablodaki hiçbir ürünü kaybetmeden (`LEFT JOIN`) stok hareketlerini ve aylık bütçe hedeflerini ortak anahtar üzerinden yan yana getirme.
- **Gruplama ve Agregasyon (`GROUP BY`, `SUM`, `COUNT`, `COALESCE`):** İşlem kayıtlarını ürün ve kategori bazında özetleme; `NULL` dönen boş değerleri `COALESCE(..., 0)` ile güvenli biçimde sıfıra çevirme.

### 🔍 İleri Analitik SQL Operatörleri ve Pencere Fonksiyonları
- **Koşullu Karar Kuralları (`CASE WHEN ... THEN ... ELSE ... END`):** Kalan stok miktarı ile `kritik_stok_esigi` değerini karşılaştırarak her ürün için otomatik aksiyon etiketi (`"ACİL SİPARİŞ VER"`, `"KRİTİK SEVİYEYE YAKIN"`, `"STOK YETERLİ"`) üretme.
- **Geçici Ara Tablolar (`WITH` / Common Table Expression - CTE):** Karmaşık çok adımlı hesaplamaları okunabilir parçalara ayırma; önce aylık gerçekleşen harcamayı hesaplayıp ardından planlanan bütçe tablosuyla sapma farkını (`butce_sapmasi_tl`) çıkarma.
- **Küme Birleştirme (`UNION` & `UNION ALL`):** Farklı tedarik kanallarından (*Hepsiburada* ve *Amazon*) gelen sipariş hacmi ve tutar özetlerini tek bir karşılaştırma tablosunda alt alta birleştirme.
- **Pencere Fonksiyonları (`OVER`, `PARTITION BY`, `LAG`):** Satırları gruplayıp tek satıra indirmeden, her ürünün kendi zaman serisi içinde (`PARTITION BY urun_id ORDER BY tarih`) bir önceki tüketim tarihini (`LAG`) yan sütuna getirip iki tüketim arasındaki gün farkını (`JULIANDAY`) ölçme.

### 📊 4. Hafta İlişkisel Veritabanı ve Karar Destek Çıktıları
SQLite üzerinde çalışan ilişkisel sorgularla üretilen kritik stok sipariş uyarı tablosu ve CTE tabanlı aylık bütçe sapma analizi çıktıları:

<img src="PawMetrics v4.0 Kritik Stok Karar Tablosu.png" alt="PawMetrics v4.0 Kritik Stok Karar Tablosu">

<img src="PawMetrics v4.0 Aylık Bütçe Sapma Analizi.png" alt="PawMetrics v4.0 Aylık Bütçe Sapma Analizi">

- 🗄️ **Veritabanı Dosyası:** `pawmetrics.db`
- 📓 **4. Hafta Notebook Dosyası:** `PawMetrics_v4_Hafta4.ipynb`



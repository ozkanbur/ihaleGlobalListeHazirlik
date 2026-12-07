# OGM e-Satış PDF → Excel & İstif Eşleştirme Stüdyosu

**Özkan KANBUR - Türk Mühendisliğinin Dijital Gücü**

Bu uygulama, Orman Genel Müdürlüğü (OGM) e-Satış sisteminde yayımlanan **Açık Artırmalı Satış Öncesi Bilgi Cetveli (`.pdf`)** ilanlarını saniyeler içinde temiz, kurumsal formatlı **Excel (`.xlsx`)** tablolarına dönüştürmek ve isteğe bağlı olarak **ORBİS Barkodlu İcmal / İstif Listesi (`.xlsx`)** ile otomatik eşleştirmek amacıyla geliştirilmiş, tamamen tarayıcı içinde (çevrimdışı) çalışan bir web uygulamasıdır.

---

## 1. Temel Özellikler

* **Koordinat Bazlı PDF Ayrıştırma:** 1 partilik veya 100+ partilik çok sayfalı e-Satış cetvellerini satır metnine göre değil, doğrudan PDF içerisindeki tablo çizgilerinin X/Y koordinatlarına göre okur. Sütun kayması yaşanmaz; `TOPLAM:` satırında durarak son sayfadaki ihale şartnamesi ve banka IBAN metinlerini tabloya karıştırmaz.
* **OGM Terminolojisi ve Font Onarımı:** Depo adlarındaki **`BR SD`** (*Barkodlu Son Depo*) kısaltmasını bozmadan korur; PDF font katmanından düşen Türkçe karakterleri (`İn.`, `Kl.`, `Meşe`, `Göknar`, `Sarıçam` vb.) otomatik onarır.
* **Global (`GLB`) Temizliği ve Renkli Vurgulama:**
  * İlanda `İstif No` sütununda **`GLB`** yazan satırların `İstif No`, tahmini `Adet` ve tahmini `M³` değerleri otomatik olarak temizlenir (boş bırakılır).
  * İlanda `İstif No` sütununda **herhangi bir sayı** yazılı olan satırlar (*daha önceden ihaleye çıkmış istifler*) korunur ve hem ekranda hem de indirilen Excel dosyasında **sarı dolgu** ile işaretlenir.
* **ORBİS İcmal Excel'i ile Otomatik İstif Eşleştirme:**
  * `2026/10` formatındaki istif numaralarından `/` ve öncesindeki yıl bilgisini silerek doğrudan `10` olarak işleme alır.
  * İstifleri küçükten büyüğe (`1, 2, ..., 10, ...`) sıralar ve `Satış Yeri` + `Cinsi, Nevi, Boy ve Sınıf` eşleşmesine göre boş partilerin `İstif No`, `Adet` ve `M³` değerlerini doldurur.
* **%100 Gizlilik ve Çevrimdışı Çalışma:** Yüklenen hiçbir PDF veya Excel dosyası dış bir sunucuya gönderilmez; tüm işlemler kendi bilgisayarınızın tarayıcısında gerçekleşir.

---

## 2. Kurulum ve Çalıştırma

Herhangi bir kurulum veya sunucu gerektirmez:

1. `ogm_esatis_excel_donusturucu-v3.html` dosyasını bilgisayarınıza kaydedin.
2. Dosyaya çift tıklayarak modern bir web tarayıcısında (Google Chrome, Microsoft Edge, Mozilla Firefox vb.) açın.
3. Üst sağ köşedeki güneş/ay simgesiyle **Koyu** ve **Aydınlık** tema arasında geçiş yapabilirsiniz.

---

## 3. Adım Adım Kullanım Kılavuzu

### Senaryo A: Sadece İlan PDF'ini Excel'e Çevirme

Elinizde henüz kesin istif listesi yoksa ve yalnızca e-Satış ilanını temiz bir Excel tablosuna dönüştürmek istiyorsanız:

1. **1. Adım · İlan Belgesi** alanına tıklayın veya OGM e-Satış `.pdf` dosyasını bu kutunun üzerine sürükleyip bırakın.
2. Uygulama PDF'i ayrıştırarak üst bilgi şeridinde **Bölge Müdürlüğü, İşletme Müdürlüğü, İhale Tarihi/Saati ve İhale Yeri** bilgilerini doğrular.
3. Tabloda `GLB` olan satırların `İstif No`, `Adet` ve `M³` hücreleri boşaltılır; önceden ihaleye çıkmış (istif numarası belli) satırlar ise **sarı renkle** vurgulanır.
4. Sağ üstteki **Excel İndir (.xlsx)** butonuna tıklayarak 7 sütunlu (`Sıra No`, `Satış Yeri`, `Cinsi, Nevi, Boy ve Sınıf`, `İstif No`, `Parti No`, `Adet`, `M³`) hazır Excel dosyanızı indirin.

---

### Senaryo B: İlan PDF'i + ORBİS İstif Excel'i ile Otomatik Eşleştirme

Kesin istif listesi belli olduğunda boş partileri otomatik doldurmak için:

1. Önce **1. Adım** kutusuna OGM e-Satış `.pdf` dosyasını yükleyin.
2. Ardından **2. Adım · İsteğe Bağlı Eşleştirme** kutusuna ORBİS'ten alınan barkodlu icmal / istif `.xlsx` dosyasını sürükleyip bırakın.
3. Uygulama arka planda şu işlemleri otomatik yürütür:
   * Excel dosyasındaki `in` sayfasını (veya ilgili veri sayfasını) ve başlık sütunlarını (`Rampa/SonDepo`, `İstif No`, `Ürün Cins ve Nevi`, `Adet`, `Miktar`) otomatik algılar.
   * `2026/10` şeklindeki istif numaralarını `10` haline getirip küçükten büyüğe sıralar.
   * PDF'te istif numarası zaten belli olan (sarı) satırların `Adet` ve `M³` değerlerini ilgili istiften doğrular/günceller.
   * PDF'te `GLB` olan boş partilere, aynı **Satış Yeri** ve **Emval Sınıfı** eşleşmesine göre en küçük istif numarasından başlayarak sırayla `İstif No`, `Adet` ve `M³` bilgilerini işler.
4. **Excel İndir (.xlsx)** butonuna tıklayarak tamamlanmış listeyi indirin.

---

## 4. Arayüz Araçları ve Kontroller

* **Canlı Hücre Düzenleme:** İndirmeden önce ön izleme tablosundaki `Satış Yeri`, `Cinsi, Nevi, Boy ve Sınıf`, `İstif No`, `Adet` veya `M³` hücrelerine tıklayıp klavyeden doğrudan değişiklik yapabilirsiniz. Üstteki KPI toplamları anında güncellenir.
* **Arama ve Durum Filtreleri:**
  * **Tümü:** İlandaki bütün partileri gösterir.
  * **İlanda Belli:** PDF'te istif numarası önceden sayı olarak yayımlanmış (sarı dolgulu) satırları süzer.
  * **Excel'den Dolan:** İkinci Excel dosyasından otomatik eşleştirilen satırları gösterir.
  * **Boş Kalan:** Henüz istif atanmamış partileri listeler.
* **Eşleştirme Özeti:** Üst çubuktaki **Eşleştirme Özeti** butonuna tıklayarak her emval sınıfı için *İlan Parti Sayısı*, *İlanda Belli*, *Excel Eşleşen*, *Boş Kalan* ve *Artan İstif* dağılımını tablo halinde inceleyebilirsiniz.
* **Üst Başlık Ekle Seçeneği:** Excel indir butonunun yanındaki bu kutucuk işaretli olduğunda, Excel tablosunun en üstüne Bölge/İşletme/İhale Tarihi başlık bloğu ile sarı satırların açıklama notu eklenir. Sadece ham tablo isteniyorsa işareti kaldırabilirsiniz.
* **Sıfırla:** Yüklü PDF ve Excel verilerini temizleyerek yeni bir ihale dosyası için ekranı sıfırlar.

---

## 5. Çıktı Excel Dosyası Yapısı

İndirilen `.xlsx` dosyası doğrudan baskıya ve depoda kullanıma hazır biçimde üretilir:

| Sütun | İçerik | Format |
| :--- | :--- | :--- |
| **A** | `Sıra No` | Tam sayı (`1, 2, 3...`) |
| **B** | `Satış Yeri` | Metin (Örn: `TARAKÇI BR SD`) |
| **C** | `Cinsi, Nevi, Boy ve Sınıf` | Metin (Örn: `1.Sn.Ub.Kl. Göknar Tomruk`) |
| **D** | `İstif No` | Yıl eki temizlenmiş tam sayı (`10`) veya boş |
| **E** | `Parti No` | Tam sayı (`3618`) |
| **F** | `Adet` | Binlik ayraçlı tam sayı (`#,##0`) |
| **G** | `M³` | 3 ondalıklı sayı (`#,##0.000`) |

> **Renklendirme Kuralı:** Çıktı Excel'inde **yalnızca** ihale PDF'inde istif numarası sayı olarak belli olan satırlar sarı renge boyanır; ikinci Excel'den sonradan doldurulan satırlar standart beyaz zeminde kalır.
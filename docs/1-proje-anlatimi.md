# 1. Proje nedir?

İncelenen sürüm: `a7a6bc2`, 28 Aralık 2026.

**Bu belgelerdeki işaretler**

- **[Denendi]**: Projenin geçici bir kopyası derlendi ve sayfa gerçekten çalıştırıldı. Kopyada SQL Server yerine SQLite (tek dosyalık küçük bir veritabanı) kullanıldı.
- **[Kod]**: Koddan okundu, ayrıca çalıştırılmadı.
- **[Doğrulanmadı]**: Kesin bilinmiyor, senin bilgisayarında kontrol edilmeli.

## 1.1 Amacı

Proje, küçük bir dükkânın ürünlerini, müşterilerini, çalışanlarını ve satışlarını tek yerden takip etmesini sağlayan bir **yönetim paneli**. Yönetim paneli, müşterinin değil dükkân çalışanının kullandığı ekran demektir.

- **Sorun:** Dükkân sahibi stoku deftere, müşteriyi telefona, satışı Excel'e yazarsa "bu ürün kaldı mı, bu müşteri ne aldı, bugün ne sattık?" sorularına hızlı cevap veremez.
- **Kimin için:** Elektronik veya beyaz eşya satan küçük bir işletmenin sahibi ve satış personeli. İstatistik sayfasındaki "Buzdolabı" ve "Laptop" sayaçları bunu düşündürüyor (`Controllers/istatistikController.cs:37-40`).

Projede amacı anlatan bir README yok. Bu bölüm koddan çıkarıldı, **senin niyetinle uyuşmuyorsa düzelt**.

> **Dikkat:** Adında "Online Ticari" geçse de proje bir internet mağazası değil. Sepet, ödeme ve müşteri girişi yok. Jüri sorarsa "dükkânın arka ofis programı" demek doğru olur.

## 1.2 Ne işe yarıyor? Bir günlük örnek

Ayşe Hanım'ın beyaz eşya dükkânında bir gün:

1. **Sabah:** Yeni gelen buzdolabını Ürünler ekranından ekler: ad, marka, stok, alış fiyatı, satış fiyatı, kategori.
2. **Öğlen:** Yeni bir müşteri gelir, Cariler ekranından kaydedilir. *Cari*, muhasebede alışveriş yapılan kişi ya da firma demektir.
3. **Satış:** Çalışan Can, Yeni Satış ekranında ürünü, müşteriyi ve kendini seçer; adet, fiyat ve toplamı yazar.
4. **Öğleden sonra:** Müşteri "geçen ay ne almıştım?" diye sorar. Cariler listesindeki "Satış Geçmişi" düğmesi cevabı gösterir.
5. **Akşam:** Ayşe Hanım İstatistikler sayfasında günün cirosuna ve kritik stoktaki ürün sayısına bakar.

**Bugünkü kodla bu gün baştan sona yaşanamıyor.** 2. adımda müşteri kaydedilmiyor (H1), 3. adımda stok düşmüyor (H9), 5. adımda o gün satış yoksa sayfa açılmıyor (H3). Ayrıntılar `docs/2-hatalar.md` içinde.

## 1.3 Modüller ve durumları

| Modül | İşi | Durum | Dayanak |
|---|---|---|---|
| Kategori | Ürün grupları; listele, ekle, güncelle, sil | **Çalışıyor**, ama ürünle ilişkisi kopuk (H4) | [Denendi] `Controllers/KategoriController.cs:14-52` |
| Ürün | Stok ve fiyat bilgisi; silince pasife alır | **Çalışıyor**, ama `13.000` yazılan fiyat 0 olur (H7) | [Denendi] `Controllers/UrunController.cs:14-79` |
| Ürün listesi (PDF/Excel) | DataTables ile arama, sayfalama, dışa aktarma | **Çalışıyor** [Denendi]: arama, sayfalama ve dışa aktarma düğmeleri geliyor; dosya indirme denenmedi [Doğrulanmadı] | `Views/Urun/UrunListesi.cshtml:124-136` |
| Departman | Bölümler, bölümün personeli ve personelin satışları | **Çalışıyor** | [Denendi] `Controllers/DepartmanController.cs:15-73` |
| Personel | Çalışan ekleme ve güncelleme, silme yok | **Çalışıyor**; ayrı `PersonelListe` sayfası açılmıyor (H19) | [Denendi] `Controllers/PersonelController.cs:15-67` |
| Cari | Müşteriler ve satış geçmişi | **Yarım**: listeleme ve silme çalışıyor, **ekleme çalışmıyor** (H1) | [Denendi] `Controllers/CariController.cs:14-64` |
| Satış | Satış kaydı, güncelleme, detay | **Yarım**: kaydediyor; stok düşmüyor, toplam hesaplanmıyor (H9, H10) | [Denendi] `Controllers/SatisController.cs:13-107` |
| Fatura | Fatura listesi | **Çalışmıyor**: sayfa derleme hatası veriyor (H2), ekleme ekranı da yok | [Denendi] `Controllers/FaturaController.cs:14-18` |
| Fatura kalemi | Faturanın satırları | **Yok**: yalnızca tablosu var | `Models/Siniflar/FaturaKalem.cs:11-27` |
| Gider | Kira, elektrik gibi harcamalar | **Yok**: yalnızca tablosu var | `Models/Siniflar/Gider.cs:11-22` |
| İstatistik | 16 sayaç kutusu | **Yarım**: o gün satış yoksa çöküyor (H3), "En Çok Satan" yanlış (H8) | [Denendi] `Controllers/istatistikController.cs:15-55` |
| Galeri | Ürün görselleri | **Çalışıyor**, pasif ürünleri de gösteriyor | [Denendi] `Controllers/GalleriController.cs:14-18` |
| Ürün detay | Tek ürünün tanıtımı | **Yarım**: hep 1 numaralı ürün (H22) | [Denendi] `Controllers/UrunDetayController.cs:16-17` |
| Giriş / yetki | Kullanıcı girişi | **Yok**: yalnızca `Admin` tablosu var (H5) | `Models/Siniflar/Admin.cs:11-28` |

## 1.4 Tablolar ve ilişkileri

Tablolar C# sınıflarından üretiliyor. Bu yönteme **Code First** denir: önce sınıfı yazarsın, tabloyu Entity Framework oluşturur. Tablo listesi `Models/Siniflar/Context.cs:11-21` içindedir.

Diyagramda `İ` ve `ı` harfleri, araç desteklemediği için `I` ve `i` yazıldı.

```mermaid
erDiagram
    Kategori |o--o{ Urun : "kopuk iliski (H4)"
    Departman ||--o{ Personel : "calistirir"
    Urun ||--o{ SatisHareket : "satilir"
    Cariler ||--o{ SatisHareket : "satin alir"
    Personel ||--o{ SatisHareket : "satisi yapar"
    Faturalar |o--o{ FaturaKalem : "icerir"

    Kategori {
        int KategoriId PK
        varchar KategoriAd
    }
    Urun {
        int UrunId PK
        varchar UrunAd
        varchar Marka
        smallint Stok
        decimal AlisFiyati
        decimal SatisFiyati
        bit Durum
        varchar UrunGorsel
        int Kategoriid "formun doldurdugu sutun"
        int Kategori_KategoriId FK "EF iliskisi, hep bos"
    }
    Departman {
        int DepartmanId PK
        varchar DepartmanAd
        bit Durum
    }
    Personel {
        int PersonelId PK
        varchar PersonelAd
        varchar PersonelSoyad
        varchar PersonelGorsel
        int Departmanid FK
    }
    Cariler {
        int CariId PK
        varchar CariAd
        varchar CariSoyad
        varchar CariSehir
        varchar CariMail
        bit Durum
    }
    SatisHareket {
        int SatisId PK
        datetime Tarih
        int Adet
        decimal Fiyat
        decimal ToplamTutar
        int Urunid FK
        int Cariid FK
        int Personelid FK
    }
    Faturalar {
        int FaturaId PK
        varchar FaturaSeriNo
        varchar FaturaSiraNo
        char Tarih
        datetime Saat
        varchar VergiDairesi
        varchar TeslimEden
        varchar TeslimAlan
        decimal toplamTutar
    }
    FaturaKalem {
        int FarutakalemId PK
        varchar Aciklama
        int Miktar
        decimal BirimFiyat
        decimal Tutar
        int Faturalar_FaturaId FK
    }
    Gider {
        int GiderId PK
        varchar Aciklama
        datetime Tarih
        decimal Tutar
    }
    Detay {
        int DetatId PK
        varchar urunAd
        varchar urunBilgi
    }
    Admin {
        int AdminId PK
        varchar KullaniciAdi
        varchar Sifre
        char Yetki
    }
```

**Sade okunuşu**

- **Merkezde `SatisHareket` var.** Her satış satırı üç soruya cevap verir: ne satıldı (`Urun`), kime (`Cariler`), kim sattı (`Personel`). Bağlar `Models/Siniflar/SatisHareket.cs:19-30` içinde.
- Bir departmanda çok personel çalışır, bir personel tek departmandadır (`Models/Siniflar/Personel.cs:30-33`).
- Bir kategoride çok ürün olması **amaçlanmış**, ama `Urun` tablosunda iki ayrı kategori sütunu oluşmuş. Form birini dolduruyor, ilişki ötekine bakıyor (H4).
- `Faturalar` ile `SatisHareket` arasında **hiç bağ yok**. Bir satışın faturası veritabanından bulunamaz.
- `Detay`, `Gider` ve `Admin` başka hiçbir tabloya bağlı değil.

**Yabancı anahtar** (foreign key, FK): bir tablodaki satırın başka tablodaki hangi satıra ait olduğunu gösteren numara. Örnek: `SatisHareket.Urunid = 5`, "bu satış 5 numaralı ürüne ait" demektir.

## 1.5 Bir isteğin yolu: "Yeni satış"

**MVC**, işi üçe bölen düzendir: *Model* veriyi, *View* ekranı, *Controller* aradaki kararı taşır. Controller içindeki, bir adrese karşılık gelen her metoda *action* denir.

### A. Formun açılması (GET: sayfayı iste)

1. Kullanıcı "Yeni Satış Yap" düğmesine basar: `Views/Satis/Index.cshtml:51`. Tarayıcı `/Satis/YeniSatis` adresini ister.
2. **Yönlendirme** (adresi doğru metoda eşleme) kuralı `{controller}/{action}/{id}`, bunu `SatisController` içindeki `YeniSatis` metoduna çevirir: `App_Start/RouteConfig.cs:16-20`.
3. `[HttpGet]` işaretli metot çalışır: `Controllers/SatisController.cs:19-49`. Ürün, cari ve personel listelerini veritabanından okur, `ViewBag` içine koyar. `ViewBag`, controller'dan ekrana küçük veriler taşıyan geçici bir çantadır.
4. `Views/Satis/YeniSatis.cshtml` HTML'e çevrilir. Üç açılır liste 15, 18 ve 21. satırlarda dolar.
5. Sayfa `Views/Shared/AdminLayout.cshtml:124` içindeki `@RenderBody()` yerine yerleşir. Sol menü ve üst çubuk buradan gelir.

### B. Formun gönderilmesi (POST: veriyi yolla)

6. Kullanıcı "Satış Yap"a basar. `<form method="post">` içinde adres yazmadığı için form aynı adrese gider: `Views/Satis/YeniSatis.cshtml:11`.
7. Bu kez `[HttpPost]` işaretli metot çalışır: `Controllers/SatisController.cs:51-58`.
8. **Model bağlama** devreye girer: MVC, formdaki `Urunid`, `Adet`, `Fiyat` kutularını aynı adlı özelliklere yazıp hazır bir `SatisHareket` nesnesi verir.
9. `s.Tarih` bugünün tarihi yapılır (54. satır), nesne `c.SatisHarekets.Add(s)` ile sıraya alınır (55. satır).
10. `c.SaveChanges()` (56. satır) Entity Framework'e "yaz" der. EF bunu bir SQL `INSERT` komutuna çevirir. Hangi veritabanına bağlanacağını `Web.config:69` söyler; bağlantının adı (`Context`) sınıfın adıyla aynı olduğu için kendiliğinden bulunur.
11. SQL Server, `Urunid`, `Cariid` ve `Personelid` gerçekten var mı diye bakar, sonra satırı kaydeder.
12. `RedirectToAction("Index")` (57. satır) tarayıcıyı satış listesine yollar. Böylece F5'e basınca aynı satış ikinci kez kaydedilmez.

```mermaid
sequenceDiagram
    participant T as Tarayici
    participant R as RouteConfig
    participant C as SatisController
    participant E as Context (EF)
    participant D as SQL Server
    T->>R: GET /Satis/YeniSatis
    R->>C: YeniSatis()
    C->>E: Uruns, Carilers, Personels
    E->>D: SELECT
    C-->>T: YeniSatis.cshtml (form)
    T->>C: POST /Satis/YeniSatis
    C->>E: Add(s), SaveChanges()
    E->>D: INSERT
    C-->>T: Index sayfasina yonlendir
```

**Bu yolda eksik olanlar:** girilen değerler denetlenmiyor, stok düşmüyor ve toplam hesaplanmıyor. 7. ve 10. adımların arasında olmalıydılar.

## 1.6 Kullanılan teknolojiler

| Teknoloji | Sürüm | Projedeki görevi |
|---|---|---|
| C# / .NET Framework | 4.7.2 (`StajProject.csproj:18`) | Programın dili ve çalıştığı ortam |
| ASP.NET MVC | 5.2.9 (`packages.config:9`) | Adresleri action'lara, action'ları ekranlara bağlar |
| Razor (`.cshtml`) | 3.2.9 (`packages.config:11`) | HTML içine C# yazmayı sağlar |
| Entity Framework | 6.5.2 (`packages.config:5`) | C# nesnelerini SQL tablolarına çevirir (ORM) |
| SQL Server Express | sürümü **[Doğrulanmadı]** | Verinin saklandığı yer (`Web.config:69`) |
| Migration | `Migrations/` | Sınıf değişince tabloyu değiştiren adım dosyası |
| LINQ | C# ile gelir | Sorguları C# ile yazmak: `c.Uruns.Where(x => x.Durum == true)` |
| Bootstrap | 5.2.3 (`packages.config:4`) | Hazır düğme, tablo ve sayfa düzeni |
| jQuery ve DataTables | farklı sürümler | Tabloda arama, sayfalama, dışa aktarma |

### Hazır şablonlar nerede kullanılıyor?

Bunları sen yazmadın. Sunumda açıkça söylemek güven verir.

| Klasör | Kullanıldığı yer |
|---|---|
| `Web` (SB Admin) | Genel çerçeve: `Views/Shared/AdminLayout.cshtml:13` ve hatalı yolla `:141` |
| `web2` (W3Layouts) | İstatistik kutuları: `Views/istatistik/Index.cshtml:21-62` |
| `thumber` (Colorlib) | Galeri: `Views/Galleri/Index.cshtml:17-79` |
| `AdminLTE-3.0.4` | Ürün detay: `Views/UrunDetay/Index.cshtml:29-37` ve `:364-376` |
| `Content`, `Scripts` | Açılış sayfası: `App_Start/BundleConfig.cs:11-27`, `Views/Shared/_Layout.cshtml:8-9, 36-37`; ayrıca `Views/Satis/Index.cshtml:8` |

## 1.7 Konuşma metinleri

### 30 saniye

> Merhaba, ben … Küçük bir dükkânın ürünlerini, müşterilerini, çalışanlarını ve satışlarını tek ekrandan yönettiği bir otomasyon geliştirdim. ASP.NET MVC 5, Entity Framework ve SQL Server kullandım. Kim, kime, neyi, kaça sattı; hepsi birbirine bağlı tablolarda duruyor. Hedefim yalnızca kayıt tutmak değil, dükkân sahibine "gerçekten kâr ettin mi?" sorusunun cevabını göstermek.

Son cümleyi, kâr özelliği hazır olunca "gösteriyor" diye değiştir.

### 2 dakika

> Merhaba, ben … Küçük işletmelerde stok bir defterde, müşteri telefonda, satış Excel'de durur. Dükkân sahibi "bu ürün kaldı mı, bu müşteri ne almıştı, bugün ne sattık?" diye sorunca cevabı bulmak zaman alır. Projem bu bilgileri tek yerde topluyor.
>
> Sistemde kategoriler, ürünler, departmanlar, personel, müşteriler ve satışlar var. Merkezdeki tablo satış hareketi. Her satış üç şeye bağlı: hangi ürün, hangi müşteri, hangi personel. Bu sayede bir müşterinin geçmişini de bir çalışanın satışlarını da tek tıkla görebiliyorum.
>
> Teknik tarafta ASP.NET MVC 5 kullandım. MVC işi üçe bölüyor: model veriyi, view ekranı, controller kararı taşıyor. Örneğin yeni satışta form SatisController'a gidiyor, Entity Framework bunu SQL komutuna çeviriyor, SQL Server kaydediyor. Tabloları elle açmadım; C# sınıflarımı yazdım, tabloları Entity Framework oluşturdu.
>
> En çok şeyi hatalardan öğrendim. Kategori numarasını tutan alanda küçük i, ana tabloda büyük noktalı İ kullanmıştım. Bize aynı görünen bu iki harf bilgisayar için farklıydı ve ürün ile kategori arasındaki bağ sessizce kopmuştu. Kod adlarında neden Türkçe karakter kullanılmadığını böyle öğrendim.
>
> Sıradaki hedefim projeyi sıradan bir kayıt programından ayırmak. Klasik programlar kârı satıştan eski alış fiyatını çıkararak bulur. Oysa fiyatlar artarken aynı ürünü rafa yeniden koymak daha pahalıdır. Ben bu farkı göstermek istiyorum. Teşekkür ederim, sorularınızı alabilirim.

Konuşurken yalnızca o gün gerçekten çalışan özellikleri anlat. Hata paragrafını, H4'ü düzelttikten sonra "bulup düzelttim" diye bitirebilirsin.

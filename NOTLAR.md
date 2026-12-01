# bağışpanel — yapılacaklar ve notlar

Bu dosya Meriç'in "notlara al, sonra senden isteyeceğim" dediği işleri tutar. İstediğinde "notlardaki şunu yap" demen yeterli.

## Onay bekleyen kararlar
- [x] Kategori ve alt kategori adı düzenleme: yapıldı (geçmiş bağışlar ve raporlar yeni adı görür).
- [x] Kullanıcı silme kalktı, yalnızca "Pasife al": yapıldı.
- [ ] Kullanıcı yetki ekranını sadeleştir: "Birimden gelen / istisna" özeti, istisnalar renkli.

## Tasarım
- [x] Açık, sıcak tema varsayılan; menü simgeli, geçişli; ana sayfa yenilendi; kurumsal menü adları.
- [x] Koyu/açık tema düğmesi (sol altta ay/güneş simgesi, tercih tarayıcıda saklanır).
- [ ] Koyu temayı tüm sayfalarda gözden geçir (tablolar, formlar, PDF önizleme, makbuz).
- [ ] Menü ve tema son cila: yazı tipleri, boşluklar, mobil menü, sayfa geçişleri.
- [ ] Küçükbaş PDF için 3 farklı tek-isim tasarımı (şu an tek tasarım var). Diğer PDF tasarımlarını da zenginleştir.
- [ ] Sayfa içi simgeler: tablolardaki ve formlardaki düğmelere simge.

## Ana sayfa
- [x] Bölümleri kullanıcı kendine göre aç/kapat ve sırala (kişiye özel kayıt).
- [ ] Demo verisi son 30 güne yayılsın (şimdi hepsi bugüne yazılıyor, grafik tek çubuk).
- [ ] Rol bazlı hazır ana sayfa şablonları (saha, çağrı merkezi, yönetici).

## Organizasyon / PDF
- [ ] Tabela boyutu: Meriç boyutu verecek (ayarda alan hazır, varsayılan 210×297 mm).
- [ ] Ülke bayrağı: yeni ülke için bayrak yükleme eklendi (Ülkeler sayfası). Hazır bayraklar 16 ülke; istenirse kapsamlı bayrak kütüphanesi gömülebilir.
- [ ] Video dosyası yükleme (şimdilik yalnızca dosya adı / https bağlantısı kayıtlı).
- [ ] Gerçek SMS sağlayıcısı bağlantısı (şimdilik mesajlar yalnızca kayda yazılır).

## Altyapı
- [ ] PostgreSQL'e geçiş, ciddi sunucu (docker-compose / Caddy / yedek hazır), HTTPS.
- [ ] GitHub deposunu tekrar **Private** yap (Claude GitHub uygulamasının yazma izni korunmalı).
- [ ] Render ücretsiz plan uyuyunca veri sıfırlanır; kalıcı veri için ücretli plan ya da kalıcı disk / harici veritabanı.

## Ertelenenler
- [ ] Web sitesi paneli (Sayfa Yönetimi, Menü Düzeni, Bağış Formları, Tasarım ve Alan Adı) taşınmadı.

## İletişim (yapıldı)
- Toplu SMS, Toplu E-posta, WhatsApp (gelen kutusu + şablonlu toplu), Gönderilen Mesajlar, İletişim Ayarları eklendi. Sistem Ayarları'ndaki "Entegrasyon" kaldırıldı (API anahtarı Web Sitesi → Web Sitesi Bağlantısı'na taşındı).
- Deneme/canlı mod: deneme modunda hiçbir şey dışarı gitmez.
- GERÇEK servislerle test EDİLMEDİ (yalnızca sahte sunucularla): Netgsm REST, Twilio, SMTP STARTTLS/SSL, Meta WhatsApp Cloud API. "Test mesajı gönder" ile doğrulanmalı.
- Meta tarafında: webhook URL + doğrulama jetonu + App Secret, onaylı şablonlar gerekir.
- Şifreler/anahtarlar DB'de düz metin (PostgreSQL/şifreleme aşamasında çözülecek).
- İzin/İYS: dernek bağış mesajlarında İYS kapsamı hukukçuya sorulmalı.

## Çağrı merkezi (ilk sürüm yapıldı)
- İletişim → Çağrı Merkezi: aranacaklar listesi, görüşme sonucu/not kaydı, görüşme kayıtları, günlük sayılar.
- Aramayı başlatma: şimdilik `tel:` bağlantısı (cihazdaki telefon/softphone). Santral webhook'u: İletişim Ayarları → Çağrı merkezi (POST JSON + anahtar). Gerçek santralle (3CX/Asterisk/Netgsm santral) DENENMEDİ.
- Bağışçı profilinde "SMS istemiyor" ve "Aranmak istemiyor" düğmeleri; toplu gönderimde istemeyenler numarasız ayrı listede görünür.
- İleride: tarayıcıdan tek tıkla arama (santral click-to-call API'si), gelen arama açılır penceresi, ses kaydı oynatma, ağırlıklı aranacak sıra.

## Profilim (yapıldı)
- Yan menüde herkese açık "Profilim" grubu: Profil Bilgilerim, Şifre ve Güvenlik, Mesaj Merkezi (iç mesajlaşma), Görev Takibi. Yetki gerektirmez; herkes yalnızca kendi mesaj/görevini görür.
- Görev atanınca kişiye Mesaj Merkezi'nden bildirim gider; tamamlanınca atayana bildirim gider. Menüde rozet sayıları var.
- Yetki ekranları: yeni birim varsayılan olarak tüm yetkiler açık; kişi yetkileri artık dolu/boş kutu (birimden farklı olanlar turuncu çerçeveli).
- İleride: mesajlara dosya eki, görev yorumları, e-posta/WhatsApp ile görev bildirimi.

## Şube ve Temsilcilikler (yapıldı)
- Sistem Ayarları → Şube ve Temsilcilikler. Dernek/Vakıf seçimi, şube/temsilcilik, yurt içi/yurt dışı, resmî bildirim takibi ve uyarılar.
- DOĞRULANMASI GEREKEN: dernek şube açılış bildirim süresi (30 gün) Kanun md. 23'ten varsayıldı; il sivil toplumla ilişkiler müdürlüğünden teyit edin. Vakıf için 1 ay (VBYS beyannamesi) kaynaktan alındı.
- İleride: şubeye bağlı kullanıcı/bağış/makbuz bloğu, şube bazlı rapor, şube genel kurul takvimi uyarısı (merkezden 2 ay önce), vakıf şube beyannamesi PDF.

## Raporlama ve Analiz + Kurum Yönetimi (yapıldı)
- Yeni menü grubu "Raporlama ve Analiz": Bağış Raporları (Bağış Yönetimi'nden taşındı), Dönemsel Karşılaştırma, Bağış Türü Analizi, Bağışçı Analizi, Saha ve Proje Analizi, İletişim Performansı. Yeni sayfalar yalnızca okur; her biri kendi yetki anahtarına bağlı (rkarsi, rtur, rbagisci, rsaha, riletisim).
- Yeni menü grubu "Kurum Yönetimi": Şube ve Temsilcilikler, Kullanıcı Yönetimi, Birimler ve Yetkiler (Sistem Ayarları'ndan taşındı).
- Deneme verisi artık son ~11 aya yayılıyor (analizler dolu görünsün diye).
- Mevcut kurulumlarda yeni analiz yetkileri yalnızca yönetici birimlerine otomatik verilir; diğer birimlere Birimler ve Yetkiler'den açılmalı.
- İleride: şube bazlı analiz, hedef/gerçekleşen, PDF/Excel dışa aktarım, haftalık e-posta özeti.

## Gönüllü Yönetimi + yeni bağışçı + dönem karşılaştırma (yapıldı)
- Menü: "Bağışçı ve Gönüllü İlişkileri" → Bağışçı Rehberi, Gönüllü Yönetimi. Kurum Yönetimi'ne Partner Kurumlar ve Banka Hesapları da taşındı.
- Gönüllü formu: kişisel, iletişim, meslek/yetkinlik, ilgi alanı, müsaitlik, yurt dışı, acil kişi, durum (Aday/Aktif/Pasif), KVKK onayı (zorunlu). Süzgeçler: durum, medeni durum, cinsiyet, il, ilgi alanı, müsaitlik, yaş aralığı, yurt dışı, ehliyet, şube. CSV dışa aktarım. Silme = KVKK silme talebi (kalıcı).
- Bağışçı Rehberi'nden bağış yapmadan "+ Yeni bağışçı ekle".
- Dönemsel Karşılaştırma: istenen iki ay (örn. Haz 2026 / Haz 2025) yan yana; Bağışçı Analizi: aylık yeni bağışçı kazanımı.
- İleride: gönüllü görev/vardiya takibi, gönüllü–Kalıcı Eser ilişkisi, gönüllüye toplu mesaj.

## Kalıcı Eser Projeleri (yapıldı)
- Saha Organizasyonu → Kalıcı Eser Projeleri. Proje kartı: tür (cami, sağlık ocağı, okul…), ülke/bölge/konum detayı, m², kapasite, hedef tutar (TL/USD/EUR + kur), sorumlu kişi, partner kuruluş (Partner Kurumlar'dan), sorumlu gönüllü, durum, tarihler.
- Sayaç: seçilen bağış türlerine yapılan ONAYLI bağışlar + elle girilen tutar; hedefe göre yüzde. İnşaat ilerlemesi ayrı (% ve notlar).
- Çizim/belge yükleme: PDF/PNG/JPEG/WEBP, en çok 1,5 MB, proje başına 40 dosya (uploads/eser/). Büyük çizimler (CAD, çok sayfalı PDF) için ileride gerçek dosya yükleme / nesne depolama gerekir.
- Web sitesi: GET /api/dis/kalici-eser ve /api/dis/kalici-eser/<id> (x-api-key). Yalnızca "Web sitesinde göster" işaretli projeler; kişisel veri/sorumlu telefonu yok. Sitede sayaç bu uçtan çekilir.
- Kur elle girilir (otomatik kur yok). Bağış türü birden fazla projeye bağlanırsa her ikisinin sayacına da işler.
- İleride: proje bazlı rapor/PDF, fotoğraf galerisi, harcama kalemleri (bütçe/gerçekleşen), gönüllü görev ataması, bağışçıya "projeniz %X tamam" bildirimi.

## Sponsorluk Yönetimi (yapıldı)
- Menü: Sponsorluk Yönetimi → Öğrenci ve Yetim Kartları, Sponsorluklar ve Ödemeler, Takip ve Raporlar.
- Kart: yetim / hafız (ikisi birden olabilir), ülke-bölge, doğum tarihi veya yaş, kimlik no (sponsora GÖSTERİLMEZ), okul/medrese, cüz ve son ezber yeri, bulunduğu yer (derneğin kendi yeri veya Partner Kurum), fotoğraf/video/belge, gelişme notları, "eğitimi/hafızlığı tamamladı".
- Sponsorluk: bağışçı + öğrenci, süre (12/18/24/36 veya özel ay), aylık tutar, TL/USD/EUR, aylık taksit veya peşin; kısmi ödemeler serbest. Beklenen tutar başlangıç gününe göre aylık hesaplanır; gecikme = eksik tutar / aylık.
- Her ödeme gerçek bağış kaydı olarak (Sponsorluk kategorisi: Yetim/Hafız/Öğrenci Sponsorluğu) işlenir → bağış raporlarında, makbuzda, analizlerde görünür.
- Sponsora giden kart: /sponsor.html?t=<token> (giriş gerekmez, tahmin edilemez 24 haneli bağlantı). Tamamlanınca aynı bağlantıdan "&s=1" ile yazdırılabilir sertifika. SMS şablonları Mesaj Şablonları'ndan düzenlenir (spatama, sphatirla, spgelisme, sptamam).
- Ödeme hatırlatma: elle (satır/toplu) veya otomatik (Takip ve Raporlar'da kapalı geliyor; eşik ve tekrar aralığı ayarlanır). SMS'ler İletişim Ayarları'ndaki deneme/canlı moda uyar.
- DİKKAT: çocukların kişisel verisi — velinin/vasinin yazılı izni ve KVKK aydınlatması kurumca alınmalı; kart linki yalnızca sponsora gider, "paylaşmayın" uyarısı var. Hukukçuya danışın.
- Sınırlar: video en çok 1,8 MB (kısa klip), PDF/foto 1,5 MB (fotoğraf otomatik küçülür). Büyük video için gerçek dosya yükleme/nesne depolama gerekir. Otomatik kur yok (bağış kuru sabit tablo).
- Düzeltme: gece 00:00–03:00 arasında UTC/yerel tarih farkı bazı günlük sayaçları yanlış güne bakıyordu; tüm "bugün" hesapları yerel saate alındı.
- Menüden çıkınca açık kalan "yeni/düzenle" formları artık kapanıyor.
- İleride: sponsor portalı (kendi ödemelerini görme/online ödeme), toplu fotoğraf yıllık güncelleme hatırlatması, sertifikanın PDF şablonu, öğrenci transferi (partner değişimi geçmişi), sponsorluk yenileme hatırlatması.

## Bağışçı profili yenilendi + sponsorluk entegrasyonu
- Profil: baş harfli kart, Ara/WhatsApp/E-posta düğmeleri, özet kutuları, sekmeler (Genel bakış, Bağışlar, Sponsorluk, İletişim izinleri). Sponsorluk sekmesinden: sponsorluk tanımla, detaya git, kart linkini SMS ile gönder, ödeme hatırlatması gönder; gecikme varsa profilin üstünde uyarı çıkar.
- Her sponsorluğun referans kodu var (SP0001…); sponsora giden SMS'te "havale açıklamasına kodu yazın" der.
- BANKA HAREKETİ EŞLEŞTİRME: sunucu tarafı HAZIR ve testli (POST /api/sp/banka/onizle ve /onayla: ekstre metninden kod → ad+tutar sırasıyla eşleştirir, aynı hareketi ikinci kez işlemez). Ekranı bilerek YAPILMADI (kullanıcı "daha sonra" dedi). Gerçek banka ekstresi biçimleriyle denenmeli.

## Banka Hareketleri + ana sayfa arama (yapıldı)
- Bağış Yönetimi → Banka Hareketleri: hesaba gelen paralar önce "eşleştirme bekleyen" kuyruğuna düşer, HİÇBİRİ kendiliğinden bağış olmaz. Satırda: gönderen/açıklama, öneri + güven (yüksek/orta/düşük/eşleşmedi) + nedenler; bağışçıyı değiştir/yeni ekle, tür seç, "Bağışı tamamla" (onaylı bağış, Havale/EFT, hareket tarihiyle) veya "Sponsorluk ödemesi olarak işle"; "Yoksay" (sebep zorunlu, geri açılabilir). Toplu işlem yalnızca kullanıcının seçtiği satırlarda.
- Öneri sırası: referans kodu (SP0001) → açıklamadaki telefon → önceden öğrenilmiş gönderen adı (her tamamlamada öğrenir) → ad benzerliği → aynı tutarlı aktif sponsorluk. Tür: öğrenilmiş / açıklamadaki kelime (fitre, zekât, kurban, burs…) / bağışçının son türü.
- Kaynaklar: (1) Ekstre yükleme: CSV (; , veya sekme; Türkçe sayı/tarih biçimleri) ve MT940 (:61:/:86:); dosya Windows-1254 ise otomatik çözülür. Aynı ekstre tekrar yüklenirse kopya oluşmaz (hash). Sadece gelen para alınır. (2) POST /api/dis/banka-hareket (x-api-key, IBAN + hareketler[]) → banka/aracı yazılımın göndermesi için. /api/dis/* uçları artık X-BP başlığı istemez (çerez kullanmadıkları için).
- ARAŞTIRMA (kaynaklar: netadam.net banka entegrasyonu rehberi, Ziraat Bankası MT940/942 sayfası): Türkiye'de üç yol var — banka web servisi/API (SOAP: Ziraat, Halkbank, Vakıfbank, Akbank, Yapı Kredi; REST/OAuth2: Garanti BBVA, QNB, Kuveyt Türk, İş Bankası, Enpara), MT940 ekstre dosyası (e-posta/SFTP/web servis; günlük/saatlik), açık bankacılık (lisanslı hizmet sağlayıcı + müşteri onayı gerekir). Bankadan "hesap hareketi sorgulama" yetkisi kurumsal başvuruyla alınır (şube/kurumsal internet bankacılığı), onay birkaç iş günü–birkaç hafta; sunucu IP'si bildirilmesi/sertifika gerekebilir; yalnızca sorgulama, para transferi yetkisi verilmez.
- YAPILMADI / SIRADAKİ: bankaya özel canlı bağlayıcı (SOAP/REST) — banka anlaşması ve test hesabı olmadan yazılamaz; önce MT940 SFTP/e-posta ile otomatik alım düşünülebilir. Gerçek banka ekstresi biçimleriyle (her bankanın başlıkları farklı) denenmeli; tutar/ad sütunu tanınmazsa başlık adı eklenir.
- Ana sayfa: genel arama kutusu (isim, telefon — 0/boşluk/+90 fark etmez, bağış no, SP kodu, gönüllü, öğrenci, eser, banka hareketi; yetkiye göre; "son baktıklarınız" listesi tarayıcıda tutulur) ve "Eşleştirme bekleyen banka hareketi" kısayolu.
- İleride: aynı gönderenin birden çok aylık toplu ödemesini bölme, hareket-bağış eşleşmesini geri alma, bağışçının IBAN'ını profilde saklayıp otomatik tanıma, bankaya göre ekstre şablonları.

## Kurum bilgileri, giriş ekranı, banka hesapları, Excel, videolu analiz (yapıldı)
- Kurum Yönetimi → Kurum Bilgileri (menü anahtarı kurumb): resmî ad, kısa ad, slogan, logo (PNG/JPEG/WebP, tarayıcıda 420 px'e küçülür, en fazla ~330 KB), telefon, e-posta, web, adres. Herkese açık GET /api/kurum giriş ekranını besler (yalnızca bu alanlar). Mevcut kurulumlarda yeni menü anahtarı yalnızca kullanıcı yönetimi yetkisi olan birimlere otomatik verilir.
- Giriş ekranı: solda kurum kimliği (logo/ad/slogan/iletişim), sağda form; mobilde alt alta; koyu temada uyumlu. Kalp işareti artık açık zeminde de görünür (renkli yarı).
- Banka hesapları: 27 bankanın resmî ticari ünvanı otomatik gelir; şube adı ve hesap no eklendi, hesap adı/şube/hesap no düzenlenebilir (banka ve IBAN değişmez). LOGO: gerçek banka logoları telif/marka nedeniyle eklenmedi; bankanın renginde kısaltma rozeti var. İsterseniz kurum kendi logo dosyalarını yükleyebilecek şekilde genişletilir.
- Bağış Al: telefon ülke kodu listesinde sondaki "TR" kısaltması kaldırıldı (yalnızca bayrak + kod).
- Bağışçı Rehberi → Excel: "Örnek Excel dosyası" (örnek satırlar + "Nasıl yüklenir" sayfası), "Bağışçıları Excel olarak indir" (rehber + bağış sayısı/toplam/son bağış), "Excel'den aktar" (önce önizleme: yeni/atlanacak/hatalı; onaydan sonra kayıt; kayıtlı numaralar varsayılan atlanır, isteğe bağlı güncellenir — boş hücre eski bilgiyi silmez). Telefon: 0, boşluk, +90 fark etmez; yurt dışı +ülke kodu ile. En fazla 5.000 satır / ~1,8 MB, yalnızca .xlsx. xlsx okuma/yazma bağımlılıksız (xlsx.js, openpyxl ile doğrulandı). Not: Excel numaranın başındaki 0'ı silebilir; 10 haneli 5xx numaraları yine doğru okunur.
- Analiz → Saha ve Proje Analizi: "Videolu bağış projeleri" bölümü (toplam birim/pay/tutar, tamamlanan, video bekleyen, iş akışı aşamaları, son 6 ay, projelere göre aşama tablosu, ülke dağılımı, en uzun bekleyen işler). Ana sayfadaki bekleyen işlerle aynı kaynaktan (birimler_org) beslenir; yeni videolu bağış geldikçe ikisine de düşer.

## Tarama turu (18 Kas): kalıcı eser kategorisi, bildirimler, bağışçı profili, zorunlu alanlar
- Kalıcı Eser: sabit "Kalıcı Eser" ana kategorisi (silinemez). Proje kaydedilirken "Bağış Al'da alt kategori aç" işaretliyse Kalıcı Eser › proje adı alt kategorisi açılıp sayaca bağlanır; proje formunda artık tüm bağış türleri listelenmez. Zorunlu: ad, tür, ülke, hedef > 0.
- Bildirimler (mod/bildirim.js, public/m-bildirim.js): 20 sn'de bir GET /api/bildirim; zil (masaüstünde yan menü başlığında), yan menüde sayaçlar, yeni WhatsApp/gelen arama/iç mesaj/görev için sağ altta açılır bildirim, sekme başlığında (n). Sunucu yetkiye göre süzer: WhatsApp yalnızca "twa" menüsünü görenlere, arama yalnızca "cagri" menüsünü görenlere, mesaj/görev yalnızca ilgili kişiye. Onay bekleyen bağış ve banka hareketi sayacı da kendi menü yetkisine bağlı.
- Yanıt uyarısı (İletişim Ayarları → Yanıt uyarısı): okunmamış WhatsApp sayısı ≥ eşik YA DA en eski mesaj ≥ N saat YA DA bugün cevapsız arama ≥ eşik olunca seçilen kullanıcılara SMS/e-posta; tekrar aralığı; "test uyarısı" düğmesi. 5 dakikada bir kontrol. Gönderim iletişim modu ve sağlayıcıya bağlıdır (Deneme modunda yalnızca kayda yazılır). Alıcının Kullanıcı Yönetimi'nde telefon/e-postası olmalı.
- Bağışçı profili: "+ Bağış al" (bilgiler önceden dolu), bağış satırında Kategori › Tür, kurban/kuyu/videolu pay-birim-ülke-aşama-video durumu, bağlı kalıcı eser projesi; Genel bakışta "Türlere göre" tablosu (fidan, Kur'an-ı Kerim vb.).
- Öğrenci/yetim kartı: Yetim kutusu artık hazır seçili gelmez. Zorunlu: ad, cinsiyet, ülke, doğum tarihi ya da yaş, yetim/hafız (en az biri), yetimse yetimlik durumu, eğitim türü, okul/medrese seçiliyse adı. Okul/medrese adı yazılırken eski girişler önerilir; aynı ad farklı yazımla gelirse tek yazım kullanılır; listede okul filtresi ve Takip ve Raporlar → Dağılım'da okul/medreseye göre dağılım var.
- Hatalar düzeltildi: Banka Hareketleri durumu Banka Hesapları/Bağış Al ile aynı değişkeni (ST.bk) kullanıyordu → sayfa çöküyordu (ST.bkh); sayfa verisi gelmeden çizim hata verebiliyordu (artık "Yükleniyor…"); ana sayfa/iletişim bazı tarihleri UTC hesaplıyordu (gece 00:00–03:00 arası bir gün geri) → yerel saat.
- Sıradaki öneriler: kategori ad düzenleme, kullanıcı silmeyi kaldırma (yalnızca Pasife al), yetki ekranı sadeleştirme, sertifika PDF şablonu, uyarılara "bana atanmış sohbet" mantığı (WhatsApp'ta sorumlu atama), Web sitesi paneli.

## Silme/pasife alma, ad düzenleme, elle WhatsApp (18 Kas)
- Bağış silinmez (yalnızca İptal). Kullanıcı silinmez (DELETE 405), yalnızca "Pasife al". Kullanımdaki bağış türü silinemez.
- Ana kategori adı (PUT /api/kategoriler {eski,yeni}) ve alt kategori adı (PUT /api/turler/:id {ad}) değiştirilebilir; türler id ile bağlı olduğundan bağış, rapor, filtre ve organizasyonda yeni ad görünür. Kalıcı Eser ve Sponsorluk adları sistemde kullanıldığı için sabit.
- WhatsApp toplu gönderilmez: GET /api/bagislar/:id/wa ve GET /api/org/pay/:id/wa?k=b|v mesajı şablondan hazırlar, wa.me bağlantısı döner; kişi kendi WhatsApp'ında gönderir (sms_log'a 'wa:' önekiyle yazılır). Elle SMS: POST /api/bagislar/:id/sms.
- Fikir (yapılmadı): havale açıklamasını yapay zekâ ile okuyup eşleştirme; API anahtarı, dış servis ve KVKK onayı gerekir.

## Kurban vekâlet (18 Kas)
- Bağış Al'da kurban türünde "Kurban vekâleti alındı" kutusu + yöntem. Web sitesi API'si (POST /api/dis/bagis) `vekalet: true` gönderirse yöntem "Online"; bağış onaylanınca hisselere geçer.
- Organizasyon ekranında vekâlet yok (bilinçli). Takip: Raporlama › Kurban Vekâlet Raporu (menü anahtarı `vekrap`): durum, nereden geldi (Web sitesi/Panel/Banka), yöntem, tarih, arama süzgeçleri; tek ya da toplu "alındı" işareti; Excel (eksik/tüm). Yeni menü yönetim birimine otomatik açılır, diğer birimlere Yetkiler'den verilir.
- Ana sayfa "Bekleyen işler"de Kurban › "Vekâlet alınmadı" kısayolu. Bağışçı profilinde hisse bazında vekâlet ✓/yok.

## Bekleyen / not alınan işler (18 Kas, kullanıcı: "notlarım kısmını en son soracağım")
- **Gerçek video yükleme (1):** şimdilik video bağlantı olarak bağlanıyor; panele doğrudan yükleme (boyut sınırı, saklama yeri, sıkıştırma, bağışçıya güvenli bağlantı) yapılacak.
- **Havale eşleştirmede yapay zekâ (3):** ayarlardan açılan isteğe bağlı özellik; varsayılan kapalı. API anahtarı, dış servise veri gönderimi için KVKK onayı gerekir.
- **Sertifika PDF şablonu (5):** kalıcı eser ve sponsorluk için bağışçıya verilecek sertifika.
- **Kartla online bağış / aylık sponsorluk:** web sitesi bölümüne gelince ele alınacak. Plan: kart bilgisi sağlayıcının güvenli sayfasında, sonuç webhook ile CRM'e düşer; tek formda "Tek sefer / Her ay"; sponsorluk kaydında "kartla otomatik" etiketi ve çekim durumu; çağrı merkezi için ödeme bağlantısı sonra. Sağlayıcı seçimi (iyzico, PayTR vb.) ve derneklerin üye iş yeri şartları henüz netleşmedi.
- Küçük ekler: Kesildi/Açıldı/Dağıtıldı'da isteğe bağlı "SMS gönder" kutusu; tam büyükbaşta tek vekâlet seçeneği; mali modül (gelir-gider, aidat) yalnızca klasik derneklere satılacaksa.
- Tanıtım sitesi: kullanıcı düzeltmelerini yazacak; ekran görüntüleri yalnızca tanıtılan menü grubu açık olacak şekilde yeniden alınacak.

## WhatsApp sorumlu atama (18 Kas)
- Gelen kutusunda her konuşmanın sorumlusu var (tablo wa_atama). PUT /api/wa/atama {tel, kullanici_id|null}, GET /api/wa/ekip (aktif kullanıcılar). Atanmamış konuşmaya ilk yanıtı yazan kişi otomatik üstlenir. Süzgeç: Hepsi / Benim / Atanmamış; "Bana ata" düğmesi.

## Sade ekran turu (18 Kas)
- Bağış Raporları: ana süzgeçler tek satırda (durum, ana/alt kategori, tarih aralığı); ödeme yöntemi, kanal ve sorumlu "Daha fazla süzgeç" altında (süzgeç seçiliyse otomatik açık). Tarih, bağış no ve tutar tek satırda.
- Kullanıcı Yönetimi: düğmeler tek satırda, durum etiketi, "Yeni kullanıcı ekle" açılır bölüm (düzenlerken otomatik açık).
- Bağış Türleri: ana kategori ekleme tek satırda, açıklama "Videolu bağış nasıl ayarlanır?" altına alındı.
- Sıradaki sade tur adayları: Birimler ve Yetkiler, Partner Kurumlar, Banka Hesapları, Gönüllü, Sponsorluk ekranları.

## Web sitesi (18 Kas) — ilk sürüm
- Site panelden yönetilir, aynı sunucudan /site adresinde yayınlanır (mod/site.js, public/site.js, panel: public/m-site.js). Sunucuda üretilen HTML; satır içi betik yok (CSP).
- Menüler: Tasarım ve Alan Adı (sset), Sayfa Yönetimi (spage), Menü Düzeni (smenu), Bağış Formları (sform). Ayarlar `ayar` tablosunda 'site' anahtarında JSON.
- 4 tema (Klasik, Sıcak, Modern, Uygulama): aynı içerik, farklı renk/köşe/yerleşim; ana ve vurgu rengi değiştirilebilir. Hero görseli tarayıcıda 1400 px'e küçülür, ayarda saklanır (/site/img/hero).
- Ana sayfa: üst menü, karşılama + hızlı bağış kutusu, kategori kartları, gerçek sayaçlar (0 olan gizlenir), web'de göster işaretli kalıcı eser projeleri (ilerleme çubuğu), hesap numaraları, alt bilgi, WhatsApp düğmesi (Kurum Bilgileri telefonu), mobilde alt gezinme çubuğu.
- Bağış: POST /api/site/bagis (herkese açık; X-BP başlığı, IP başına 10 dk'da 8 deneme, bal kutusu alanı, KVKK onayı zorunlu). Bağış "Bekleyen" + Havale/EFT + kaynak "Web sitesi" olarak düşer; ekranda banka hesabı ve bağış no gösterilir. "Her ay" seçilirse nota "Her ay bağış talebi (site)" yazılır (otomatik tahsilat YOK). Kurbanda vekâlet kutusu → 'Online'. Tam büyükbaş ve Videolu bağış türleri sitede yok.
- Yayında değilken site herkese "Çok yakında" döner; giriş yapmış kullanıcı önizler. Alan adı tanımlıysa o Host kökte siteyi açar (DNS + HTTPS sunucu kurulumunda ayrıca).
- Yapılacak: kartla ödeme (sağlayıcı seçilince), aylık otomatik tahsilat, kurban hisse/grup seçimi ve kuyu ülke seçimi sitede, sponsor seçimi (öğrenci/yetim kartı) sitede, haber/blog, video bölümü, sayfa görselleri, SEO (başlık/açıklama/og), çerez onayı, 4 temanın ince ayarı, tema önizleme görüntüleri, hızlı bağış sepeti.

## Sertifika (18 Kas)
- Tek tasarım: /sertifika/<kod> (mod/sertifika.js, public/sertifika.js). Sertifikada bağışçı/sponsor adı, proje adı (tür adı; fiyat ve biçim ekleri ayıklanır) ve tarih var; **tutar hiç yazılmaz**. Yazdır / PDF olarak kaydet düğmesi tarayıcı yazdırmasını kullanır (A4 yatay).
- Bağış sertifikası: türde "sertifika" tikli ise onayda otomatik gider; **kabul SMS'i ile sertifika bağlantısı tek mesajdır** ('sertifika' şablonu), ayrı kabul SMS'i gitmez (SMS israfı yok). Onaydan önce/iptalde sertifika açılmaz (404). Kalıcı eser türlerinde tik kapalı kalır.
- Yeniden gönderme: bağış satırındaki SMS/WhatsApp düğmesi, sertifikalı onaylı bağışta sertifika bağlantılı mesajı hazırlar (önizlemeli); sertifikasız ya da bekleyen bağışta kabul mesajıdır.
- Sponsor: "Sponsorluk belgesi" yalnız elle gönderilir (Sponsorluklar ve Ödemeler satırında WhatsApp/SMS simgeleri, her ay SMS gitmesin diye); "Tamamlama sertifikası" öğrenci tamamlandı işaretlenirken "bildir" seçiliyse gider ve aynı tasarımı kullanır. Sponsor jetonu bağlantıdadır: /sertifika/<jeton>?k=belge|tamam.
- Bağlantı adresi son istekten öğrenilir (ctx.sonHost); gerçek alan adına geçince değişiklik gerekmez.
- Yapılacak: sertifikaya dernek mührü/imza görseli, tür başına metin, QR ile doğrulama, kurban/hisse sertifikaları.

## Sertifika Ayarları (Bağış Yönetimi menüsü)
- 3 hazır tasarım (Klasik, Modern, Zarif), 4 renk, başlık/teşekkür cümlesi, imza (ad, unvan, görsel). Dernek adı ve logosu Kurum Bilgileri'nden.
- Her bağış türünde "Sertifika" seçimi: Gönderilmesin / Klasik / Modern / Zarif (Bağış Türleri tablosundan sonradan da değişir; yeni tür formunda da var).
- Sponsorluk belgesi ve tamamlama sertifikası tasarımı ayrı seçilir; metinleri sabit. Tutar hiçbir tasarımda görünmez.
- Önizleme `/sertifika/onizleme` yalnız giriş yapmış kullanıcıya açık (panelde iframe). Yedek fikir: mühür, QR doğrulama, türe özel metin.

## Kuyu numarası / PDF tasarımları (değerlendirilecek)
- Kuyu tabelası/PDF tasarımı tek tip olsun; ölçü (genişlik/yükseklik) girişi hiç istenmesin.
- PDF tasarımlarında derneğin logosu (Kurum Bilgileri) otomatik gelsin; daha güzel, sade bir tasarım yapılsın.

## Menü düzeni (karar)
- Sertifika Ayarları, Mesaj Şablonları, İletişim Ayarları Sistem Ayarları'na taşındı (PDF Şablonları yanında). İletişim'de günlük işler kaldı.
- Banka Hesapları Kurum Yönetimi'nde kalır: derneğin kendi hesapları, ileride çağrı merkezinden bağışçıya otomatik hesap bilgisi gönderilecek.
- Rapor birleştirme ve Banka Hareketleri taşıma önerisi kabul edilmedi.

## Raporlama sadeleştirme
- Raporlama ve Analiz menüsü 3 maddeye indi: Bağış Raporları, Analiz (sekmeler: Dönemsel karşılaştırma, Bağış türü, Bağışçı, Saha ve proje, İletişim), Kurban Vekâlet Raporu.
- Yetkiler eski anahtarlarla aynı (rkarsi, rtur, rbagisci, rsaha, riletisim); kullanıcı yalnızca yetkili olduğu sekmeleri görür. Sadece bir sekmeye yetkisi olana sekme çubuğu çıkmaz.

## Tanıtım sitesi: öne çıkarılacak özellikler (mutlaka konacak)
- Tanıtım sitesi hazırlanırken en önemli özellikler mutlaka öne çıkarılacak. Taslak liste (kullanıcı onaylayacak):
  - Sade ekranlar: dernek çalışanının anlayacağı, az menülü yapı
  - Bağış alma, onay, makbuz; bağışçı rehberi
  - Kurban, su kuyusu, videolu bağış ve kalıcı eser organizasyonu; toplu işlem; bağışçıya video ve bilgi mesajı
  - Sponsorluk (öğrenci/yetim), ödeme takibi
  - Sertifika: bağış türüne göre tasarım, otomatik SMS/WhatsApp, elle yeniden gönderme
  - SMS, WhatsApp, e-posta, çağrı merkezi tek yerde
  - Banka hareketi eşleştirme
  - Web sitesi yönetimi aynı panelde (4 tema, bağış formu)
  - Rol ve birim bazlı yetki, denetim kayıtları
  - Raporlar ve analiz (dönemsel, tür, bağışçı, saha)

## KVKK: her konumda ele alınacak (hukukçuyla kontrol ettirilecek)
Karar: KVKK konuları tek tek tüm ekran ve akışlarda ele alınacak. Teknik kontrol listesi (hukuki görüş değildir):
- Rol: dernek veri sorumlusu, biz veri işleyen. Dernekle veri işleme sözleşmesi + aydınlatma metni; VERBİS durumu derneğe ait.
- Bağış alma ve web sitesi bağış formu: aydınlatma metni + açık rıza kutusu (web formunda zorunlu kutu var, panelde "Bağış Al"da yok), rıza kaydı (tarih, kaynak).
- Çerez onayı ve aydınlatma sayfası (web sitesi).
- İletişim: SMS, WhatsApp, e-posta için izin ve vazgeçme (çık) yolu; toplu mesajda ret edenlerin hariç tutulması.
- Bağışçı hakları: erişim, düzeltme, silme/anonimleştirme talebi için ekran ve süreç; saklama süreleri (mali kayıtlar yasal süre).
- Dışa aktarma (Excel, PDF): kim, ne zaman indirdi kayıt altında; yetkiye bağlı.
- Yetki ve görünürlük: kullanıcı yalnızca yetkili olduğu veriyi görür; denetim kayıtlarında kişisel veriye bakma/değiştirme izi.
- Herkese açık bağlantılar: sertifika ve sponsor bağlantıları rastgele kodlu, arama motoruna kapalı; video ve konum bağlantıları için erişim kuralı.
- Yedekler: şifreli ve süreli; canlıda veritabanı güvenliği, HTTPS.
- Üçüncü taraf aktarım: SMS/WhatsApp/banka sağlayıcıları; yurt dışına aktarım varsa (bulut, yapay zekâ) açık rıza veya uygun güvence.
- Dijital asistan (yapay zekâ): açılırsa kişisel veri dışarıdaki servise gider; derneğin sözleşmede onayı, minimum veri, yetki sınırı, kayıt tutma; varsayılan kapalı.
- Çocuk verisi: öğrenci/yetim kartlarında maskeleme (sponsor raporunda isim/foto kısıtı).

## Dijital asistan (sonra konuşulacak)
- İki parça: (1) "Nasıl yaparım" yardım kütüphanesi (yapay zekâsız, arama + adımlar + "Git" düğmesi); (2) veri soruları ("bu ay kaç kurban kestim", "X'in video linki"): önce hazır soru kalıplarıyla, yapay zekâ derneğe özel ve varsayılan kapalı.
- Sol altta (zilin yanında) asistan düğmesi; kullanıcı yalnızca yetkili olduğu veriyle ilgili cevap alır.
- Maliyet tahmini (varsayım): soru başı Haiku 5.5 ~0,0007 $, Sonnet 5.5 ~0,013 $; 5.000 soru/ay: Haiku ~3-4 $, Sonnet ~65 $. Günlük/aylık limit konur. Resmî fiyat sayfasından teyit edilecek.
- API anahtarı bizde; dernekten istenen şey sözleşme/aydınlatmada üçüncü taraf aktarım onayı (KVKK).
- Bağlantılı soru: zil/"yapay zekâ olduğu belli olsun" cümlesi asistan düğmesi anlamına mı geliyordu, kullanıcıya teyit edilecek.

## Modül tanıtım videoları (pilot sonra)
- Yatay, altyazılı, ekran gezdirmeli kısa videolar; her modül için 1-2 dk; senaryo metni + SRT.
- Ortamda Türkçe sesli okuma aracı yok: seslendirmeyi dışarıdan (ses aracı ya da seslendirmen) ekleriz, ben videoya oturturum.
- Senaryo metinleri aynı zamanda yardım kütüphanesinin içeriği olur.
- Pilot önerisi: Kurban Organizasyonu (bağıştan videolu mesaja kadar akış).

## Her dernek için sunucu / kurulum / boyut (karar verilecek)
- Soru: her derneğin sistemini nasıl tutacağız? Bizim için kurulum ve bakım basit olmalı; hız ve boyut sınırları net olmalı.
- Seçenekler: (a) her derneğe ayrı küçük sunucu/kurulum (izole, KVKK için temiz, yedek ve silme kolay; maliyet ve bakım dernek sayısıyla artar), (b) tek sunucuda çok kiracılı yapı (ucuz, ama veri ayrımı ve hata riski daha yüksek). Başlangıç için (a) + tek komutla kurulum önerilir.
- Kurulum: derneğe yeni örnek açma tek komut/şablon olsun (alan adı, kurum bilgisi, ilk yönetici, demo verisi kapalı).
- Veritabanı: şimdi SQLite dosyası; canlı için PostgreSQL ya da düzenli, şifreli yedekli SQLite kararı.
- Dosya/video depolama: şu an sunucu diskinde; video 1,8 MB, foto otomatik küçültülür, PDF 1,5 MB. Gerçek video yükleme için ayrı depolama (bulut nesne depolama) ve dernek başına kota gerekir.
- Sınırlar (taslak): dernek başına disk kotası, tek dosya boyutu, aylık SMS/WhatsApp kullanımı, kullanıcı sayısı; pakete bağlanır ve ekranda kalan kota gösterilir.
- Hız: bağış listeleri ve raporlar sayfalı/süzgeçli; büyük Excel içe aktarma ve toplu işlemler arka planda; yoğun dönem (kurban) için yük testi.
- İzleme: sağlık kontrolü, hata kaydı, yedek doğrulama, güncelleme planı (tüm derneklere aynı sürüm).

## Tasarım turu: organizasyon, sertifika, sponsor kartı, makbuz (iyice çalışılacak)
- Tüm organizasyon yapısında (kurban, kuyu, videolu bağış, kalıcı eser), sertifikaların hepsinde, sponsor kartında ve makbuz tasarımında detaylı tasarım çalışması yapılacak.
- Videolu organizasyon PDF'inde 20-40-60-80-100'lü sayfa tasarımları var. Yeni fikir: PDF alırken "sayfada kaç isim olsun" serbest girilsin (örn. 50 isim); sistem satır/sütun sayısını, sayfa yönünü ve yazı boyutunu isim sayısına göre kendisi ayarlasın; uzun isim satıra sığacak şekilde küçülsün, taşma olmasın.
- Kuyu numaralandırma: gerekmeyebilir ya da PDF/tabela oluşturulurken verilsin; bu karar bekliyor (öneri: numara tabela alınırken otomatik verilsin, ayrı adım ve "numara yok" engeli olmasın).

## Cila (20 Kas)
- Koyu tema 47 ekranda gözden geçirildi: belirgin sorun bulunmadı.
- Mobil: menü düğmesi hiç yoktu (menü ekran dışında kalıyordu); üst çubuğa menü düğmesi + kurum adı eklendi, menü açılınca arkası kararır, bir sayfaya gidince kapanır. Ana Sayfa'da taşan kartlar düzeltildi. 46 ekranda yatay taşma yok.

## Numaralandırma menüsü kaldırıldı (20 Kas)
- Numaralandırma menüsü kalktı. Kuyu numarası, hedef dolunca sistem tarafından otomatik verilir (tek sayaç) ve tabela/PDF'te çıkar. "Açıldı" SMS'indeki {kuyu_no} bu yüzden dolu gelir.
- Su Kuyusu Projeleri sayfasında kapalı bir "Kuyu numaraları" kutusu var: kurumlara öneri notu + "sıradaki numara" ayarı (başka sistemden geçişte ilk numara için).
- Öneri notu (kurumlara): "Kuyu numaralarını sürekli değiştirmeyin. Raporlama ve kuyu takibi (hangi ülkede ne açıldı) için düzen sağlar."
- Tam büyükbaş: 7 farklı isim ve farklı telefon yazılabilir, mevcut davranış korunur (tek vekâlet seçeneği eklenmeyecek).
- Eski seri/önek yönetimi arayüzden kalktı; API'si duruyor.

## Kuyu numaralandırma tamamen kaldırıldı (20 Kas, güncel karar)
- Otomatik kuyu numarası, seri/sayaç, Numaralandırma menüsü ve "Kuyu numaraları" kutusu kaldırıldı (her ülkenin ve her kuyu tipinin numaralandırması farklı olduğu için).
- Kuyuyu sistem her zaman KY-YYYY-NNNN koduyla tanır. İsteğe bağlı "Kuyu no" alanı kuyu detayında elle yazılır (derneğin kendi numarası); tabelada/PDF'te önce o, yoksa kuyu kodu görünür. "Açıldı" SMS'indeki {kuyu_no} aynı kuralı kullanır.
- Önceki "Kuyu numaraları" öneri notu artık gösterilmiyor (numara sistem tarafından verilmediği için).

## Kuyu tabelası ve "Kuyu no" kaldırıldı (21 Kas, en güncel karar)
- Kuyu tabelası PDF'i, tabela boyut/tasarım ayarları ve elle "Kuyu no" alanı kaldırıldı. KY-YYYY-NNNN kodu yalnızca arka planda kimlik olarak durur (arama, iptal uyarısı, Ana Sayfa, Analiz); listede, SMS'te ve ekranda gösterilmez. Eski kayıtlar etkilenmez.
- Kuyu, bağışçı isimleri + ülke + tarih ile takip edilir. "Kuyunun adı" isteğe bağlı bir etikettir (kaldırılabilir, karar bekliyor).
- "Açıldı" SMS'i: "Sayın {ad}, su kuyunuz {ülke} ülkesinde {tarih} tarihinde açılmıştır."
- Tek tip, ölçüsüz, kurum logolu tabela ileride geri gelebilir (üstteki eski maddeler bu karara göre okunmalı).


## Geriye dönük raporlama ilkesi (21 Kas, çok önemli)
- Sistemde pasife alınan, silinen ya da adı değişen hiçbir şey geçmiş raporu bozmamalı.
- Kullanıcı: silinmez, yalnızca pasife alınır (geçmiş bağışlarda sorumlu adı kalır). Ülke, partner, banka hesabı, bağış türü: kullanımdaysa silinemez. Ana ve alt kategori adı değişince geçmiş yeni adı görür.
- Kalıcı eser projesi: bağış toplanmışsa silinemez (durum "Askıda" yapılır). Gönüllü silme KVKK talebi içindir: ad, telefon, adres gibi kişisel bilgiler silinir, kayıt "Silinmiş kayıt / Pasif" olarak sayımlarda kalır.
- Yeni eklenecek her silme/pasife alma bu kurala uymalı; testlerde kontrol edilir.

## PDF başlığı ve serbest isim sayısı (21 Kas, yapıldı)
- Kurban ve videolu PDF'lerde üst bölüm: solda TR bayrağı, ortada dernek logosu ve adı, sağda seçilen ülkenin bayrağı; altında büyük tür başlığı (örn. KURANI KERİM) ve küçük bilgi satırı.
- Videolu bağış listesinde "Sayfada kaç isim" serbest girilir (10–120); satır, sütun, sayfa yönü ve yazı boyu otomatik, taşma yok.
- Küçük ekler ("SMS gönder" kutusu) gerekmiyor, kapatıldı.

## Sahadan WhatsApp ile otomatik video akışı (21 Kas, sonra bakılacak)
- Gördüğümüz akış: kurban PDF'i WhatsApp'tan sahadaki partnere otomatik gider (PDF'te listeye özel karekod/kod), saha videoyu aynı hatta geri gönderir, sistem videoyu alıp listeyle eşleştirir, yükler ve bağışçıya bağlantıyı gönderir.
- Eşleştirme yolları: (1) saha PDF mesajına "yanıtla" ile gönderirse zincir listeyi belli eder (en sağlam), (2) açıklamadaki kod, (3) videodan kare alıp karekod okuma (kaliteye bağlı, en zayıf).
- Gerekenler: WhatsApp Business API (Meta işletme doğrulaması), gelen mesaj alıcı ucu, gerçek video yükleme ve depolama, PDF'e makine için küçük karekod.
- Önerilen sıra: (1) panelden elle video yükle + listeyle eşleştir, (2) PDF'e küçük karekod, (3) WhatsApp API. Otomatik gönderim yerine eşleşen video önce "Video kontrolü"ne düşsün, onaylayan kişi göndersin (yanlış videonun bağışçıya gitmesi riski).

## Döviz kuru (21 Kas, yapıldı)
- Eskiden kur kodda sabitti (USD 35, EUR 38). Şimdi TCMB günlük kuru (döviz alış) açılışta ve 6 saatte bir otomatik çekilir; Kur Bağış Al ekranında, dolar/euro seçilince tutarın altında görünür ("100 USD × 42,12 = 4.212 ₺ · TCMB · tarih"); Kurum Bilgileri düzenleme yetkisi olan "kuru değiştir" ile elle yazar, "Otomatiğe dön" ile TCMB'ye geri alır. Çekilemezse eski kur korunur ve hata görünür.
- Her bağış kendi anındaki TL karşılığını saklar; kur değişince eski kayıtlar değişmez.
- Canlıda sunucunun tcmb.gov.tr'ye erişebildiği ilk çalıştırmada doğrulanmalı (geliştirme ortamında ağ kapalıydı; testler sahte sunucuyla).
- Kalıcı eser projesinin kuru projeye özel elle girilir (otomatik değil).

## Denetim (21 Kas akşam)
- Temiz kurulumda 42 ekran, demo veriyle 42 ekran, 42 bin bağışlı veriyle hız (0,1–0,2 sn; CSV 42 bin satır 1,5 sn) tarandı.
- Bulunup düzeltilenler: Şubeler ↔ Mesaj Şablonları ekran çökmesi (ortak hafıza adı), açılışta nadir "bnKur tanımsız" hatası (betik yükleme yarışı), CSV indirmede sessiz 5000 sınırı (artık 50 bin), sponsor otomatik hatırlatma SMS'inde "localhost/undefined" bağlantı adresi (artık son görülen adres ya da PUBLIC_URL).
- Güvenlik denendi: başlıklar (CSP, nosniff, DENY), çerez HttpOnly+SameSite, yanlış şifre 5 denemeden sonra 429, CSRF başlığı yoksa 403, veritabanı/kod dosyaları dışarıdan okunamıyor.
- UYARI: Render test ortamı ücretsiz plandır, DEMO=1 ve KALICI DİSK YOKTUR. Orada girilen gerçek kurum bilgisi/veri yeniden başlatmada silinir. Gerçek kullanım için VPS + Docker + otomatik yedek (KURULUM.md) şart.
- Test edilmeyenler: gerçek SMS/WhatsApp, TCMB kuru (canlıda ilk çalıştırmada bakılacak), gerçek telefon/yazıcı çıktısı, farklı rollerle tüm ekranlar elle.

## Yeni modüller (21 Kas): Kumbara, Yedekleme, Hatırlatma, Rehber
- **Kumbara Yönetimi** (Saha Organizasyonu): kumbara kaydı (KM-0001…), yer/tür/yetkili, sayım girişi (TL/USD/EUR, TL karşılığı sayım günü kuruyla). Silme yok: kumbara Pasif olur, yanlış sayım nedenle iptal edilir (raporda üstü çizili kalır). 60+ gündür sayılmayan uyarısı. Henüz bağış raporlarına dahil DEĞİL ve QR yok; ileride istenirse eklenir.
- **Yedekleme** (Sistem Ayarları): durum (düzenli/eski/yok), "Şimdi yedek al", liste, indirme (denetim kaydı). Otomatik yedek sunucuda backup.js --loop ile; yedeği sunucu dışına da kopyalamak şart (KURULUM.md).
- **Hatırlatma**: Görev Takibi'ne bağışçı bağlantısı (gorev.bagisci_id); bağışçı kartında "Hatırlat" düğmesi; vadesi gelen/geciken görevler zilde ("gorevvade").
- **Yardım ve Rehber** (Profilim, herkese açık): aranabilir "Nasıl yaparım?" adımları (public/m-rehber.js, RH dizisi). Yeni modül eklenince buraya da girdi eklenmeli.
- Tanıtım sitesi konumlandırma: "tek panelde bağış + kurban/su kuyusu videolu organizasyon + sponsorluk + gönüllü + WhatsApp/SMS, geriye dönük tam raporlama (hiçbir şey silinmez)".

## Video yükleme (21 Kas)
- Videolar sunucuda saklanır: `DATA_DIR/videos/` (akış olarak yüklenir, MP4/MOV/WebM, `VIDEO_MAX_MB` varsayılan 500, diskte 1 GB boş yer yoksa reddedilir). `videolar` tablosu; birimin `video` alanı `vid:ID` tutar (eski dış bağlantı/ad kayıtları da çalışır).
- Bağışçıya SMS'te `{link}` = `…/izle.html?t=<rastgele jeton>`: kurum logolu sayfa, giriş yok, Range destekli. Jeton pay başınadır (paylar.vtoken); ilk/son izleme ve izlenme sayısı tutulur (viz_ilk, viz_son, viz_say) — henüz ekranda gösterilmiyor, istenirse "bağışçı izledi" rozeti eklenir.
- Videolar DB yedeğine girmez: KURULUM.md'ye rclone copy adımı eklendi. Render ücretsiz test ortamında disk kalıcı değil, video orada kaybolur (yalnız deneme).
- "Videoyu kaldır" yalnızca bağlantıyı çözer, dosya diskte kalır (geriye dönük raporlama ilkesi). Temizlik aracı yok; ileride gerekirse "bağlı olmayan videolar" listesi eklenir.

## Bağışçı profilinde video (23 Kas)
- Video, organizasyonda gönderim aşamasına (adim>=4: "Kontrol tamam, gönder") gelince profile düşer; öncesinde profilde "video yok" görünür ve profilden gönderim 409 verir.
- Bağışçı profili → Bağışlar: gönderim aşamasındaki her payda "Videoyu izle" (açılır oynatıcı, yüklenen videolar için), "Yeni sekmede aç" ve "SMS gönder / SMS'i tekrar gönder" düğmesi. Endpoint: POST /api/org/pay-video/:payId (bağışçı düzenleme yetkisi; paylar.vs işaretlenir, denetim kaydı `video_sms`). Telefon yoksa 409.

## Profil sadeleştirme ve gönderim önizlemesi (23 Kas)
- Bağışçı profili → Bağışlar: çok hisseli bağışta tek özet satır ("7 hisse · Tamamlandı · Çad · 7 vekâlet eksik · video 7/7 gönderildi"), hisse ayrıntısı açılır liste içinde. Tek hissede tek satır.
- Profildeki tüm SMS düğmeleri (video, sponsor kartı linki, ödeme hatırlatma) önce önizleme penceresi açar: metin + alıcı + Gönder/Vazgeç. Önizleme uç noktaları SMS kaydı oluşturmaz (GET .../onizleme).

## Giriş ve kullanıcı adı (23 Kas)
- Giriş: kullanıcı adı ya da e-posta (e-posta yalnızca tek kullanıcıya aitse eşleşir). Telefonla giriş yok (ortak telefon, format karışıklığı); ileride SMS doğrulama kodu (2. adım) olarak telefon eklenebilir.
- İlk girişte kimseye ad sorulmaz. Yönetici kullanıcıyı açarken ad soyad, kullanıcı adı/e-posta, şifre ve yetkiyi kendisi girer. Varsayılan "Yönetici" hesabının adı Profilim → Profil Bilgilerim'den değiştirilir (Ad soyad alanı yalnızca Kullanıcı Yönetimi yetkisi olanlara görünür); diğer kullanıcıların adını yönetici Kullanıcı Yönetimi'nden değiştirir.
- Yeni kullanıcı formunda ad soyaddan kullanıcı adı önerilir (Meriç Çümen → meric.cumen).
- .card içinde başlık+açıklama boşluğu genel CSS ile düzeltildi.

## KVKK uygulaması (23 Kas, yapıldı; hukukçu kontrolü şart)
- **Rıza/aydınlatma kaydı:** Bağış Al'da kayıtsız/rızasız bağışçı için "Aydınlatma metni okundu/iletildi" kutusu zorunlu (Kurum Yönetimi → KVKK'dan kapatılabilir, önerilmez); kayıt: tarih, kaynak (Panel/Web formu/Kurum beyanı), metin sürümü. İletişim izni ayrı ve isteğe bağlı kutu. Web formunda "aydınlatma metnini okudum" (zorunlu) + isteğe bağlı iletişim izni; ayrı herkese açık sayfa `/aydinlatma.html` (metin panelden düzenlenir, sürümlenir).
- **Bağışçı hakları:** Kurum Yönetimi → KVKK ve Veri Talepleri: talep kaydı (30 gün süre takibi, geciken uyarısı, kapatırken sonuç/gerekçe zorunlu). Bağışçı kartında: veri dökümü indir (erişim hakkı), veri talebi kaydet, **anonimleştir** (ad/telefon/e-posta/adres silinir, adına bağış yapılanlar, notlar, mesaj metinleri, WhatsApp konuşmaları, izleme/sertifika/sponsor bağlantıları kapanır; bağış tutarı/tarih/tür raporlarda KALIR; aktif sponsorluk varsa engel).
- **İzler:** bağışçı kartı görüntüleme (15 dk'da bir), veri dökümü, anonimleştirme, dışa aktarma (CSV'ler dahil), aydınlatma metni değişikliği Denetim Kayıtları'nda.
- **Toplu mesaj:** varsayılan "yalnızca iletişim izni vermiş bağışçılara"; kapatılırsa uyarı. (Makbuz/sertifika/video mesajları hizmet mesajı sayılır, bundan etkilenmez.)
- **Güvenlik:** noindex (api, izle, sponsor, sertifika, aydınlatma), HSTS (PUBLIC_URL https ise), yedek şifreleme (BACKUP_KEY, AES-256-GCM; KURULUM.md), anonimleştirilen kişi arama/gönderimden çıkar.
- **Hukukçuyla netleştirilecek:** saklama süreleri; kurban/adak bağışının din ile ilişkisi (m.6 dernek istisnası); yurt dışı partner aktarımı; ticari ileti izni (İYS); VERBİS; veri işleme sözleşmesi; çocuk verisi (öğrenci kartı) ek önlemleri. Ekrandaki envanter/metinler taslaktır.
- **Yapay zekâ (havale eşleştirme):** henüz yok; açılırsa varsayılan kapalı + yazılı onay.

## Veri Aktarımı (23 Kas, yapıldı)
- Kurum Yönetimi → **Veri Aktarımı**: geçmiş bağışlar ve kumbaralar (+ isteğe bağlı sayım geçmişi) Excel'den. Örnek şablon (bağış türleri sayfası dahil), önizleme (hatalı/mükerrer ayrı), onay.
- Aktarımda SMS/sertifika/organizasyon kaydı/video OLUŞMAZ; bağış "Onaylı", kaynak "Excel aktarım (geçmiş)"; yeni bağışçıya rıza kaynağı "Kurum beyanı (Excel aktarım)". **Beyan kutusu zorunlu** (verinin hukuka uygun elde edildiği, aydınlatma yapıldığı) — KVKK sorumluluğu kuruma.
- Mükerrer: Eski Bağış No varsa o, yoksa kişi+tarih+tür+para+tutar. Döviz bağışta TL karşılığı Excel'de yazılır (o günkü kur).
- Her aktarım bir **parti**: "Aktarım geçmişi"nden geri alınır (kayıtlar silinmez → İptal; kumbara Pasif, sayımlar iptal; xid serbest kalır, düzeltilmiş dosya tekrar alınabilir).

## Sadeleştirme (23 Kas, yapıldı)
- **Modüller aç/kapa** (Kurum Bilgileri altı): kurban, kuyu, videolu, eser, kumbara, sponsorluk, gönüllü, web sitesi, WhatsApp, çağrı merkezi, toplu e-posta. Kapalı modül menüden ve API'den kalkar (yetki süzgeci), veri silinmez. Çekirdek modüller kapatılamaz. Not: web sitesi kapatılsa bile kamuya açık bağış formu API'si çalışır (ayrıca kapatmak gerekirse yapılır).
- **Bekleyen işler** kartına "Takip" grubu: ödemesi geciken sponsorluk, 60+ gün sayılmayan kumbara, vadesi gelen görevlerim, süresi dolan KVKK talebi.
- **Telefonda tablolar kart satırı** olur (≤640px; başlıklar etiket). Genel kural, tüm listeler.
- Kalan cila fikirleri: koyu tema kontrast taraması, sayfa geçişleri, ortak boş durum metinleri.

## KVKK: "her bağışçıdan tek tek onay mı?" — netleştirme (23 Kas, Meriç dönecek)
**Kısa cevap: hayır, tek tek imza/onay toplanmaz.** Üç ayrı şey var:
1. **Aydınlatma (bilgilendirme)** — onay DEĞİL, bilgi verme yükümlülüğü. Herkese aynı metin: web formunda link, telefonda/elden bağışta söz + SMS/makbuzda link. Sistem "iletildi" kaydı tutar (tarih, kaynak, metin sürümü). Bağış alırken tek kutu; bağışçıdan imza istenmez. Zaten kayıtlıysa tekrar sorulmaz; metin değişirse (sürüm) yeniden bildirilir.
2. **Açık rıza** — çoğu zaman GEREKMEZ. Bağış makbuzu, sertifika, video gönderimi, sponsorluk bilgisi = "sözleşmenin ifası / hukuki yükümlülük / meşru menfaat" dayanağı; rıza şart değil.
3. **İletişim izni (kampanya/tanıtım SMS, arama, e-posta)** — ticari elektronik ileti rejimi (İYS/6563). Bağış anında tek ihtiyari kutu ("Bilgilendirme mesajı almak istiyorum"). İşaretlemeyenlere toplu kampanya gitmez (sistem süzer); makbuz/sertifika/video yine gider.
**Toplu geçiş:** mevcut/eski bağışçılar için tek tek onay yok → tek seferlik aydınlatma SMS'i (toplu) + isteyen çıkabilsin linki; Excel aktarımda "kurum beyanı" ile kayıt (yapıldı).
**Bağışçıya özel olan yalnızca:** talepler (silme/bilgi) ve izin kaydı — talep gelince tek kişi için işlenir.
**Hukukçuya sorulacak:** dernek için dini/inanç verisi (kurban/adak) istisnası, mevcut bağışçılara toplu aydınlatmanın biçimi, İYS kaydı gerekli mi.
Yapılacak (istenirse): toplu "aydınlatma bildirimi" SMS'i + panelde "aydınlatma iletilmeyen bağışçı sayısı" göstergesi.

## Sıradaki: KVKK incelemesi (Meriç ile birlikte, sonra)
Temel hazır (aydınlatma, rıza kaydı, talepler, anonimleştirme, iz kaydı, yedek şifreleme). İnceleme gündemi: aydınlatma metninin kurum bilgisiyle düzeltilmesi, onay modeli (yukarıdaki not), mevcut bağışçılara toplu aydınlatma SMS'i, "aydınlatma iletilmeyen" göstergesi, hukukçu soruları, yapay zekâ (havale eşleştirme) kararı.

## Fikir: aydınlatma bağlantısı SMS/WhatsApp ile (Meriç önerisi, 23 Kas; KVKK incelemesinde karara bağlanacak)
- Bağışçıya kişiye özel link gider (izle.html'deki gibi token); sayfada yalnızca aydınlatma metni + isteğe bağlı iletişim izni kutuları görünür.
- Sistem kaydı: gönderildi / açıldı (tarih) / izin verdi-vermedi. Aydınlatma için "onaylıyorum" kutusu ZORUNLU yapılmaz (aydınlatma rıza değil, bilgi); açılma = iletildi kanıtı. Kutu yalnızca iletişim izni için, ihtiyari.
- Kullanım yerleri: bağış sonrası otomatik link (makbuz SMS'ine ek), bağışçı profilinden "Aydınlatmayı gönder", eski bağışçılara toplu gönderim, "aydınlatma iletilmeyen" göstergesi.

## Uçtan uca QA (23 Kas, Meriç yokken) — sonuç
Yöntem: temiz veritabanında "gerçek dernek" senaryosu (kurum, şube, 4 kullanıcı/birim, 2 partner, 2 banka, türler, ~130 bağış, kurban/kuyu/videolu organizasyon, video yükleme+SMS, PDF listeleri, Excel aktarımları, sponsorluk, banka hareketi eşleştirme, kumbara, eser, gönüllü, toplu SMS, KVKK, yedek, dış API, herkese açık bağlantılar, 5 rolle 55 GET ucu, 52 ekran×2 ekran boyutu tarama). 209 kontrol, hepsi geçti; bulunan hatalar düzeltildi.
**Bulunup düzeltilenler:** dış API `xid zorunlu` denetimi yorum satırına düşmüştü (çalışmıyordu); CSV dışa aktarımda formül enjeksiyonu (=, +, @ ile başlayan ad Excel'de çalışabilirdi); çift tıklamada çift bağış; tutar/adet için üst sınır yoktu (1e12 kabul ediliyordu); Veri Aktarımı sayfası ilk açılışta hata veriyordu; Gönderilen Mesajlar yalnızca son 300'dü (arama/daha eski eklendi).
**Bilinen eksik/tasarım notları:** (1) Bağışçı birleştirme yok: aynı kişi iki telefonla iki kayıt olur (banka eşleştirme bu yüzden aday listesi verir). (2) Muhasebe birimi "Bağış Al" yetkisine sahip değil (Birimler ve Yetkiler'den açılır). (3) "Yalnızca izin verenlere" toplu gönderimde kimsede izin kaydı yoksa alıcı çıkmaz — izin toplama KVKK incelemesinde. (4) Modül kapatılsa da kamuya açık bağış formu API'si çalışır. (5) Admin sorumlu adı "Yönetici" görünür (Profil Bilgilerim'den değişir). (6) Gerçek SMS/WhatsApp sağlayıcısı bağlı değil, deneme modu. (7) Anonimleştirilen kişi organizasyon PDF'lerinde "Anonim" yazar. (8) Toplu kuyu bağışında 1 bağışçı çok birim doldurabilir (davranış doğru, PDF'te aynı ad tekrar eder).

## Temiz kurulum (23 Kas)
Yeni (boş) veri klasöründe sistem **tür/alt kategori olmadan** açılır: yalnızca ana kategoriler (Genel bağış, Kurban, Su kuyusu; modüllerin kendi açtığı Kalıcı Eser ve Sponsorluk). Fitre/Vacip/kuyu türlerini kurum kendi ekler (Kurum Yönetimi → Bağış Türleri). Sponsorluk türleri ilk sponsorlukta kendiliğinden açılır. Örnek türler yalnızca DEMO=1 ve testlerde (TUR_SEED=1) gelir.

## Aydınlatma bağlantısı (uygulandı)
- /aydinlatma.html: üstte 4-5 satır "Kısaca" özeti (KVKK > Metin sekmesinden düzenlenir, boşsa kurum bilgisinden otomatik), tam metin açılır bölümde.
- Kişiye özel link `?t=<24 hex>`: açılması "iletildi" kaydıdır (riza_tarih, kaynak "Bağlantı açıldı"); zorunlu onay kutusu yok, sadece isteğe bağlı iletişim izni kutusu.
- Gönderim: Bağış Al'da aydınlatma kutusu işaretliyse "SMS ile de gönder" (varsayılan açık); bağışçı profili KVKK kartında SMS/WhatsApp düğmeleri + gönderildi/açıldı durumu; KVKK sayfasında "gönderilmemiş" sayacı + toplu gönder.
- Token API yanıtlarında gizlenir (server.js send). Test: test.js "aydınlatma bağlantısı".

## Kontrast taraması + zil (28 Kas)
- 46 sayfa × açık/koyu tema otomatik WCAG taraması: kalan tek bulgu dekoratif lejant karesi. Düzeltilenler: .tag rengi, sert kodlu kırmızı/turuncu (var(--er)/var(--wa)), analiz başlıkları (renk artık kare işaret), koyu temada --er, açık temada --ok/--wa.
- Bildirim zili masaüstünde sağ altta sabit (eskiden sol altta kenar çubuğunu örtüyordu), telefonda sağ üstte.

## 1 Aralık: önizleme, profil bağlantısı, logo, video akışı
- ONY() (app.js): gönderim öncesi mesaj önizleme penceresi. Sponsor (belge, hatırlatma, bağlantı, toplu hatırlatma) ve KVKK aydınlatma SMS'inde kullanılıyor. Sunucu `onizle:1` ile göndermeden metni döner.
- Sponsor tablolarında bağışçı adı → profil (data-a=bprof).
- Kurum Bilgileri: "Logomda kurum adı yazıyor" → PDF başlığı, makbuz, aydınlatma sayfasında ad ikinci kez yazılmaz (kurumb.logo_ad).
- Organizasyon: "SMS göndermeden işaretle" (kesildi/açıldı/dağıtıldı) ve "SMS göndermeden gönderildi say" (video) → body sms:false. Kayıt ayrıntısında tek tek video yükleme (kdvid). Pay no ön eki: kurban KS-, kuyu KH-, videolu bağış VS- (eski kayıtlar KS- kalır; toplu eşleştirme üçünü de tanır).
- Kuyu: PDF listesi yok, tabela; kuyu için toplu eşleştirme yerine tek tek yükleme öneriliyor (toplu hâlâ çalışır).

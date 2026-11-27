# PAM Master: Gizlilik Politikası / Privacy Policy

Yayımcı / Publisher: YY Software Studio
Son güncelleme / Last updated: 2026-11-27
İletişim / Contact: 2y3dstudio@gmail.com

> Bu metin PAM'in koduna bakılarak yazıldı (2026-11-26). Programa internete bağlanan yeni bir özellik eklendiğinde
> güncellenmelidir (Store kuralı 10.5.1). Köşeli parantezli alanlar yayımlanmadan önce doldurulmalı.

---

## Türkçe

### Kısaca

PAM Master fotoğraflarınızı, videolarınızı, yüz verilerinizi ve kataloğunuzu **hiçbir sunucuya yüklemez**. YY Software
Studio'nun bir sunucusu yoktur ve PAM kullanım istatistiği (telemetri) göndermez. Aşağıda yazan durumlar dışında program
internete bağlanmaz.

### Bilgisayarınızda kalanlar

- Taradığınız klasörlerin listesi, dosya adları, boyutları, çekim tarihleri, kamera modeli, konum (GPS) bilgisi ve
  dosyaların içerik özetleri (kopya bulmak için).
- Yüz bulma ve kişi gruplama sonuçları, kişilere verdiğiniz isimler.
- Ayarlarınız ve geri alma kayıtları.

Bunlar Windows'un bu program için ayırdığı klasörde, yalnızca sizin bilgisayarınızda saklanır. Programı kaldırdığınızda
silinirler. Fotoğraflarınızın kendisi yerinde kalır; PAM onları yalnızca siz bir işlem başlattığınızda taşır, kopyalar
ya da Geri Dönüşüm Kutusu'na gönderir.

### İnternete bağlandığı durumlar

1. **Yapay zekâ modellerinin indirilmesi.** Yüz, nesne ve tür tanıma özelliklerini ilk kullandığınızda modeller
   GitHub, Hugging Face ve OpenVINO (Intel) sunucularından indirilir. Bu sırada yalnızca model dosyası istenir;
   fotoğraflarınızdan hiçbir bilgi gönderilmez. Bu sunucular, her web isteğinde olduğu gibi IP adresinizi görür.
2. **Yer adları (OpenStreetMap Nominatim), yalnızca siz açarsanız.** Bu özellik başlangıçta kapalıdır. Ayarlar →
   Gizlilik → "Yer adlarını internetten bul" seçeneğini açarsanız, taramaların sonunda ve konum ekranı açıldığında Türkiye dışında çekilmiş ve konum bilgisi taşıyan
   fotoğrafların koordinatları, yer adını (şehir, ülke) bulmak için OpenStreetMap Vakfı'nın Nominatim hizmetine
   gönderilir. Haritada bir yer aradığınızda yazdığınız arama metni de aynı hizmete gider. Fotoğrafın kendisi
   gönderilmez. Türkiye içindeki konumlar internete çıkmadan, program içindeki listeyle bulunur.
   Nominatim'in gizlilik politikası: https://osmfoundation.org/wiki/Privacy_Policy
3. **Harita görüntüleri (Esri).** Harita ekranını açtığınızda harita görüntüleri Esri ArcGIS sunucularından yüklenir; bu
   sunucular hangi bölgenin harita parçalarının istendiğini görür. Harita kütüphanesi (Leaflet) programın içindedir;
   yalnızca yüklenemezse unpkg.com'dan istenir.
4. **İsteğe bağlı oturum açma (Google veya GitHub).** Oturum açmak zorunlu değildir. Google ya da GitHub ile oturum
   açmayı seçerseniz bu hizmetlerden adınız, e-posta adresiniz ve profil resminiz alınır. Bunlar yalnızca bilgisayarınızda,
   oturum anahtarları Windows'un şifreleme koruması (DPAPI) ile saklanır. Oturumu kapattığınızda silinir.
5. **Tıkladığınız bağlantılar.** "Google Haritalar'da aç" gibi bir bağlantıya tıklarsanız tarayıcınız açılır ve
   koordinatlar o siteye gider. Bu yalnızca siz tıkladığınızda olur.

Microsoft Store sürümünde deneme süresinin ve satın almanın durumu Windows'un Microsoft Store bileşenine sorulur; bu
bilgi Microsoft'tan gelir ve Microsoft'un gizlilik bildirimine tabidir (https://privacy.microsoft.com). Güncellemeleri de
Microsoft Store yapar; PAM kendi güncelleme denetimini yapmaz. Store dışındaki sürümde Pro lisans anahtarı internete
bağlanmadan, bilgisayarınızda doğrulanır.

### Paylaşım

YY Software Studio bilgilerinizi toplamaz, satmaz ve kimseyle paylaşmaz. Yukarıdaki hizmetlere giden bilgiler
yalnızca o hizmetin işi için gider ve o hizmetin kendi gizlilik politikasına tabidir.

### Sizin kontrolünüz

- Oturum açmadan kullanabilirsiniz; açtıysanız profil ekranından oturumu kapatabilirsiniz.
- Harita ekranını açmazsanız 3. maddedeki bağlantı yapılmaz.
- 2. maddedeki yer adı aramasını Ayarlar → Gizlilik'ten istediğiniz zaman kapatabilirsiniz; kapalıyken koordinatlar
  bilgisayarınızdan çıkmaz.
- Kataloğu Ayarlar'dan sıfırlayabilir ya da programı kaldırarak tüm PAM verisini silebilirsiniz.

### Çocuklar

PAM çocuklardan bilerek bilgi toplamaz; zaten hiçbir kişisel bilgiyi kendine göndermez.

### Değişiklikler

Bu politika değişirse bu sayfa güncellenir ve "Son güncelleme" tarihi değişir.

---

## English

### In short

PAM Master **never uploads** your photos, videos, face data or catalog to any server. YY Software Studio has no server,
and PAM sends no usage statistics (telemetry). Apart from the cases listed below, the app does not connect to the
internet.

### What stays on your PC

- The list of folders you scan, file names, sizes, capture dates, camera model, location (GPS) data and content
  fingerprints of the files (to find duplicates).
- Face detection and people grouping results, and the names you give people.
- Your settings and undo records.

These are kept only on your PC, in the folder Windows sets aside for this app, and they are deleted when you uninstall
it. Your photos themselves stay where they are; PAM moves, copies or sends them to the Recycle Bin only when you start
such an action.

### When the app connects to the internet

1. **Downloading the AI models.** The first time you use face, object or photo-kind recognition, the models are
   downloaded from GitHub, Hugging Face and OpenVINO (Intel) servers. Only the model file is requested; nothing about
   your photos is sent. As with any web request, these servers see your IP address.
2. **Place names (OpenStreetMap Nominatim), only if you turn it on.** This is off by default. If you turn on
   Settings → Privacy → "Look up place names online", then at the end of scans and when the location screen opens, the coordinates of photos taken outside Turkey
   that carry a location are sent to the OpenStreetMap Foundation's Nominatim service to look up the place name (city,
   country). When you search for a place on the map, the text you type goes to the same service. The photo itself is
   not sent. Locations inside Turkey are resolved with a list built into the app, without going online.
   Nominatim's privacy policy: https://osmfoundation.org/wiki/Privacy_Policy
3. **Map images (Esri).** When you open the map, the map images are loaded from Esri ArcGIS servers, which see which
   area's map tiles are requested. The map library (Leaflet) ships with the app and is requested from unpkg.com only if
   it fails to load.
4. **Optional sign-in (Google or GitHub).** Signing in is not required. If you choose to sign in with Google or GitHub,
   your name, email address and profile picture are received from that service. They are kept only on your PC, with the
   sign-in tokens protected by Windows encryption (DPAPI), and removed when you sign out.
5. **Links you click.** If you click a link such as "Open in Google Maps", your browser opens and the coordinates go to
   that site. This happens only when you click.

In the Microsoft Store version, the state of the trial and of the purchase is asked from Windows' Microsoft Store
component; that information comes from Microsoft and is subject to the Microsoft Privacy Statement
(https://privacy.microsoft.com). Updates are also handled by the Microsoft Store; PAM does not run its own update check.
Outside the Store, the Pro licence key is checked on your PC, without going online.

### Sharing

YY Software Studio does not collect, sell or share your information. What goes to the services above goes there only
for that service's purpose and is subject to that service's own privacy policy.

### Your controls

- You can use the app without signing in; if you signed in, you can sign out on the profile screen.
- If you do not open the map, the connection in item 3 is not made.
- You can turn the place-name lookup of item 2 off at any time in Settings → Privacy; while it is off, coordinates
  never leave your PC.
- You can reset the catalog in Settings, or remove all PAM data by uninstalling the app.

### Children

PAM does not knowingly collect information from children; it sends no personal information to its publisher at all.

### Changes

If this policy changes, this page is updated and the "Last updated" date changes.

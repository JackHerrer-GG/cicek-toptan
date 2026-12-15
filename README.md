# Çiçek Toptan

Çiçek toptancıları için müşteri, veresiye, satış, tahsilat, stok ve tedarikçi takip uygulaması.
Telefona kurulabilir, internet yokken de kayıt alır.

- Veriler Firebase (Firestore) üzerinde tutulur. `config.js` içindeki bilgiler gizli değildir; erişimi `firestore.rules` belirler.
- Roller: patron (her şey), satış elemanı ve şoför (satış, tahsilat, teslimat, müşteri ekleme; silme ve fiyat değiştirme yok).
- Ürün sorumlusu: ürün ve tedarikçi ekleyip düzenler, fiyat yazar, satış ve tahsilat yapar; kayıt silemez, geçmiş kayıtları değiştiremez, alım ve raporları görmez.
- `firestore.rules` dosyası Firebase konsolunda Firestore → Kurallar bölümüne yapıştırılır.

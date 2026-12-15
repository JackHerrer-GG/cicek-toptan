# Çiçek Toptan

Çiçek toptancıları için müşteri, veresiye, satış, tahsilat, stok ve tedarikçi takip uygulaması.
Telefona kurulabilir, internet yokken de kayıt alır.

- Veriler Firebase (Firestore) üzerinde tutulur. `config.js` içindeki bilgiler gizli değildir; erişimi `firestore.rules` belirler.
- Roller: admin (her şey), satış elemanı ve şoför (satış, tahsilat, teslimat, müşteri ekleme; silme ve fiyat değiştirme yok).
- Ürün sorumlusu: ürün ve tedarikçi ekleyip düzenler, fiyat yazar, alım girer, tedarikçi borçlarını görür, satış ve tahsilat yapar; tedarikçiye ödeme giremez, kayıt silemez, geçmiş kayıtları değiştiremez, raporları görmez.
- `firestore.rules` dosyası Firebase konsolunda Firestore → Kurallar bölümüne yapıştırılır.

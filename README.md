# Çiçek Toptan

Çiçek toptancıları için müşteri, veresiye, satış, tahsilat, stok ve tedarikçi takip uygulaması.
Telefona kurulabilir, internet yokken de kayıt alır.

- Veriler Firebase (Firestore) üzerinde tutulur. `config.js` içindeki bilgiler gizli değildir; erişimi `firestore.rules` belirler.
- Roller: admin ve ekip (ürün sorumlusu, satış elemanı, şoför). Ekip admin'in gördüğü her şeyi görür ve kullanır: satış, tahsilat, alım, tedarikçiye ödeme, ürün, fiyat, stok, raporlar.
- Sadece admin: kişi ekleme, görev ve giriş izni değiştirme, kayıt silme, girilmiş kaydı değiştirme, devir borcunu sonradan değiştirme.
- Ekip girilmiş bir kayıt için düzeltme ya da silme talebi gönderir; admin "Talepler" bölümünden onaylar ya da reddeder.
- İşlem geçmişi: her işlem kim, ne zaman, ne yaptı diye yazılır. Kimse silemez ya da değiştiremez; sadece admin okur.
- `firestore.rules` dosyası Firebase konsolunda Firestore → Kurallar bölümüne yapıştırılır.

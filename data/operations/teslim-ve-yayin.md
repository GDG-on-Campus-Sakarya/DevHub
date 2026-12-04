# Teslim Ve Yayin Plani

## Incelemeye Verilecekler

Güncel main, PR #4 ile birleşen Phase 1 veri altyapısını ve ortak Firebase yapılandırmasını içerir. Phase 2 incelemesi atanmış branch'in main'e göre farkı üzerinden yapılır. Veri sözleşmesi, ADR, Rules, sorgu/indeks etkisi ve test kanıtı birlikte değerlendirilir.

Üretim model ve servisleri lib/ içinde kalır. Rules'ın tek kaynağı data/firestore/firestore.rules dosyasıdır. Kök FlutterFire nesnesi ve ortak Firebase ayarları korunur.

## Kabul Olcutleri

1. normal npm run verify PASS; atlanan/başarısız test yok; kaynak hash'i sabit.
2. Salt okunur Firebase incelemesi doğru proje, SDK, veritabanı ve indeks durumunu doğrular.
3. Rules değişikliği PR'da yetkili incelemesinden geçmiş olmalıdır. CLI erişimi veya yerel test başarıları inceleme onayı değildir.
4. Gerçek kullanıcı açılışının kurumsal kişisel veri kararları, destek/saklama/geri dönüş sorumluları tamamlanır. UI akışı diğer ekiplerle ayrıca doğrulanır.

## Onaydan Sonraki Yetkili Uygulama

Önce son uzak indeks/alan/Rules ve veri envanteri tekrar alınır. Yeni belge varsa dönüşüm/backup kararı değerlendirilir. Güncel yayınlanan Rules kaynağı ve release kimliği geri dönüş kaydına alınır. Onay kaydı ve hedef kimliği görünür tutularak yalnız yetkili kişi uygulama kökünde şu hedefli komutu kullanabilir:

```bash
npx --yes --package=firebase-tools@15.34.1 firebase deploy --only "firestore:rules,firestore:indexes" --project devhub-34108
```

Bu komut bu teslim hazırlanırken **çalıştırılmadı**. --force veya genel firebase deploy kullanılmaz. Hosting/Auth/IAM değişiklikleri bu veri yayınına dahil edilmez. CI deploy veya secret içermez.

Yayın sonrası doğru Rules release/hash ve indeks durumu tekrar okunur; yetkili test ortamı/hesaplarıyla gerçek uygulama erişimi sınanır. Denetim sorgusunun IAM üzerinden geçmesi bu istemci testi yerine konulmaz. Deneme hesapları/verileri plansız gerçek kullanıcı veritabanına eklenmez.

## Geri Donus

Yayın yetkilisi geri dönüş için yayın öncesinde doğrulanan Rules release kimliğini ve kaynak hash'ini kullanır. 4 Aralık 2026 denetiminde yayındaki Rules Phase 1 kaynağıyla eşleşti. Geri dönüşten önce Phase 2 alanları yazılmış belgelerin önceki kurallarla yazma uyumu değerlendirilir. Veri dönüşümü, indeks değişikliği ve restore ayrı işletim kararları gerektirir.

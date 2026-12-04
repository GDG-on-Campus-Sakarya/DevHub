# Veri Mimarisi Girisi

Aktif paket ve sözleşme sürümleri [Ana Giris](../../README.md) belgesindedir. Phase 2 proje alanları ve kontenjan kararı [ADR-212](phase2-proje-karari.md) içinde.

```text
Uygulama ekranlari
  -> lib/services/FirestoreService ve ProjectService
  -> lib/models/AppUser, Project, ProjectApplication codec'leri
  -> Firebase Auth kimligi + Firestore istemci SDK
  -> data/firestore/firestore.rules
  -> users / projects / applications
```

Rules uygulama servisinden bağımsız zorlayıcı sınırdır. Bir düğmeyi gizlemek yetkilendirme değildir. Admin/IAM erişimi Rules'ı aşar; bu nedenle bu paket Admin hesabı veya uzak veri işletim yetkisi dağıtmaz.

## Fiziksel Yerlesim

| Konum | Sorumluluk |
|---|---|
| contracts/ | Alanlar, JSON Schema codec sözleşmesi ve servis yazma farkları |
| firestore/ | Tek Rules kaynağı, CLI indeks manifesti, gerçek sorgu envanteri |
| fixtures/ | Gerçek Dart toMap testinden üretilen sentetik haritalar |
| tests/unit/ | Sözleşme doğrulayıcısının olumlu/olumsuz senaryoları |
| tests/emulator/ | Gerçek yerel Firestore Rules ve atomik yazma testleri |
| tests/flutter/ | Mevcut Dart modellerinin codec testleri; model kopyası içermez |
| validation/ | Kaynak commit/hash kaydı, sorgu ve paket uyumu denetimi |
| tools/ | Test koşucuları ve makine okunur kanıt üretimi |
| operations/ | Uzak hedefe geçiş ve işletim sınırları |
| migrations/ | Mevcut veriye geçişin koşulları; otomatik migration yok |
| privacy/ | Kişisel veri kontrolleri ve açık kararlar |
| docs/architecture/ | Yalnız mimari giriş ve ADR |
| docs/governance/ | Bağlayıcı katkı ve teslim kuralları |
| docs/operations/ | Geliştirici rehberi |

Model veya servis üretim kopyaları `data/` altında tutulmaz. `reports/`, node_modules ve ham tasarım çıktıları Git dışıdır. Kök `firebase.json`, FlutterFire nesnesini korur ve data/firestore kaynaklarına işaret eder. `data/firebase.json` yalnız loopback/demo Emulator koşumudur; ikinci bir Rules dosyası değildir.

## Uygulama Akisi

1. Auth katmanı kimliği sağlar. Misafir Auth hesabı proje okuyabilir; proje oluşturamaz, güncelleyemez, başvuramaz veya karar veremez.
2. Profil sahibi, users/UID belgesini okur ve merge ile kaydeder. Eksik profil proje oluşturmayı engelleyen yeni bir şart değildir.
3. ProjectService açık projeleri veya sahibin projelerini eşitlik sorgusuyla dinler. Sıralama mevcut kodda istemcidedir.
4. Proje oluşturulurken ownerId Auth UID, ilk memberIds yalnız sahibin UID'sidir. Servis zamanları serverTimestamp ile ekler.
5. Başvuru sabit `projectId_applicantId` belgesine transaction ile oluşturulur. Rules canlı projeyi, sahipliği, üyeliği ve açıklık durumunu yeniden kontrol eder.
6. Başvuran kendi başvurusunu; proje sahibi gelen başvuruları UID filtresiyle dinler. Serbest başvuru listeleme reddedilir.
7. Sahip pending başvuruyu rejected yapabilir. Accepted için aynı batch içinde yalnız ilgili başvuran, mevcut üye listesinin sonuna eklenir. Her iki belge karşılıklı `getAfter` kontrolünden geçer.
8. Terminal karar değiştirilemez. Yeniden başvuru, üye çıkarma, proje silme ve sahip devri için bu sürümde istemci izni yoktur.

Kararlar ve eski sürümden farklar [ADR sicilindedir](mimari-kararlar.md). Arşivdeki 1.1.0 ürün önerileri, mevcut MVP'nin onaylanmış özellikleri olarak gösterilmez.

## Gercek Hedef Ve Entegrasyon

Phase 1 veri altyapısı PR #4 ile main'e birleşti. Güncel verify, lib/ altındaki gerçek servisleri Chrome ve Auth/Firestore Emulator ile sınar. Phase 2 değişiklikleri ayrı PR incelemesi ve yetkili yayın onayı gerektirir. [7 Kasım 2026 Firebase Denetimi](../operations/firebase-denetimi.md) tarihli referans olarak korunur.

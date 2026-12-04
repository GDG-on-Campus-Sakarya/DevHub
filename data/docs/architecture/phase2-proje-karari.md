# ADR-212 Phase 2 Proje Sozlesmesi Ve Silme

Veri sözleşmesi 2.1.0, veri paketi 2.2.0. Başlangıç main a9019ddfd19d61b01d2a44bb63e911692a42d822. Proje modülü referansı [PR #6](https://github.com/GDG-on-Campus-Sakarya/DevHub/pull/6) başı d56687da7a7a1bd5da34ae9127c289c41d52c9b1.

## Proje Alanlari

category isteğe bağlı string, capacity isteğe bağlı pozitif tam sayıdır. Proje sahibi iki alanı da ekleyebilir, değiştirebilir veya kaldırabilir. Bulgulara göre bir katalog veya varsayılan kontenjan gerekmiyor. capacity içindeki sınır sahibin dahil olduğu memberIds listesine uygulanır. Rules hem proje düzenlemesini hem kabul batch'inin nihai üye listesini aynı sınırla doğrular. Böylece iki gerçek kabul son koltuğu paylaşamaz. Sınırsız proje eski belge biçimiyle çalışır.

open, closed ve completed saklanabilir. full arayüzde hesaplanır. closed/completed ve dolu projeler yeni başvuru almaz. Bekleyen başvurunun mevcut karar yetkisi korunur. Ret üyelik yazmaz. Kabul için boş yer ve atomik üyelik şartı sürer.

## Silme Karari

Proje ve başvuru için istemci delete kapalı kalır. PR #6 önce projectId ve ownerId ile başvuruları listeliyor ve dönen belgeleri proje ile aynı batch'e koyuyor. Batch içindeki yazmaların atomikliği, sorgunun tüm bağımlıları kapsadığını kanıtlamaz. Listeleme ile commit arasında yeni başvuru oluşabilir. Rules bilinen belge yollarını denetleyebilir, koleksiyonun tamamını tarayıp ilişki kalmadığını doğrulayamaz.

**Öneri:** Silme yerine ayrı bir arşivleme davranışı ekipçe onaylanırsa yeni başvurular kapatılır, proje referansı korunur ve görünürlük ile bekleyen başvurular için ürün politikası tanımlanır. Kalıcı silme zorunluysa yetkili backend önce projeyi yazmaya kapatır, bağlı kayıtları sayfalı ve tekrar çalıştırılabilir biçimde işler, kalan bağımlıları doğrular ve projeyi en son kaldırır. Silme ve veri imha kararları ayrı değerlendirilir. Bu kararın gerektirdiği ekran ve servis değişikliği ekip koordinasyonu bekler.

## Sorgu Ve Indeks

Q05, PR #6'daki uygulama başvurularını bulma sorgusudur. applications koleksiyonunda projectId ve ownerId eşitliklerinden oluşur. Sunucu sıralaması yoktur. [Firestore indeks birleştirmesi](https://firebase.google.com/docs/firestore/query-data/index-overview#use_index_merging) bu sorguyu varsayılan alan indeksleriyle karşılayabilir. 4 Aralık 2026 salt okunur denetiminde varsayılan indeksler etkin görüldü. Bu nedenle özel indeks eklenmedi. Emulator testi sorgu iznini doğrular. Q05 ortak hedefte çalıştırılmadı.

Başvuruların saklanması, koleksiyon adları ve profil görünürlüğü mevcut sözleşmeye göre sürer. Üretim modelleri ve servisler uygulamanın lib alanındadır.

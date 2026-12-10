# Indeks Ve Sorgu Uyumu

Esas manifest [firestore.indexes.json](firestore.indexes.json), dört gerçek çağrı [sorgu-envanteri.json](sorgu-envanteri.json). 7 Kasım 2026 gerçek hedef kontrolü [Hedef Kaydi](../validation/firebase-hedefi.json) içindedir.

| Sorgu | Sunucu filtresi | Siralama | Gercek hedef |
|---|---|---|---|
| streamOpenProjects | projects.status == open | istemcide createdAt | aggregate HTTP 200, count 0 |
| streamMyProjects | projects.ownerId == UID | istemcide createdAt | sentetik eşleşmeyen UID ile HTTP 200, count 0 |
| streamMyApplications | applications.applicantId == UID | istemcide createdAt | sentetik eşleşmeyen UID ile HTTP 200, count 0 |
| streamIncomingApplications | applications.ownerId == UID | istemcide createdAt | sentetik eşleşmeyen UID ile HTTP 200, count 0 |

Incoming projectId süzmesi ve createdAt sıralaması istemcidedir. 4 Aralık 2026 salt okunur denetiminde Q01–Q04 count sorguları HTTP 200 döndü. Özel composite indeks veya uygulama alanı muafiyeti görülmedi. Varsayılan tek alan ASCENDING/DESCENDING/CONTAINS indeksleri READY durumundaydı.

Q05, PR #6'daki silme hazırlığı için `applications` üzerinde `projectId == proje` ve `ownerId == UID` eşitliklerini kullanır. [Firestore indeks birleştirmesi](https://firebase.google.com/docs/firestore/query-data/index-overview#use_index_merging) bu şekli mevcut tek alan indeksleriyle karşılayabilir. Bu nedenle manifest değişmedi. Q05'in sorgu yetkisi Emulator'da doğrulandı. Q05 ortak hedefte çalıştırılmadı.

Gerçek sorgular OAuth IAM ile yalnız count olarak çalıştırıldı. İstemci Security Rules kabulü ve performans ayrı test kapsamıdır. İstemci yetki testleri Emulator'da çalışır.

Yeni where/orderBy/cursor/collectionGroup eklenirse servis, envanter, manifest ve test birlikte güncellenir. İstemci sıralaması mevcut davranıştır; büyük veri ölçek çözümü sayılmaz. Yayın onayından hemen önce uzak indeksler tekrar incelenir; boş manifest gerekçesiyle sonradan eklenmiş ekip indeksleri silinmez, --force kullanılmaz.

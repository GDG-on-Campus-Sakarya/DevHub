# Veri Alani Katki Talimatlari

1. Önce README.md, contracts/veri-sozlesmesi.md ve docs/governance/calisma-kurallari.md okunur.
2. Aktif katkı ve sözleşme sürümleri README.md içindedir. Kaynak kod, hedef tasarım, yerel kanıt ve canlı kabul ayrı raporlanır.
3. Ortak Firebase hedefi devhub-34108'dir. İnceleme onayı olmadan Rules/indeks/Hosting dağıtılmaz. CI deploy içermez.
4. Kök firebase.json içindeki FlutterFire yapılandırması korunur. Rules'ın tek kaynağı firestore/firestore.rules'tır; kökte ikinci firestore.rules oluşturulmaz.
5. Model ve servisler uygulama lib/ altında kalır. Test için geçici kaynak kopyaları yalnız Git dışındaki reports/ altında üretilebilir.
6. Değişiklik; model, servis, şema, Rules, sorgu, fixture ve testi birlikte ele alır. Yeni alan/izin/durum kararı ADR ve sürüm kaydı olmadan değiştirilemez.
7. Katkı branch/PR üzerinden incelenir; main'e doğrudan push yoktur. PR/push işlemi açık kullanıcı talimatı olmadan yapılmaz.
8. Belge adları Türkçe ASCII lower-kebab-case, başlıklar Türkçe ASCII; açıklamalar Türkçe karakterli yazılır. Dart adlandırması Effective Dart'a uyar.
9. Gerçek kişisel veri fixture, log, rapor ve AI girdisine konulmaz. Hesap anahtarı/token/servis hesabı dosyası Git'e eklenmez.
10. Pinned feature testi, entegre main testi yerine gösterilemez. Atlanan veya çalışmayan test başarılı sayılmaz.

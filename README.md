# 100 Practical Engineering Notes — Volume 2

**100 Uygulamalı Teknik Yazı — Cilt 2 (101–200)**

A second bilingual collection of concise, independent engineering articles, with a concrete design decision or verification method in each note.

Her yazıda uygulanabilir bir tasarım kararı veya doğrulama yöntemi sunan 100 bağımsız kısa teknik yazıdan oluşan ikinci Türkçe–İngilizce derleme.

[Volume 1 / Cilt 1 — Notes 001–100](https://github.com/muroo09/100-practical-engineering-notes)

## Contents / İçindekiler

- [01 · Yazılım mimarisi / Software architecture](#01---software-architecture)

- [02 · API ve entegrasyon tasarımı / API and integration design](#02---api-and-integration-design)

- [03 · Asenkron sistemler / Asynchronous systems](#03---asynchronous-systems)

- [04 · Veri tabanı mühendisliği / Database engineering](#04---database-engineering)

- [05 · Veri mühendisliği / Data engineering](#05---data-engineering)

- [06 · Uygulamalı yapay zekâ sistemleri / Applied AI systems](#06---applied-ai-systems)

- [07 · Geliştirici deneyimi / Developer experience](#07---developer-experience)

- [08 · Gözlemlenebilirlik ve olay yönetimi / Observability and incident response](#08---observability-and-incident-response)

- [09 · Ön yüz mühendisliği / Frontend engineering](#09---frontend-engineering)

- [10 · Ürün ve açık kaynak mühendisliği / Product and open-source engineering](#10---product-and-open-source-engineering)

## 01 - Software architecture

**Yazılım mimarisi**

### 101 - When to choose a modular monolith

**Modüler monolit ne zaman tercih edilmeli?**

**Türkçe.** Bir uygulamanın modüllerini iş alanlarına göre ayırmak, onları ayrı sunucularda çalıştırmayı zorunlu kılmaz. Tek dağıtım içinde net modül arayüzleri ve bağımlılık yönleri tanımlayın; ölçek veya ekip sınırları gerçekten ayrıştığında servis çıkarmayı değerlendirin.

**English.** Separating business domains does not require separate machines. Define explicit interfaces and dependency directions within one deployable application; extract services only when scaling or team boundaries genuinely justify it.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 102 - Inverting dependency direction

**Bağımlılık yönünü tersine çevirmek**

**Türkçe.** İş mantığının doğrudan veri tabanı sürücüsüne bağımlı olması, test ve teknoloji değişimini zorlaştırır. Çekirdekte küçük bir depo arayüzü tanımlayın ve gerçek sürücüyü adaptör olarak bağlayın. Aynı sözleşmenin bellek içi ve kalıcı depolama uygulamalarını test edin.

**English.** When business logic depends directly on a database driver, testing and technology changes become harder. Define a small repository interface in the core and connect the driver as an adapter. Test both in-memory and durable implementations against that contract.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 103 - Isolating failure domains

**Hata alanlarını izole etmek**

**Türkçe.** Bir özellikteki hata bütün uygulamanın çökmesine yol açıyorsa sınırlar zayıftır. Bağımsız işlevleri ayrı hata yönetimi ve kaynak bütçeleriyle çalıştırın. Bir modülü kontrollü olarak devre dışı bırakarak diğer temel akışların hâlâ çalıştığını doğrulayın.

**English.** If one feature failure collapses the entire application, isolation is weak. Give independent features their own error handling and resource budgets. Deliberately disable one module and verify critical unrelated workflows still operate.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 104 - Modeling workflows as state machines

**Durum makineleriyle iş akışı tasarlamak**

**Türkçe.** Bir dosya dönüştürme görevini bekliyor, çalışıyor, tamamlandı, başarısız ve iptal edildi durumlarıyla modelleyin. İzin verilen geçişleri açıkça tanımlayın; tamamlanmış bir görevin tekrar çalışıyor durumuna geçmesi gibi geçersiz geçişleri reddedin.

**English.** Model a conversion job with queued, running, completed, failed and cancelled states. Explicitly define permitted transitions and reject invalid ones, such as moving a completed job back into running.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 105 - Recording architectural decisions

**Mimari karar kayıtları**

**Türkçe.** Bir kütüphane ya da depolama yaklaşımı seçildiğinde yalnız sonucu değil, değerlendirilmiş alternatifleri ve gerekçeyi de kısa bir karar belgesine yazın. Altı ay sonra ekip aynı tartışmayı tekrarlamak yerine koşulların değişip değişmediğini inceleyebilir.

**English.** When choosing a library or storage approach, record the decision, considered alternatives and rationale in a short document. Months later the team can revisit changed assumptions rather than repeating the same debate.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 106 - Separating models across layers

**Katmanlar arası veri modelleri**

**Türkçe.** Veri tabanı tablosunu doğrudan kullanıcı arayüzüne taşımak, iç şemayı istemcilere bağlar. Depolama modeli, iş modeli ve dış yanıt modelini gerekli sınırlarla ayırın. Yeni bir iç alan eklendiğinde dış arayüzün kendiliğinden değişmediğini kontrol edin.

**English.** Exposing database rows directly binds clients to internal schema. Separate storage, domain and external response models at appropriate boundaries. Verify that adding an internal field does not automatically change the public interface.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 107 - Managing feature flag lifecycles

**Özellik bayraklarının yaşam döngüsü**

**Türkçe.** Özellik bayrağı yeni davranışı kontrollü açmayı kolaylaştırır ancak kalıcı olarak birikirse kod dallarını çoğaltır. Sahibin kim olduğunu, kapanma koşulunu ve hedef tarihi kaydedin. Yaygın kullanım doğrulandıktan sonra geçici bayrağı ve eski yolu kaldırın.

**English.** Feature flags enable controlled rollout but accumulate branches when retained indefinitely. Record ownership, removal criteria and target dates. Once broad adoption is verified, remove temporary flags and obsolete paths.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 108 - Separating read-only workflows

**Salt okunur iş akışları ayırmak**

**Türkçe.** Bir katalog görüntüleme işlevi, kayıt düzenleme yetkisine ihtiyaç duymamalıdır. Okuma yollarını yazma işlemlerinden ayırın ve her ikisinin gereksinimlerini bağımsız test edin. Böylece önbellek, izin ve kapasite kararları daha belirgin hale gelir.

**English.** Catalog browsing should not require edit permissions. Separate read paths from mutations and test their requirements independently. Caching, authorization and capacity decisions then become easier to reason about.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 109 - Extracting a portable application core

**Uygulamayı bağımlılıksız çekirdeğe taşımak**

**Türkçe.** Bir hesaplama modülünü belirli web çatısına bağlamak yerine standart veri girdileri ve çıktılarıyla tasarlayın. Aynı çekirdek CLI, tarayıcı veya testlerde kullanılabilir. Çekirdeği çalıştıran örneklerin ağ ve görsel bileşen olmadan tamamlandığını doğrulayın.

**English.** Design a computation module around standard inputs and outputs instead of binding it to a web framework. The same core can serve a CLI, browser or test. Verify sample calculations run without network or UI components.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 110 - Keeping dependency graphs acyclic

**Tek yönlü bağımlılık grafikleri**

**Türkçe.** İki modül birbirini doğrudan içe aktardığında başlangıç sırası ve test kurulumu karmaşıklaşabilir. Ortak sözleşmeyi ayrı bir modüle taşıyın ve bağımlılık yönünü tek taraflı hale getirin. Derleme aşamasında döngüleri tespit eden bir kontrol ekleyin.

**English.** Mutually importing modules can complicate initialization and testing. Extract shared contracts and make dependencies flow in one direction. Add a build-time check for import cycles.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 02 - API and integration design

**API ve entegrasyon tasarımı**

### 111 - Idempotency keys for write operations

**Idempotent işlem kimlikleri**

**Türkçe.** Bir ağ hatası yüzünden aynı oluşturma isteği iki kez gönderilebilir. İstemci işlem kimliği üretir, sunucu aynı kimlik için önceki sonucu döndürür. Eşzamanlı tekrarların da tek kayıt oluşturduğunu veri tabanı benzersizlik kuralıyla doğrulayın.

**English.** A network failure may cause the same create operation to be sent twice. Have the client provide an operation key and return the prior result for repeats. Test concurrent retries against a database uniqueness constraint.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 112 - Stable ordering for pagination

**Sayfalama için kararlı sıralama**

**Türkçe.** Kayıtlar değişirken yalnız offset kullanmak bazı öğelerin atlanmasına veya tekrar gösterilmesine neden olabilir. Kararlı sıralama anahtarı ve benzersiz bağlayıcı kullanın; büyük değişken listelerde cursor yaklaşımını değerlendirin. Sayfalar arasında yeni kayıt ekleyerek davranışı test edin.

**English.** Offset pagination can skip or repeat records as data changes. Use a stable ordering key and unique tie-breaker, and consider cursors for large changing datasets. Insert a record between page fetches to test the behavior.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 113 - Designing an API error contract

**API hata sözleşmesi**

**Türkçe.** İstemciye rastgele hata metinleri göndermek yerine makinece okunabilen hata kodu, kullanıcı mesajı ve isteğe ilişkin olay kimliği sunun. Geçersiz girdi ve geçici hizmet arızasını ayrı kodlayın. İç yığın izlerini dış yanıta eklemeyin.

**English.** Return machine-readable error codes, user-oriented messages and request correlation IDs rather than unpredictable strings. Distinguish invalid input from temporary service failure. Keep internal stack traces out of external responses.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 114 - Schema-driven integration testing

**Şemaya dayalı entegrasyon testi**

**Türkçe.** İki servis arasında veri biçimi değiştiğinde hatalar yalnız üretimde görünmemelidir. Beklenen istek ve yanıt alanlarını şemayla tanımlayın. Eski bir istemci örneğiyle yeni sunucunun uyumluluğunu ve bilinmeyen isteğe bağlı alanların tolere edilmesini test edin.

**English.** Schema drift between services should not first appear in production. Define expected request and response formats. Test an older client against the new server and verify compatibility with unknown optional fields where intended.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 115 - Budgeting timeouts across dependencies

**Zaman aşımı bütçelerini zincir boyunca dağıtmak**

**Türkçe.** Bir kullanıcı isteği beş bağlantılı servis çağrısı yapıyorsa her biri bağımsız uzun süre beklememelidir. Toplam zaman bütçesini alt işlemlere dağıtın ve süre dolunca yeni iş başlatmayın. Geciken bağımlılıkta kullanıcıya ne gösterileceğini önceden tasarlayın.

**English.** If a request calls five services, each should not wait indefinitely on its own. Allocate an overall time budget across dependencies and avoid starting work after expiry. Design the user-facing response to slow dependencies in advance.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 116 - Handling duplicate webhook delivery

**Webhook teslimatında tekrar yönetimi**

**Türkçe.** Webhook göndericileri başarısız veya belirsiz teslimatı yeniden deneyebilir. Olay kimliğini kaydedip işlenmiş olayın tekrar yan etki üretmesini engelleyin. İmza doğrulaması ile olay tekrar önlemeyi ayrı denetleyin; geçmiş olayların yeniden alınmasını test edin.

**English.** Webhook senders may retry failed or uncertain deliveries. Record event identifiers to prevent repeated side effects. Verify signatures and duplicate suppression separately, and test receiving a previously processed event.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 117 - Evolving APIs incrementally

**Kademeli API değişiklikleri**

**Türkçe.** Bir yanıt alanını değiştirmek için önce yeni alanı ekleyip eski istemcilerin davranışını gözlemleyin. Geçiş dönemini ve kaldırma tarihini belgeleyin. Yalnız alanın yeni sunucuda doğru çalışması değil, önceki istemcilerle uyumluluğu da doğrulanmalıdır.

**English.** Introduce new fields before removing established ones and observe old client behavior. Document the transition and retirement date. Verify compatibility with earlier clients, not merely correctness against the new server.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 118 - Using conditional HTTP requests

**HTTP koşullu istekleri**

**Türkçe.** Değişmeyen bir belgenin her istekte yeniden aktarılması bant genişliği tüketir. Uygun içerikler için ETag ve koşullu istek kullanın; istemci güncel içeriklerde 304 yanıtını değerlendirebilir. İçerik gerçekten değiştiğinde doğrulayıcının da değiştiğini test edin.

**English.** Retransmitting unchanged documents wastes bandwidth. Use ETags and conditional requests where suitable; a current representation may receive a 304 response. Test that the validator changes when the representation changes.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 119 - Merging integration data carefully

**Entegrasyonlarda körü körüne veri birleştirmemek**

**Türkçe.** İki kaynak aynı kullanıcı için farklı alan değerleri döndürebilir. Birleştirme kuralında hangi kaynağın hangi alan için yetkili olduğunu ve boş alanların davranışını belirleyin. Her çakışmayı son gelen veriyle örtmek yerine değişiklik geçmişini koruyun.

**English.** Two sources may disagree about the same record. Define which source governs each field and how missing values behave. Preserve meaningful change history rather than blindly overwriting every conflict with the latest arrival.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 120 - Maintaining API fixtures

**Sürüm bağımsız API deneme verisi**

**Türkçe.** Harici API üzerinde sürekli gerçek isteklerle test yapmak yavaş veya maliyetli olabilir. Hassas alanları ayıklanmış, sürümlenmiş örnek yanıtlar hazırlayın. Düzenli gerçek entegrasyon testleriyle örneklerin zamanla sözleşmeden uzaklaşıp uzaklaşmadığını kontrol edin.

**English.** Testing every change against a live external API may be slow or expensive. Maintain versioned fixtures stripped of sensitive values. Use periodic live integration tests to detect drift between fixtures and actual contracts.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 03 - Asynchronous systems

**Asenkron sistemler**

### 121 - Interpreting queue depth

**Kuyruk derinliğini yorumlamak**

**Türkçe.** Bir kuyruğun uzun olması tek başına sorun değildir; gelen iş hızı, işleme hızı ve en eski bekleyen görevin yaşı önemlidir. Bu üç ölçüyü birlikte izleyin. Kuyruk düşüyorsa geçici yoğunluk tolere edilebilir; görev yaşı sürekli büyüyorsa kapasiteyi inceleyin.

**English.** Queue length alone is insufficient. Track arrival rate, processing rate and oldest job age together. A draining queue may tolerate a temporary spike, whereas steadily aging jobs warrant capacity investigation.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 122 - Isolating poison jobs

**Zehirli görevleri ayrı işlemek**

**Türkçe.** Her seferinde başarısız olan bir görev bütün kuyruğu işgal etmemelidir. Yeniden deneme sınırı aşıldığında işi hata kuyruğuna taşıyın ve hata nedenini kaydedin. Düzeltilmiş görevlerin kontrollü olarak yeniden işlenebileceği güvenli bir yol oluşturun.

**English.** A repeatedly failing job should not monopolize the queue. Move it to a dead-letter queue after bounded retries and record the failure reason. Provide a controlled path for replaying corrected jobs.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 123 - Worker heartbeats and stale jobs

**İşçi süreçlerinin kalp atışı**

**Türkçe.** Bir işçi görevi alıp beklenmedik biçimde durabilir. İşlem sahipliği için süreli kira ve düzenli kalp atışı aşaması tasarlayın. Süre dolmuş görevleri yeniden atarken önceki işçinin geç gelen sonuçlarının yeni sonucu bozmasını önleyin.

**English.** A worker may claim a job and unexpectedly stop. Use expiring leases with periodic heartbeats. When reclaiming stale jobs, prevent a late result from the former worker from overwriting the replacement result.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 124 - Bounding worker concurrency

**Aynı anda işlenen görev sayısını sınırlamak**

**Türkçe.** İşçi sayısını sürekli artırmak işlemci ve bellek baskısıyla verimi düşürebilir. Önce görev başına maliyeti ölçüp eşzamanlılık sınırı koyun. Yük arttığında kuyruk gecikmesi, başarı oranı ve tepe belleği birlikte değişiyorsa gerçek darboğazı bulun.

**English.** Increasing worker count indefinitely can reduce throughput through contention. Measure cost per task and set a concurrency limit. Observe queue latency, success rate and peak memory together to identify the actual bottleneck.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 125 - Backpressure for busy pipelines

**Geri basınç tasarımı**

**Türkçe.** Üretici tüketiciden hızlıysa sınırsız kuyruk bellek sorununa dönüşebilir. Kapasiteye göre alımı yavaşlatın veya açık bir meşgul yanıtı gösterin. En yoğun girdide sistemin kaynak sınırını koruduğunu ve kabul edilen işleri kaybetmediğini test edin.

**English.** When producers outrun consumers, unbounded buffers can exhaust memory. Slow intake or return explicit busy responses according to capacity. Verify under peak traffic that resources remain bounded and accepted work is not lost.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 126 - Balancing priority and fairness

**Görev önceliklerinin adaleti**

**Türkçe.** Yalnız yüksek öncelikli işleri seçmek düşük öncelikli işleri sonsuza kadar bekletebilir. Yaşlandırma, ayrılmış kapasite veya dönemsel adil seçim kullanın. Yoğun yüksek öncelik trafiğinde normal görevlerin de ilerleyebildiğini ölçün.

**English.** Always choosing high-priority work can starve lower-priority jobs. Consider aging, reserved capacity or fair scheduling. Measure whether normal jobs progress during sustained high-priority traffic.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 127 - Checkpointing long-running workflows

**İş akışı kontrol noktaları**

**Türkçe.** Saatler süren bir veri işleminde kesinti sonrası baştan başlamak maliyetlidir. Aşamalar tamamlandığında doğrulanmış sonuç kimliği ve girdinin sürümünü kaydedin. Yeniden başlatmada değişmiş girdiler için eski ara sonuçların yanlışlıkla kullanılmadığını kontrol edin.

**English.** Restarting a multi-hour pipeline from zero is expensive. At each completed stage, record a verified result identifier and input version. On resume, ensure intermediate results are not reused for changed input.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 128 - Making batch results order-independent

**Parça sonuçları sıraya bağımlı kılmamak**

**Türkçe.** Bağımsız dosyalar paralel işlendiğinde sonuçlar farklı sırada dönebilir. Her sonucu girdi kimliğiyle ilişkilendirip toplamayı bu kimlik üzerinden yapın. Rastgele tamamlanma sıralarıyla aynı raporun üretildiğini test edin.

**English.** Parallel jobs can finish in arbitrary order. Associate each result with a stable input identifier and aggregate by that key. Test randomized completion orders to verify the same report is produced.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 129 - Handling cancellation side effects

**İptalin yan etkilerini yönetmek**

**Türkçe.** Kullanıcı iptal düğmesine bastığında arka planda bir yazma işlemi çoktan tamamlanmış olabilir. İptal edilebilir hesaplama ile tamamlanmış işlemi geri alma arasındaki farkı açıklayın. İşin hangi aşamada durduğunu güvenilir durum kaydıyla gösterin.

**English.** A write may already have completed when the user clicks cancel. Distinguish stopping computation from undoing an existing effect. Report the stage at which the job stopped using a reliable state record.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 130 - Separating events from current state

**Olay ile durum farkı**

**Türkçe.** Görev tamamlandı olayı geçmişte yaşanan bir olguyu, görev durumu ise güncel görünümü temsil eder. Olayları değişmez tutup güncel durum görünümünü onlardan türetmeyi değerlendirin. Tekrar teslim ve sırasız olaylar karşısında güncel durumun ilerlediğini doğrulayın.

**English.** A completion event is a past fact; job status is a current view. Consider immutable events with a derived state representation. Verify the state remains correct under duplicate and out-of-order events.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 04 - Database engineering

**Veri tabanı mühendisliği**

### 131 - Designing indexes from query plans

**Sorgu planına bakarak indeks tasarlamak**

**Türkçe.** Her sütuna indeks eklemek yazma maliyetini ve depolamayı artırabilir. Sık kullanılan sorgunun planını inceleyip filtre, sıralama ve veri dağılımına göre indeks seçin. Önce ve sonra süreyi gerçekçi örnek veride ölçün.

**English.** Adding indexes to every column can increase write and storage costs. Examine frequent query plans and select indexes based on filters, sorting and data distribution. Compare before-and-after performance on representative data.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 132 - Enforcing uniqueness in the database

**Benzersizliği uygulama dışında korumak**

**Türkçe.** Önce kayıt var mı diye sorgulayıp sonra ekleme yapmak eşzamanlı isteklerde yarış koşuluna açıktır. Benzersiz olması gereken alanı veri tabanı kısıtıyla tanımlayın. İki aynı kaydı eşzamanlı ekleyerek yalnız birinin başarılı olduğunu doğrulayın.

**English.** Checking for a row before inserting is vulnerable to concurrency races. Define required uniqueness as a database constraint. Test two simultaneous inserts and verify only one succeeds.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 133 - Defining transaction boundaries

**İşlem sınırı belirlemek**

**Türkçe.** Bir sipariş ve ilişkili kayıtları ayrı ayrı kaydetmek yarım kalmış durum oluşturabilir. Birlikte tamamlanması gereken değişiklikleri aynı işlem içine alın. Her adımda kontrollü hata üreterek kısmi değişiklik kalmadığını doğrulayın.

**English.** Saving an order and its dependent records separately can leave partial state. Group changes that must succeed together in one transaction. Inject a controlled failure at each step and verify no partial changes persist.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 134 - Expand-and-contract schema migrations

**Şema geçişinde genişlet ve daralt**

**Türkçe.** Kullanılan bir sütunu aniden yeniden adlandırmak çalışan eski sürümleri bozabilir. Önce yeni alanı ekleyin, veriyi taşıyın ve uyumlu uygulama sürümlerini dağıtın. Eski alanı yalnız geçiş tamamlanıp kullanımı durduğunda kaldırın.

**English.** Renaming a column immediately can break older running deployments. Add the new field, migrate data and deploy compatible application versions first. Remove the original only once migration is complete and use has ended.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 135 - Sizing database connection pools

**Veri tabanı bağlantı havuzu**

**Türkçe.** Her istek için yeni bağlantı açmak kaynak tüketimini artırır. Bağlantı havuzunu eşzamanlılık ve sunucunun kapasitesine göre boyutlandırın; bekleyen bağlantı isteklerini ölçün. Havuzu büyütmeden önce yavaş sorguların bağlantıları uzun süre tutup tutmadığını kontrol edin.

**English.** Opening a fresh connection for each request can waste resources. Size a pool against concurrency and database capacity, and measure waiting requests. Investigate slow queries holding connections before simply increasing pool size.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 136 - Distinguishing missing from empty values

**Boş değer ile eksik değer ayrımı**

**Türkçe.** Bir alanın null olması, boş dize olması veya hiç sağlanmaması farklı iş anlamları taşıyabilir. Şemada bu anlamları belirleyin ve güncelleme sözleşmesinde hangi durumun alanı sileceğini açıklayın. Üç durumun da ayrı testini yapın.

**English.** Null, an empty string and an omitted field may have different business meanings. Define them in the schema and clarify which update state clears a value. Test all three explicitly.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 137 - Recognizing N+1 query patterns

**N+1 sorgu problemini tanımak**

**Türkçe.** Bir listeyi aldıktan sonra her satırın ilişkili verisi için yeni sorgu çalıştırmak kayıt sayısıyla büyüyen maliyet yaratır. Sorgu sayısını ölçüp uygun toplu alma veya join yaklaşımını değerlendirin. 10 ve 100 satırlı örneklerde sorgu sayısı artışını karşılaştırın.

**English.** Fetching related records separately for every list item scales query cost with the result size. Measure query counts and consider appropriate batch fetching or joins. Compare behavior for 10 and 100 rows.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 138 - Modeling retention in data storage

**Saklama sürelerini veri modeline katmak**

**Türkçe.** Geçici kayıtların sonsuza kadar saklanması depolama maliyetini ve riskleri büyütür. Kayıt türü için ihtiyaç duyulan saklama süresini tanımlayın ve silme sürecini kontrollü çalıştırın. Süresi dolmuş ve hâlâ gerekli kayıtların doğru ayrıldığını test edin.

**English.** Keeping temporary records indefinitely increases cost and exposure. Define necessary retention periods by record type and implement controlled cleanup. Verify expired records and records still needed are correctly distinguished.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 139 - Choosing database batch sizes

**Toplu yazma işlemlerinde boyut seçmek**

**Türkçe.** Binlerce kaydı tek tek yazmak bağlantı maliyetini artırırken tek dev işlem uzun kilit süresi yaratabilir. Küçük gruplarla başlayıp verim ve kilit bekleme süresini ölçün. Hata durumunda hangi grubun tamamlandığını belirleyebilecek kayıt tutun.

**English.** Individual inserts add overhead, while one enormous transaction may hold locks for too long. Begin with moderate batches and measure throughput and lock waits. Record completed batches so failures can be diagnosed and resumed safely.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 140 - Understanding read-replica consistency

**Okuma replikasında tutarlılık beklentisi**

**Türkçe.** Bir yazmadan hemen sonra farklı bir okuma kopyasında eski değer görülebilir. Kullanıcı akışı güncel sonucu zorunlu kılıyorsa uygun okuma yolunu seçin. Gecikmeli kopya testleriyle hangi ekranların geçici eski veriyi tolere edebildiğini belirleyin.

**English.** A replica may return an older value immediately after a write. Choose an appropriate read path when the workflow requires current results. Use lagged-replica tests to identify screens that tolerate temporary staleness.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 05 - Data engineering

**Veri mühendisliği**

### 141 - Managing pipeline schema evolution

**Veri hattında şema evrimi**

**Türkçe.** Bir kaynak yeni alan eklediğinde veya tür değiştirdiğinde tüketici sessizce yanlış veri üretmemelidir. Şema sürümünü kaydedip uyumsuz girdileri ayrı raporlayın. Önceki ve yeni örnekleri birlikte çalıştırarak geçiş kurallarını doğrulayın.

**English.** A new field or type change must not silently corrupt a downstream dataset. Track schema versions and report incompatible inputs separately. Validate transition rules with old and new samples.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 142 - Quarantining invalid records

**Veri kalitesi için karantina alanı**

**Türkçe.** Geçersiz kayıtları doğrudan silmek hata araştırmasını zorlaştırır; geçerli verilerle karıştırmak ise sonuçları bozar. Ayrı kontrollü hata alanına neden koduyla taşıyın. Onarımdan sonra tekrar işlemenin aynı kaydı iki kez üretmediğini test edin.

**English.** Discarding invalid records impedes investigation, while merging them with good data corrupts results. Route them into a controlled quarantine with reason codes. Verify repaired records can be replayed without duplication.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 143 - Handling late-arriving data

**Akışta geç gelen veriler**

**Türkçe.** Olayın gerçekleştiği saat ile sisteme ulaştığı saat farklı olabilir. Raporun hangi zaman alanına göre hesaplandığını tanımlayın ve gecikmiş olayların önceki toplamları nasıl güncelleyeceğini belirleyin. Rastgele sırayla gelen örnekleri kullanarak toplamların doğruluğunu ölçün.

**English.** Event time and arrival time may differ. Specify which time field governs reports and how late events update prior totals. Test with shuffled arrival order to verify aggregate correctness.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 144 - Tracking data lineage

**Veri kökenini takip etmek**

**Türkçe.** Bir rapordaki sayıya hangi dosya, dönüşüm ve hesaplama sürümünün kaynak olduğunu bilmek hata incelemesini kolaylaştırır. Sonuçla birlikte kaynak kimliği ve işlem sürümünü kaydedin. Örnek bir değeri ham girdisine kadar izleyebildiğinizi doğrulayın.

**English.** Knowing the source file, transformation and version behind a reported number improves diagnosis. Record source identifiers and process versions with outputs. Verify that an example value can be traced back to its input.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 145 - Identifying duplicate data records

**Yinelenen veri kayıtlarını belirlemek**

**Türkçe.** İki satırın benzer görünmesi aynı varlığı temsil ettiklerini kesinleştirmez. Önce güvenilir iş anahtarlarını tanımlayın, belirsiz eşleşmeleri incelemeye ayırın. Otomatik birleştirme öncesi yanlış pozitif ve yanlış negatif örneklerini test edin.

**English.** Similar-looking rows do not necessarily represent the same entity. Define reliable business keys first and separate ambiguous matches for review. Test false-positive and false-negative cases before automating merges.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 146 - Processing data incrementally

**Artımlı veri işleme**

**Türkçe.** Her gün bütün veri kümesini yeniden hesaplamak gereksiz olabilir. Yeni veya değişmiş kayıtları güvenilir bir kontrol noktasıyla belirleyin. Geç kalan ve güncellenen eski kayıtların doğru işlenmesi için artımlı sonucu periyodik tam hesaplamayla karşılaştırın.

**English.** Rebuilding an entire dataset daily may be unnecessary. Identify new or changed records through a reliable checkpoint. Periodically compare incremental results with a full recomputation to catch late or updated historical records.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 147 - Choosing partition keys

**Veri bölümleme anahtarını seçmek**

**Türkçe.** Bütün veriyi tek büyük dosyada tutmak dar sorguları da tüm dosyayı okumaya zorlayabilir. Sık filtrelenen tarih veya kategori gibi alanları değerlendirin. Çok küçük bölümler oluşturmanın dosya yönetimi maliyetini de gerçekçi veri üzerinde ölçün.

**English.** One enormous file can force narrow queries to scan everything. Consider commonly filtered dimensions such as date or category. Measure the overhead of excessive tiny partitions as well as scanning costs.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 148 - Reconciling aggregate values

**Toplam değer doğrulama kontrolleri**

**Türkçe.** Bir dönüşüm sonrası satır sayısı aynı kalmış olsa bile sayısal toplamlar yanlış olabilir. Kritik miktarları kaynak ve hedefte karşılaştırın; beklenen yuvarlama veya filtre farklarını belgeleyin. Farkları yalnız toplamla değil kategori bazında da raporlayın.

**English.** Matching row counts do not ensure numerical totals remain correct. Reconcile critical amounts between source and target, and document expected rounding or filter differences. Report discrepancies by meaningful categories as well as globally.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 149 - Creating dataset manifests

**Veri dosyalarında oluşum manifestosu**

**Türkçe.** Bir veri kümesinin dosya listesini, boyutlarını, şema sürümünü ve bütünlük özetlerini tek manifestoda saklayın. Tüketici işlemeden önce beklenen dosyaların mevcut olduğunu denetleyebilir. Eksik veya değişmiş dosyayla başlatılan örnek işi reddedin.

**English.** Record file names, sizes, schema versions and integrity digests in one dataset manifest. Consumers can verify expected files before processing. Test rejecting a dataset with missing or modified files.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 150 - Sampling data representatively

**Veri örneklemesinde temsiliyet**

**Türkçe.** Yalnız ilk bin satırı incelemek zamana veya kategoriye göre sıralanmış verilerde yanıltıcı sonuç verir. Örnekleme yöntemini veri dağılımına göre tasarlayın ve nadir sınıfları bilinçli kapsayın. Örnek oranlarıyla tam veri oranlarını karşılaştırın.

**English.** Inspecting only the first thousand records can bias results in sorted datasets. Design sampling around distribution and deliberately include rare classes. Compare sample proportions with known full-dataset proportions.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 06 - Applied AI systems

**Uygulamalı yapay zekâ sistemleri**

### 151 - Choosing document chunk sizes for semantic search

**Anlamsal aramada parça boyutu**

**Türkçe.** Belgeyi çok kısa parçalara ayırmak bağlamı kaybettirebilir; çok uzun parçalar ilgisiz metni artırabilir. Soru seti üzerinde farklı parça boyutları ve örtüşme oranlarını deneyin. Doğru kaynağın ilk sonuçlarda bulunma başarısını ölçün.

**English.** Tiny chunks may lose context, while oversized chunks include irrelevant text. Compare several chunk sizes and overlaps on a question set. Measure how often the correct passage appears in top results.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 152 - Evaluating retrieval before generation

**RAG sisteminde kaynak seçimi**

**Türkçe.** Yanıt üreten modelin başarısızlığını yalnız modele bağlamadan önce arama aşamasını ölçün. Beklenen kaynak parçasının getirilen sonuçlarda bulunup bulunmadığını kontrol edin. Doğru belge bulunmuyorsa model istemini değiştirmek yerine indeksleme ve aramayı iyileştirin.

**English.** Before blaming the answer model, evaluate retrieval separately. Check whether expected evidence appears among retrieved results. If correct documents are missing, improve indexing and search before changing the generation prompt.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 153 - Combining lexical and vector search

**Vektör arama ve anahtar kelime aramasını birleştirmek**

**Türkçe.** Tam ürün kodu gibi sorgular kelime eşleşmesinden, doğal dil soruları anlamsal aramadan yararlanabilir. İki yöntemin sonuçlarını ortak sıralama stratejisiyle birleştirin. Tam eşleşme ve anlamdaş kelime testlerini ayrı raporlayın.

**English.** Exact product codes may favor lexical matching, while natural-language queries benefit from semantic retrieval. Combine results through a defined ranking method. Report exact-match and paraphrase performance separately.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 154 - Caching AI pipeline results carefully

**Yapay zekâ işlem hattında önbellek**

**Türkçe.** Aynı metin için tekrar oluşturulan özet maliyeti artırabilir. Önbellek anahtarına girdi içeriği, şablon sürümü ve model ayarlarını katın. Hassas çıktıları uygun saklama kurallarıyla ayırın; model veya görev değişince eski yanıtın kullanılmadığını test edin.

**English.** Repeated summaries of identical text can waste resources. Include input content, prompt version and model configuration in cache identity. Apply appropriate retention to sensitive outputs and verify model or task changes invalidate stale results.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 155 - Validating AI outputs in stages

**Model çıktısında aşamalı denetim**

**Türkçe.** Belge sınıflandırma ve veri çıkarma işlemini tek belirsiz çıktıda birleştirmek hatanın nerede oluştuğunu gizler. Her aşamaya açık girdi ve çıktı sözleşmesi verin. Ara sonuçları örnekler üzerinde ölçerek hangi adımın iyileştirmeye ihtiyaç duyduğunu belirleyin.

**English.** Combining classification and extraction into one opaque result hides where failures occur. Give each stage explicit input and output contracts. Evaluate intermediate results on examples to identify the step needing improvement.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 156 - Routing uncertain AI results to humans

**Yapay zekâda insan inceleme kuyruğu**

**Türkçe.** Otomasyonun bütün girdilerde aynı derecede güvenilir olduğunu varsaymayın. Belirsiz sınıflar ve doğrulama hataları için inceleme kuyruğu oluşturun. İnceleme sonuçlarından yeni değerlendirme örnekleri türetin; modelin beyan ettiği güveni tek başına doğruluk ölçütü saymayın.

**English.** Do not assume automation is equally reliable for every input. Route ambiguous classes and validation failures to human review. Turn review outcomes into new evaluation cases, and do not equate self-reported model confidence with accuracy.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 157 - Extracting document tables with context

**Belge tablolarını hücre bağlamıyla işlemek**

**Türkçe.** Bir tablodaki sayı başlık, birim ve satır etiketi olmadan yanlış yorumlanabilir. Çıkarılan değeri ilgili hücre koordinatı ve başlıklarla birlikte tutun. Çok satırlı başlık, boş hücre ve birleştirilmiş hücre örneklerini değerlendirin.

**English.** A table number can be misinterpreted without headers, units and row labels. Preserve cell coordinates with associated headers during extraction. Evaluate multi-row headings, blank cells and merged cell examples.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 158 - Sampling model outputs for quality audits

**Yapay zekâ görevlerinde örnekleme stratejisi**

**Türkçe.** Binlerce oluşturulmuş metni incelemek için yalnız rastgele örnek değil, uzunluk, dil ve karmaşıklığa göre gruplar kullanın. Nadir hata türlerini hedefleyen örnekleri ayrıca seçin. İnceleme oranları ile hata oranlarını ayrı kaydedin.

**English.** For thousands of generated texts, sample not only randomly but by length, language and complexity. Deliberately include examples likely to expose rare errors. Track audit coverage separately from observed failure rate.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 159 - Context-aware translation terminology

**Çeviri terimlerini bağlama göre kontrol etmek**

**Türkçe.** Aynı kelime farklı teknik bağlamlarda farklı anlam taşıyabilir. Sözlükte terime alan ve örnek kullanım ekleyin; yanlış bağlamda zorunlu değişim yapmayın. Ürün adı, komut ve birimlerin korunmasını örnek kataloglarda sınayın.

**English.** One word can carry different meanings across technical contexts. Attach domain and usage examples to glossary entries instead of enforcing replacements indiscriminately. Test preservation of product names, commands and units in representative catalogs.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 160 - Shadow-testing AI model changes

**Model değişikliklerini gölge test etmek**

**Türkçe.** Yeni bir modelin mevcut kullanıcılara doğrudan açılması yerine uygun anonim örnekleri mevcut ve aday sisteme paralel çalıştırın. Çıktı kalitesi, gecikme ve maliyeti aynı görevlerde karşılaştırın. Gölge sonuçlar kullanıcı işlemlerini otomatik etkilememelidir.

**English.** Instead of exposing a new model immediately, run suitable anonymized fixtures through both existing and candidate systems. Compare quality, latency and cost on identical tasks. Shadow results should not automatically affect user transactions.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 07 - Developer experience

**Geliştirici deneyimi**

### 161 - A one-command development setup

**Tek komutla geliştirme ortamı**

**Türkçe.** Bir projeye yeni katılan geliştiricinin onlarca elle ayar yapması hata olasılığını artırır. Gerekli sürümleri ve başlangıç işlemlerini tek belgelenmiş komutta toplayın. Temiz bir ortamda ilk çalıştırmanın başarılı olduğunu düzenli doğrulayın.

**English.** New contributors can make mistakes when setup requires dozens of manual steps. Capture required versions and initialization in one documented command. Regularly confirm the project starts in a clean environment.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 162 - Validating configuration schemas

**Yapılandırma şemasını doğrulamak**

**Türkçe.** Bir ortam değişkeni eksik olduğunda uygulamanın belirsiz hata vermesi yerine başlangıçta zorunlu ve isteğe bağlı ayarları doğrulayın. Hatalı değerleri isim ve beklenen türle bildirin; gizli değerleri ekrana yazmayın. Yanlış ve eksik yapılandırma senaryoları oluşturun.

**English.** Validate required and optional settings at startup rather than letting missing variables cause mysterious failures. Report field names and expected types without revealing secret values. Exercise malformed and incomplete configuration fixtures.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 163 - Making command-line help useful

**CLI yardım çıktısı**

**Türkçe.** Bir komut satırı aracının yardım ekranında yalnız seçenek isimleri değil, en kısa çalışan örnek ve çıkış kodları da bulunmalıdır. Varsayılanları açıkça gösterin. İlk kez aracı kullanan kişinin kaynak koduna bakmadan temel görevi tamamlayabildiğini deneyin.

**English.** Command-line help should include a minimal working example and exit code semantics, not only option names. State defaults clearly. Check whether a first-time user can complete the core task without reading source.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 164 - Designing machine-readable reports

**Makinece okunabilir raporlar**

**Türkçe.** İnsan için hazırlanmış renkli terminal metni başka bir otomasyon için sağlam veri değildir. JSON gibi yapılandırılmış çıktı modunu sürümlü bir sözleşmeyle sunun. Logları ayrı kanala yazın; başarı ve hata durumunda raporun ayrıştırılabilir olduğunu doğrulayın.

**English.** Colorized terminal output is not a robust integration format. Offer a structured mode such as JSON with a versioned contract. Put diagnostics on a separate stream and verify machine output parses in both success and failure cases.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 165 - Building useful dry-run modes

**Geliştirici araçlarında kuru çalıştırma**

**Türkçe.** Dosya silen veya yapılandırma değiştiren bir araç, önce hangi işlemleri yapacağını gösterebilmelidir. Kuru çalıştırma sırasında gerçek yazma veya silme yapmadığından emin olun. Ön izleme ile gerçek işlemin aynı seçim kurallarını kullandığını geçici dizinde test edin.

**English.** A tool changing files or configuration should preview intended actions. Ensure dry-run mode performs no actual writes or deletions. Test in a temporary directory that preview and execution share the same selection logic.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 166 - Preserving CLI compatibility

**Geriye uyumlu komut seçenekleri**

**Türkçe.** Kullanılan komutun seçenek adını aniden değiştirmek otomasyonları kırabilir. Yeni adla birlikte geçici eski takma adı destekleyin ve kaldırma planını belgeleyin. Önceki komut örneklerinin yeni sürümde beklenen sonuçları verdiğini test edin.

**English.** Abruptly renaming existing command options can break automation. Temporarily support an old alias with the new name and document its removal plan. Test prior command examples against the updated release.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 167 - Separating formatting from semantic review

**Kod biçimi ile anlamsal incelemeyi ayırmak**

**Türkçe.** Büyük bir biçimlendirme değişikliği içinde küçük davranış değişikliklerini incelemek zordur. Otomatik biçimlendirmeyi ayrı commit olarak yapıp sonraki değişiklikleri işlevsel odakta tutun. Böylece inceleyen kişi gerçek davranış farkına daha kolay odaklanabilir.

**English.** Small behavior changes are hard to review inside large formatting diffs. Apply automated formatting in a separate commit, then keep later changes focused on functionality. Reviewers can concentrate on substantive behavior.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 168 - Managing generated artifacts in development

**Otomatik üretilen dosyaları izlemek**

**Türkçe.** Üretilen dosyanın kaynağı değişip çıktısı güncellenmezse derleme tutarsız olabilir. Üretim komutunu ve hangi girdilere bağlı olduğunu belgeleyin. CI'da yeniden üretim sonrası fark oluşuyorsa geliştiricinin güncellemeyi unuttuğunu gösteren kontrol ekleyin.

**English.** Generated artifacts may become stale when their inputs change. Document the generator and dependencies. Add a CI check that reports a diff after regeneration when committed outputs are expected to stay current.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 169 - Validating library interfaces through sample projects

**Örnek proje ile kütüphane arayüzünü sınamak**

**Türkçe.** Kütüphanenin iç testlerinin geçmesi dış kullanıcıların kolay entegre olacağını garanti etmez. Minimal örnek proje yalnız yayımlanan arayüzü kullansın ve kurulum adımlarını tekrarlasın. Değişikliklerden sonra örneğin hâlâ derlendiğini doğrulayın.

**English.** Internal library tests do not guarantee integration is straightforward. Create a minimal sample consuming only public interfaces and following documented setup. Verify it still builds after changes.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 170 - Reducing bug reports to minimal reproductions

**Hata raporunu küçük yeniden üretimle iyileştirmek**

**Türkçe.** Karmaşık bir üretim hatasını araştırırken tüm sistemi kopyalamak yerine sorunu tetikleyen en küçük anonim girdiyi bulun. Gereksiz bağımlılıkları çıkardıkça hatanın devam ettiğini kontrol edin. Küçük örnek, paylaşımı ve düzeltme testini kolaylaştırır.

**English.** Rather than duplicating a complex production system, reduce the bug to the smallest anonymized triggering input. Remove unrelated dependencies while checking the failure persists. A minimal reproduction is easier to share and test.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 08 - Observability and incident response

**Gözlemlenebilirlik ve olay yönetimi**

### 171 - Correlating requests across components

**İstek kimliğiyle katmanları ilişkilendirmek**

**Türkçe.** Bir kullanıcı hatasının farklı bileşenlerdeki kayıtlarını ortak istek kimliği olmadan bulmak zordur. Kimliği sınırları geçerken kontrollü taşıyın ve her bileşenin gerekli olaylarında kullanın. Bir örnek isteği uçtan uca kayıtlarıyla izleyin.

**English.** Without correlation IDs, tracing a user error across components is difficult. Propagate a controlled request identifier and use it in relevant events. Trace one example request end to end through logs.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 172 - Interpreting latency percentiles

**Gecikmede yüzdelik dilimler**

**Türkçe.** Ortalama yanıt süresi iyi göründüğü halde küçük bir kullanıcı grubu çok uzun bekleyebilir. Medyan ile üst yüzdelik dilimleri aynı zaman aralığında izleyin. Örnek sayısı düşükse yüksek yüzdelik ölçülerinin kararsız olabileceğini belirtin.

**English.** A favorable average can hide severe delay for a subset of users. Track median and upper percentiles over the same window. Flag low sample counts, where high-percentile measurements may be unstable.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 173 - Controlling metric label cardinality

**Ölçüm etiketlerinin kardinalitesi**

**Türkçe.** Her kullanıcı veya istek kimliğini metrik etiketi yapmak çok sayıda zaman serisi üretir. Metriklerde sınırlı kategori ve işlem türleri kullanıp ayrıntılı incelemeyi kontrollü günlük veya iz kayıtlarına bırakın. Etiket kombinasyonlarının büyümesini ölçün.

**English.** Using every user or request ID as a metric label generates huge numbers of time series. Prefer bounded categories and operation types for metrics; reserve details for controlled logs or traces. Monitor growth in unique label combinations.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 174 - Deriving service objectives from workflows

**Hizmet seviyesini kullanıcı akışından türetmek**

**Türkçe.** Sunucunun erişilebilir olması dönüşüm aracının başarılı sonuç ürettiğini göstermez. Kullanıcıya değer sağlayan tamamlanmış işlem oranını ve makul yanıt süresini ayrı ölçüler olarak tanımlayın. Hedefi değiştirmeden önce ölçümün kullanıcı davranışını temsil ettiğini doğrulayın.

**English.** Server availability does not establish that a conversion succeeds. Define completion rate and acceptable response time for the workflow that provides user value. Verify that measures represent user experience before changing objectives.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 175 - Reducing alert fatigue

**Alarm yorgunluğunu azaltmak**

**Türkçe.** Her kısa gecikme artışı için alarm vermek önemli olayların gözden kaçmasına yol açabilir. Kullanıcı etkisi, süre ve kapsamı birlikte değerlendiren eşikler kurun. Alarmın kime gittiğini ve alındığında uygulanabilir ilk kontrolü belgeleyin.

**English.** Alerting on every brief latency spike can hide important incidents. Build thresholds based on impact, duration and scope. Document who receives alerts and the first actionable check upon receipt.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 176 - Correlating releases with incidents

**Sürüm ve olay zamanlarını eşleştirmek**

**Türkçe.** Bir hata artışı yeni yayından sonra başladıysa ilişki araştırılmalıdır ancak zaman yakınlığı nedenselliği kanıtlamaz. Dağıtım kimliğini ölçümlerle ilişkilendirin ve değişen bileşenleri karşılaştırın. Eski sürümle kontrollü yeniden üretim yaparak hipotezi sınayın.

**English.** An error increase following a release warrants investigation, but timing alone does not prove causation. Correlate deployment IDs with measurements and compare changed components. Test hypotheses through controlled reproduction on the earlier version.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 177 - Scoping an incident before acting

**Kesintide önce kapsamı belirlemek**

**Türkçe.** Bir hizmet arızasında hemen geniş kapsamlı yeniden başlatma yapmak başka sorunlara yol açabilir. Önce etkilenen kullanıcı akışlarını, coğrafi kapsamı ve bağımlılıkları belirleyin. En az etkili, geri alınabilir müdahaleyi seçip etkisini gözlemleyin.

**English.** A broad restart during an outage can create collateral problems. First identify affected user workflows, scope and dependencies. Select the smallest reversible mitigation and observe its effect.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 178 - Conducting blameless incident reviews

**Olay sonrası suçlamasız inceleme**

**Türkçe.** Bir olay sonrasında yalnız tek kişinin hatasına odaklanmak sistemik nedenleri gizler. Zaman çizelgesini, kararların alındığı bilgiyi ve koruma katmanlarının neden işlemediğini kaydedin. Her öneri için somut sorumlu, hedef ve doğrulama ölçüsü belirleyin.

**English.** Blaming one person can obscure systemic causes. Record the timeline, information available when decisions were made, and failed safeguards. Assign concrete ownership, targets and verification measures to follow-up improvements.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 179 - Building capacity curves

**Kaynak kullanımında kapasite eğrileri**

**Türkçe.** Tek bir yük testi yalnız belirli noktayı gösterir. İstek yoğunluğunu kademeli artırıp işlem hacmi, gecikme, hata oranı ve kaynak tüketimini ölçün. Doygunluk noktasından önce güvenli çalışma aralığını belirleyin; üretimde kontrolsüz yük denemesi yapmayın.

**English.** One load test describes only one operating point. Increase traffic gradually in a controlled environment and measure throughput, latency, failures and resource use. Identify a safe operating range before saturation; avoid uncontrolled production load tests.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 180 - Standardizing timestamps in operational logs

**İşletim günlüklerinde zaman standardı**

**Türkçe.** Farklı sunucuların yerel saatleri olayları yanlış sırada gösterebilir. Günlükleri tutarlı zaman biçimi ve zaman dilimiyle kaydedin; saat eşitleme durumunu izleyin. Aynı olay kimliğinin farklı bileşenlerdeki zaman farklarını inceleyin.

**English.** Local time differences can make events appear out of order across machines. Record logs in a consistent time format and zone, and monitor clock synchronization. Inspect timing differences for the same correlated event.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 09 - Frontend engineering

**Ön yüz mühendisliği**

### 181 - Explicitly modeling form state

**Form durumunu açık modellemek**

**Türkçe.** Gönderiliyor, geçerli, değiştirildi ve başarısız gibi durumları tek bir boolean ile temsil etmek karmaşık davranış yaratır. Gerekli durumları seçip geçişleri anlaşılır kurallarla tanımlayın. Gönderim sırasında kullanıcı düzenlerse sonucun hangi girdiye ait olduğunu doğrulayın.

**English.** One boolean cannot cleanly represent submitting, valid, dirty and failed states. Define necessary states and understandable transitions. If the user edits while submitting, confirm the result is associated with its original input.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 182 - Splitting components by responsibility

**Bileşenleri gerçek sorumluluklarına göre ayırmak**

**Türkçe.** Bir ekranın tüm veri çekme, hesaplama ve sunum işlevini tek bileşende toplamak testleri zorlaştırabilir. Yeniden kullanılabilen hesaplama mantığını ayırın; görünüm bileşenlerini açık veri girişleriyle besleyin. Ayrı görünüm durumlarını bağımsız örneklerle sınayın.

**English.** Putting fetching, computation and rendering into one screen component complicates testing. Extract reusable computation and feed view components explicit data. Validate each visual state independently.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 183 - Avoiding duplicated derived state

**Türetilmiş durumu çoğaltmamak**

**Türkçe.** Sepet toplamı ürün listesi ve miktarlardan hesaplanabiliyorsa ayrıca değiştirilen bir toplam alanı tutarsızlık oluşturabilir. Tek kaynak veriden türetin ve pahalı hesapları gerektiğinde önbelleğe alın. Bir ürün güncellendiğinde tüm gösterimlerin aynı sonucu verdiğini test edin.

**English.** If a total is derived from items and quantities, independently storing it as mutable state risks inconsistency. Derive from one source and memoize expensive calculations when needed. Verify all displays update consistently after an item changes.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 184 - Ignoring stale network responses

**Geç gelen ağ yanıtları**

**Türkçe.** Kullanıcı arama alanına hızla farklı sorgular yazdığında önceki sorgu daha sonra tamamlanabilir. Her isteği ilgili sorgu sürümüyle ilişkilendirin ve artık geçerli olmayan sonucu göstermeyin. A ve B aramasının ters sırada tamamlandığı bir test ekleyin.

**English.** Rapidly changing search queries may finish in reverse order. Associate requests with query versions and suppress responses no longer current. Test a scenario where searches A and B complete in the opposite order.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 185 - Applying progressive enhancement

**Temel işlevin aşamalı geliştirilmesi**

**Türkçe.** Bir formun temel işlevi mümkünse standart HTML ile anlaşılır olsun; JavaScript daha zengin doğrulama veya geri bildirim ekleyebilir. Betik yüklenmediğinde nerelerin çalışacağını ve nerelerde açık hata gösterileceğini planlayın. Ağ bozulduğunda sayfayı test edin.

**English.** Where practical, make a form's base flow understandable through standard HTML, then enhance validation and feedback with JavaScript. Plan what remains functional without scripts and where explicit errors are needed. Test under disrupted asset loading.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 186 - Designing components for container sizes

**Bileşenlerin boyuta göre yerleşimi**

**Türkçe.** Bir kart dar sütunda kullanıldığında yalnız tüm ekran genişliğini ölçen medya kuralları yeterli olmayabilir. Bileşenin gerçek kullanılabilir alanına göre düzeni uyarlayın. Aynı bileşeni geniş içerik ve dar yan panel içinde görüntüleyerek taşma ve okunabilirliği değerlendirin.

**English.** Rules based only on viewport width may fail when a card lives in a narrow column. Adapt layout to the component's available space. Test the same component in a wide content area and narrow sidebar for overflow and readability.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 187 - Versioning persisted user preferences

**Kullanıcı tercihlerini sürümlemek**

**Türkçe.** Yeni arayüz ayarları eklendiğinde eski tarayıcı depolamasında önceki veri biçimi bulunabilir. Tercih şemasına sürüm ekleyin ve güvenli varsayılanlarla küçük geçişler gerçekleştirin. Eski, eksik ve bozuk ayar örneklerinde ekranın açılmayı sürdürdüğünü test edin.

**English.** Older browser storage can retain obsolete preference formats. Version the preference schema and implement small migrations with safe defaults. Verify the interface opens with old, incomplete and malformed settings.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 188 - Presenting large generated outputs

**Büyük çıktıların görüntülenmesi**

**Türkçe.** Bir JSON biçimlendirici megabaytlarca metni aynı anda vurgulamaya çalıştığında arayüz donabilir. Önizleme sınırı ve tam dosya indirme yolu sunun. Önizlemenin eksik olduğunu açıkça belirtin; çıktı dosyasının tamamını küçük görünümle karıştırmayın.

**English.** Highlighting megabytes of generated JSON can freeze a UI. Provide bounded previews alongside full downloads. Clearly disclose truncation and do not confuse the preview with the complete generated artifact.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 189 - Defining browser support deliberately

**Tarayıcı destek kararları**

**Türkçe.** Bir özellik tarayıcının yeteneklerine bağlıysa yalnız sürüm adına bakmak yerine ihtiyaç duyulan işlevi denetleyin. Destek yoksa sınırlamayı ve mümkünse alternatif yolu açıklayın. Desteklenen gerçek tarayıcıların ve yeteneği olmayan senaryonun testini yapın.

**English.** When a capability varies across browsers, detect the needed feature rather than relying entirely on browser names. Explain unsupported cases and any alternative path. Test both supported browsers and the absent-capability scenario.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 190 - Maintaining consistent design tokens

**Tasarım tokenlarıyla tutarlı yüzeyler**

**Türkçe.** Renk, aralık ve yazı boyutunu her bileşende ayrı tanımlamak zamanla tutarsızlık yaratabilir. Anlam tabanlı tokenlar oluşturup açık ve koyu temalara uygulayın. Sadece görsel benzerliği değil okunabilirlik ve durum farklarını da kontrol edin.

**English.** Defining colors, spacing and type scales independently in every component can create inconsistencies. Use semantic tokens across light and dark themes. Check readability and state distinctions as well as visual consistency.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

## 10 - Product and open-source engineering

**Ürün ve açık kaynak mühendisliği**

### 191 - Measuring time to first value

**Ürünün ilk değer anını ölçmek**

**Türkçe.** Bir aracın çok özellikli olması kullanıcının ilk sonucuna çabuk ulaşacağı anlamına gelmez. Yeni kullanıcının sayfaya gelişi ile geçerli çıktı alması arasındaki adımları inceleyin. Gereksiz kayıt, seçim ve tekrarları kaldırıp önce ve sonra akışı karşılaştırın.

**English.** Feature breadth does not guarantee users achieve an initial result quickly. Examine the steps from arrival to a valid output. Remove unnecessary registrations, choices and repetition, and compare the workflow before and after.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 192 - Prioritizing task success over feature counts

**Özellik sayısı yerine görev başarısı**

**Türkçe.** Yüzlerce araç içeren ürünler yalnız katalog büyüklüğüyle değerlendirilmemelidir. Yaygın kullanıcı görevlerini seçin ve doğru çıktı, anlaşılır hata, mobil kullanım gibi başarı koşullarını tanımlayın. Geliştirmeyi en sık başarısız olan görevlerin iyileştirilmesine yöneltin.

**English.** Products with hundreds of tools should not be judged only by catalog size. Select common tasks and define success through correct output, clear errors and mobile usability. Improve frequently failing tasks before adding features for count alone.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 193 - Maintaining a compatibility matrix

**Uyumluluk tablosunun güncelliği**

**Türkçe.** Bir araç hangi dosya formatlarını desteklediğini belirsiz anlatırsa kullanıcı gereksiz denemeler yapar. Okuma, yazma, kayıplı dönüşüm ve deneysel destek alanlarını ayrı gösterin. Her önemli sürümde tabloyu gerçek test sonuçlarıyla karşılaştırın.

**English.** Unclear format support forces users into unnecessary trial and error. Distinguish reading, writing, lossy conversion and experimental support. Reconcile the compatibility table with actual tests each significant release.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 194 - Documenting failure examples

**Belgelerde başarısız örnekleri göstermek**

**Türkçe.** Yalnız kusursuz girişle çalışan kullanım örneği aracı öğrenmek için yeterli değildir. Geçersiz dosya, eksik anahtar veya desteklenmeyen parametre ile beklenen hatayı gösterin. Kullanıcı hatayı nasıl düzeltebileceğini ve aracın hangi veriyi koruduğunu anlayabilmelidir.

**English.** A perfect-input example alone is insufficient documentation. Show expected failure for invalid files, missing keys or unsupported parameters. Users should understand how to recover and what data the tool preserves.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 195 - Creating approachable contributor tasks

**Katkı kabulünde küçük görevler**

**Türkçe.** Yeni katılımcı için tüm mimariyi öğrenmeden tamamlanabilecek küçük, sınırları açık görevler belirleyin. Beklenen davranış, test komutu ve ilgili dosyaları açıklayın. Katkıyı sırf küçük olduğu için değersiz görmeyin; net geri bildirimle sürdürülebilir katılım oluşturun.

**English.** Identify small, well-scoped tasks that newcomers can finish without mastering the whole architecture. Explain expected behavior, test commands and relevant files. Treat modest contributions respectfully and offer clear feedback.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 196 - Communicating roadmap uncertainty

**Geliştirme yol haritasında kesinlik seviyeleri**

**Türkçe.** Bir yol haritasındaki her fikir kesin teslim sözü değildir. Planlanan, araştırılan ve tamamlanan işleri ayırın; bağımlılık ve riskleri belirtin. Kullanıcıları yanıltmamak için tarih tahminlerini kesin taahhüt gibi sunmayın.

**English.** Not every roadmap idea is a delivery commitment. Separate planned, exploratory and completed work while noting dependencies and risks. Avoid presenting tentative dates as guaranteed promises.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 197 - Communicating maintenance status honestly

**Bakım durumunu dürüstçe açıklamak**

**Türkçe.** Bir depo uzun süre güncellenmeyebilir; bu tek başına kodunun kullanılamaz olduğunu göstermez. Desteklenen sürümleri, mevcut sınırlamaları ve katkı beklentisini açıkça yazın. Güvenlik veya uyumluluk sorunu biliniyorsa kullanıcıların kararını etkileyen bilgiyi gizlemeyin.

**English.** A repository may go unchanged for a long time without becoming unusable. State supported versions, current limits and contribution expectations. Disclose known security or compatibility information that materially affects user decisions.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 198 - Validating product ideas with small experiments

**Ürün fikirlerini küçük deneylerle doğrulamak**

**Türkçe.** Aylar süren tam geliştirmeden önce belirli kullanıcı ihtiyacını küçük işleyen prototiple sınayın. Başarıyı sadece ziyaret sayısıyla değil doğru görevin tamamlanmasıyla ölçün. Sonuç olumsuzsa maliyet büyümeden kapsamı değiştirin.

**English.** Before months of development, test a specific user need with a small working prototype. Measure successful completion of the right task, not just visits. If the result is weak, change scope before costs grow.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 199 - Classifying community feedback

**Topluluk geri bildirimini sınıflandırmak**

**Türkçe.** Her özellik isteğini aynı öncelikte kabul etmek ürünün odağını dağıtabilir. Talepleri hata, erişilebilirlik, yeni yetenek ve belge ihtiyacı olarak ayırın. Kullanıcı etkisi, tekrar sıklığı ve çözüm maliyetine göre gerekçeli önceliklendirme yapın.

**English.** Treating all feature requests as equal can fragment product focus. Classify feedback into defects, accessibility, new capabilities and documentation needs. Prioritize with explicit consideration of impact, recurrence and implementation cost.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

### 200 - Connecting projects into a coherent portfolio

**Açık kaynak portföyü için proje bağları**

**Türkçe.** Birden fazla bağımsız aracın ortak mühendislik yaklaşımını göstermesi için hangi problemi çözdüklerini ve birbirini nasıl tamamladıklarını açıklayın. Kod, test, belge ve ilgili teknik yazılar arasında anlamlı bağlantılar kurun. Proje sayısından çok kullanılabilir ve doğrulanabilir çıktıları öne çıkarın.

**English.** Show how independent tools solve distinct problems and complement one another within a coherent engineering approach. Link source, tests, documentation and related technical notes meaningfully. Emphasize usable, verifiable outputs rather than the raw repository count.

**Murat Sönmez — Toolivoz founder / Toolivoz kurucusu** · [GitHub](https://github.com/muroo09) · [Toolivoz](https://toolivoz.com)

---

## Related open-source projects / İlgili açık kaynak projeleri

- [Locale Guard](https://github.com/muroo09/locale-guard) — translation catalog auditing / çeviri katalog denetimi.

- [Sitemap Delta](https://github.com/muroo09/sitemap-delta) — offline XML sitemap comparison / çevrimdışı sitemap karşılaştırması.

- [Local File Fingerprint](https://github.com/muroo09/local-file-fingerprint) — client-side SHA-256 checksums / cihazda SHA-256 hesaplama.

These educational notes explain general engineering practices; they do not claim each technique is deployed or independently validated in production. / Bu eğitim notları genel mühendislik yöntemlerini açıklar; her tekniğin üretimde uygulandığı veya bağımsız doğrulandığı iddia edilmez.

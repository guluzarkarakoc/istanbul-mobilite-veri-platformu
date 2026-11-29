# 0001 Mimari: batch, streaming ve tablo formatı

Durum: Önerildi
Tarih: 23 Kasım 2026

## Bağlam

<!-- Kararı gerektiren durum: kaynaklar, tüketiciler, gecikme ihtiyaçları ve kısıtlar. -->

Aylık dosyalar batch işler olarak bir gün gecikmeyle raporlanabiliyor.
Geçiş olayları durak yoğunluğu verisini en fazla 5 dakika gecikmeyle güncellemek istiyor.
DuckDB ve Spark aynı tabloları okuyup yazabilmeli.
Sistem hem periyodik raporlamayı hem de yakın gerçek zamanlı tüketimi desteklemeli.
## Karar

<!-- Seçilen yol, tek cümleyle: batch ve streaming bileşenleri, tablo formatı ve katalog. -->
Aylık dosyalar batch olarak bronze, silver, gold katmanlarından geçer. Geçiş olayları Kafka ve structured streaming ile aynı kataloğa yazılır. Tablo formatı Iceberg, katalog Polaris.

## Gerekçe

<!-- Ölçülebilir ihtiyaçlar ve elenen seçenekler. -->
Aylık rapor bir gün gecikmeyi kabul eder. Durak yoğunluğu en geç 5 dk güncellenir.
DuckDB ve Spark aynı tabloları okur ve yazar. 

## Sonuçlar

<!-- Kararın getirdiği iş, maliyet ve risk. -->
Aylık dosyalar bronze, silver ve gold katmanlarından geçecek; geçiş olayları Kafka üzerinden Structured Streaming ile işlenecek.
Iceberg tabloları Polaris kataloğu üzerinden ortaklaştırılacak.
Kafka, streaming iş yükü, Polaris ve Iceberg operasyonları için izleme ve bakım maliyeti oluşacak.
Küçük dosya birikmesi, şema evrimi, yeniden oynatma ve veri tutarlılığı riskleri dikkate alınmalı.
Batch ve streaming çıktılarının tutarlılığı için düzenli mutabakat ve karşılaştırma kontrolleri kurulmalı.
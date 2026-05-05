# Proje İsterleri

Bu doküman, seçilen teknik isterleri belirlemek için kullanılır. İşaretlenen maddeler proje kapsamında yer alır ve uygulama ekibi bu maddelere göre ilerler.

## Problem Tanımı

Aşağıdaki alan, çözülmesi istenen problemi net biçimde tanımlar.

```text
Problem burada tanımlanır.

Örnek:
Verilen veri kaynağı üzerinden otomatik işleyen, argümanlarla yönetilen ve genişletilebilir bir derin öğrenme pipeline sistemi kurulur.
```

## Seçili Temel İsterler

- [ ] Temiz Kod Prensipleri
- [ ] Modüler Mimari
- [ ] Tekrar Kullanılabilir Fonksiyonlar
- [ ] Okunabilir Dosya ve Klasör Yapısı
- [ ] Düzenli Veri Depolama Yapısı
- [ ] Veri Doğrulama Katmanı
- [ ] Argümanlarla Çalışan Ana Pipeline
- [ ] Config Yönetimi
- [ ] Experiment Yönetimi
- [ ] Bağımlılık Yönetimi
- [ ] Determinist Çalışma
- [ ] Gerekli Yerlerde Decorator Kullanımı
- [ ] Hata Yönetimi
- [ ] Loglama Sistemi
- [ ] Eğitim, Doğrulama ve Test Metriklerinin Takibi
- [ ] AMP ve Karma Hassasiyet Eğitimi
- [ ] Early Stopping ve Checkpoint Yönetimi
- [ ] Grafik Yönetimi
- [ ] Test Edilebilirlik
- [ ] Unit Test ve Eğitim Güvenliği Kontrolleri
- [ ] Dokümantasyon
- [ ] Tip Anotasyonları

## Klasör Yapısı

- [ ] Tüm kaynak kodlar `Scripts/` klasörü altında yer alır.
- [ ] `Scripts/__init__.py` dosyası bulunur ve `Scripts/` klasörü kütüphane gibi kullanılabilir.
- [ ] Ana kontrol dosyası proje kökünde `main_pipeline.py` olarak yer alır.
- [ ] Yardımcı modüller görevlerine göre `Scripts/` altında ayrılır.
- [ ] Proje ayarları `config/` klasörü altında saklanır.
- [ ] Varsayılan ayarlar için `config/config.yaml` veya `config/config.json` dosyası bulunur.
- [ ] Orijinal veri setleri `Original-Dataset/` klasöründe saklanır.
- [ ] Ön işleme uygulanmış veri setleri varsa `Preprocessing-Dataset/` klasöründe saklanır.
- [ ] Her çalıştırma için benzersiz `run_id` üretilir.
- [ ] Her çalıştırma `runs/<run_id>/` klasörü altında saklanır.
- [ ] Her çalıştırmaya ait `outputs/`, `logs/`, `graphs/` ve `checkpoints/` klasörleri `runs/<run_id>/` altında yer alır.
- [ ] Eğitilen modeller ve checkpoint dosyaları `runs/<run_id>/checkpoints/` klasörü altında saklanır.
- [ ] Üretilen grafikler `runs/<run_id>/graphs/` klasörü altında saklanır.
- [ ] Test dosyaları `tests/` klasörü altında düzenli biçimde saklanır.
- [ ] Tüm veriler amacına göre ayrılmış klasörlerde düzenli, izlenebilir ve tekrar kullanılabilir biçimde depolanır.
- [ ] Veri okuma, veri işleme, modelleme, raporlama ve yardımcı araçlar ayrı dosyalarda tutulur.
- [ ] Veri doğrulama işlemleri için `Scripts/data_validation.py` dosyası bulunur.
- [ ] Config okuma, doğrulama ve argümanlarla birleştirme işlemleri için `Scripts/config.py` dosyası bulunur.
- [ ] `run_id` üretimi ve deney klasörlerinin hazırlanması için `Scripts/experiment.py` dosyası bulunur.
- [ ] Model kaydetme ve checkpoint yönetimi için `Scripts/checkpointing.py` dosyası bulunur.
- [ ] Grafik oluşturma ve grafik yönetimi için `Scripts/visualization.py` dosyası bulunur.
- [ ] Dosya adları anlaşılır, tutarlı ve proje genelinde aynı adlandırma yaklaşımına uygun olur.

Örnek yapı:

```text
project-root/
|-- main_pipeline.py
|-- requirements.txt
|-- config/
|   |-- config.yaml
|   `-- config.json
|-- Original-Dataset/
|-- Preprocessing-Dataset/
|-- runs/
|   `-- 20260503-143012-a1b2c3/
|       |-- outputs/
|       |-- logs/
|       |-- graphs/
|       |-- checkpoints/
|       `-- config_snapshot.yaml
|-- tests/
|   |-- conftest.py
|   |-- test_data_loader.py
|   |-- test_data_validation.py
|   |-- test_preprocessing.py
|   |-- test_model.py
|   |-- test_training.py
|   |-- test_experiment.py
|   |-- test_checkpointing.py
|   |-- test_visualization.py
|   `-- test_pipeline.py
|-- Scripts/
|   |-- __init__.py
|   |-- config.py
|   |-- experiment.py
|   |-- data_loader.py
|   |-- data_validation.py
|   |-- preprocessing.py
|   |-- pipeline_steps.py
|   |-- model.py
|   |-- training.py
|   |-- checkpointing.py
|   |-- evaluation.py
|   |-- visualization.py
|   |-- reporting.py
|   `-- utils.py
`-- deep_learning_roadmap.md
```

## Pipeline İsterleri

- [ ] `main_pipeline.py` tüm sistemi tek noktadan kontrol eder.
- [ ] Pipeline komut satırı argümanlarıyla çalışır.
- [ ] Argümanlar `argparse` veya eşdeğer standart bir yapı ile yönetilir.
- [ ] Config dosyası yolu argümanla verilebilir olur.
- [ ] Config dosyasındaki değerler `argparse` ile gelen değerlerle birleştirilir.
- [ ] Argümanla verilen değerler gerektiğinde config dosyasındaki varsayılanların üzerine yazabilir.
- [ ] Çalıştırma modu argümanla seçilir.
- [ ] Her çalıştırmada otomatik `run_id` üretilir.
- [ ] Gerekli durumlarda `run_id` argümanla dışarıdan verilebilir olur.
- [ ] Girdi dosyası veya klasörü argümanla verilir.
- [ ] Veri doğrulama adımı argümanla açılıp kapatılabilir olur.
- [ ] Runs kök klasörü argümanla verilebilir olur.
- [ ] Çıktılar `runs/<run_id>/` altındaki ilgili klasörlere yazılır.
- [ ] Seed değeri argümanla alınır.
- [ ] AMP kullanımı argümanla açılıp kapatılabilir olur.
- [ ] Early stopping kullanımı argümanla açılıp kapatılabilir olur.
- [ ] Log çıktı formatı argümanla seçilebilir olur.
- [ ] Zorunlu argümanlar eksik olduğunda kullanıcıya anlaşılır hata mesajı verilir.
- [ ] Pipeline adımları sıralı ve izlenebilir biçimde çalışır.

Örnek çalıştırma:

```bash
python main_pipeline.py --config config/config.yaml --input Original-Dataset --runs-dir runs --mode train --seed 42 --amp --early-stopping --log-format json
```

## Config Yönetimi

- [ ] Proje ayarları `config/` klasörü altında tutulur.
- [ ] Varsayılan config dosyası `config/config.yaml` veya `config/config.json` olarak tanımlanır.
- [ ] Config okuma işlemleri `Scripts/config.py` dosyası üzerinden yönetilir.
- [ ] `Scripts/config.py`, `YAML` ve `JSON` formatlarını destekleyebilir olur.
- [ ] Config dosyası okunurken eksik, hatalı veya uyumsuz alanlar doğrulanır.
- [ ] Config doğrulama sonucunda kullanıcıya anlaşılır hata mesajları verilir.
- [ ] Config içindeki eğitim, veri, veri doğrulama, model, optimizer, scheduler, logging, checkpoint, AMP, seed ve grafik ayarları ayrı bölümler halinde tutulur.
- [ ] Komut satırı argümanları config değerleriyle kontrollü biçimde birleştirilir.
- [ ] Komut satırından gelen değerlerin hangi config alanlarını ezdiği loglanabilir olur.
- [ ] Çalıştırılan deneyin final config hali deney başlangıcında loglanır.
- [ ] Çalıştırılan deneyin config snapshot'ı `runs/<run_id>/` altına kopyalanır.
- [ ] Config snapshot dosyası `run_id` ile ilişkilendirilir.
- [ ] Checkpoint üzerinden devam edildiğinde aynı config snapshot'ı referans alınabilir olur.
- [ ] Farklı deneylerin hangi config ile çalıştırıldığı sonradan izlenebilir olur.

## Experiment Yönetimi

- [ ] Her çalıştırma için benzersiz `run_id` üretilir.
- [ ] `run_id` üretimi `Scripts/experiment.py` dosyası üzerinden yönetilir.
- [ ] `runs/` klasörü deney çıktıları için ana klasör olarak kullanılır.
- [ ] `runs/<run_id>/` klasörü her çalıştırma için deney başlangıcında hazırlanır.
- [ ] `runs/<run_id>/outputs/`, `runs/<run_id>/logs/`, `runs/<run_id>/graphs/` ve `runs/<run_id>/checkpoints/` klasörleri deney başlangıcında oluşturulur.
- [ ] `run_id` timestamp ve kısa hash bilgisinden oluşur.
- [ ] `run_id` formatı anlaşılır ve dosya sistemiyle uyumlu olur.
- [ ] Örnek `run_id` formatı `YYYYMMDD-HHMMSS-a1b2c3` şeklinde olur.
- [ ] Otomatik üretilen `run_id` deney başlangıcında loglanır.
- [ ] `run_id` gerektiğinde komut satırı argümanıyla dışarıdan verilebilir olur.
- [ ] Her çalıştırmanın çıktı dosyaları `runs/<run_id>/outputs/` altında saklanır.
- [ ] Her çalıştırmanın log dosyaları `runs/<run_id>/logs/` altında saklanır.
- [ ] Her çalıştırmanın grafik çıktıları `runs/<run_id>/graphs/` altında saklanır.
- [ ] Her çalıştırmanın model ve checkpoint çıktıları `runs/<run_id>/checkpoints/` altında saklanır.
- [ ] Config snapshot dosyası aynı `run_id` ile ilişkilendirilir.
- [ ] Eğitim metrikleri, grafikler, checkpoint dosyaları ve final çıktılar aynı `run_id` üzerinden eşleştirilebilir olur.
- [ ] Farklı çalıştırmaların sonuçları `run_id` üzerinden karşılaştırılabilir olur.
- [ ] Deney karşılaştırmaları için `run_id`, config özeti, seed, model adı, veri sürümü ve ana metrikler birlikte kaydedilir.
- [ ] Başarısız veya yarıda kesilen çalıştırmalar da kendi `run_id` klasörleri altında izlenebilir kalır.
- [ ] Aynı `run_id` ile yanlışlıkla çıktı üzerine yazılması engellenir veya kullanıcıya açık uyarı verilir.

## Veri Doğrulama Yönetimi

- [ ] Veri doğrulama katmanı `Scripts/data_validation.py` dosyası üzerinden yönetilir.
- [ ] Veri doğrulama adımı veri okuma sonrasında ve ön işleme öncesinde çalışabilir olur.
- [ ] Girdi dosyalarının varlığı ve okunabilirliği kontrol edilir.
- [ ] Veri formatı, dosya uzantısı ve beklenen veri yapısı doğrulanır.
- [ ] Eksik değerler, boş kayıtlar ve bozuk satırlar kontrol edilir.
- [ ] Görüntü, metin, tablo veya proje özelindeki veri tipine göre temel bütünlük kontrolleri yapılır.
- [ ] Veri örneklerinin shape, dtype, kanal sayısı veya boyut bilgileri doğrulanır.
- [ ] Label değerleri, sınıf sayısı ve sınıf isimleri beklenen aralıkla karşılaştırılır.
- [ ] Train, validation ve test bölünmelerinde veri sızıntısı olup olmadığı kontrol edilebilir olur.
- [ ] Tekrarlı kayıtlar veya aynı örneğin farklı bölünmelerde yer alması kontrol edilebilir olur.
- [ ] Sınıf dağılımı ve veri dengesizliği raporlanabilir olur.
- [ ] Veri doğrulama sonucunda özet rapor `runs/<run_id>/logs/` altında saklanır.
- [ ] Kritik doğrulama hatalarında pipeline kontrollü biçimde durdurulur.
- [ ] Uyarı seviyesindeki doğrulama sonuçları loglanır ve gerekirse eğitim devam eder.
- [ ] Veri doğrulama kuralları config dosyasından yönetilebilir olur.
- [ ] Veri doğrulama adımı komut satırı argümanıyla açılıp kapatılabilir olur.

## Bağımlılık Yönetimi İsterleri

- [ ] Proje kök dizininde `requirements.txt` dosyası bulunur.
- [ ] Kullanılan Python kütüphaneleri `requirements.txt` içinde belirtilir.
- [ ] Kütüphane sürümleri gerekiyorsa sabitlenir veya uyumlu sürüm aralığıyla tanımlanır.
- [ ] Kurulum tek komutla yapılabilir olur.
- [ ] Kullanılmayan kütüphaneler `requirements.txt` içinde tutulmaz.
- [ ] Test için kullanılan kütüphaneler `requirements.txt` içinde belirtilir.

Örnek kurulum:

```bash
pip install -r requirements.txt
```

## Kod Kalitesi İsterleri

- [ ] Fonksiyonlar tek sorumluluk prensibine uygun olur.
- [ ] Tekrar eden kodlar ortak yardımcı fonksiyonlara taşınır.
- [ ] Değişken, fonksiyon, sınıf ve dosya adları açık anlam taşır.
- [ ] Sabit değerler kod içinde dağınık tutulmaz.
- [ ] Import düzeni okunabilir ve tutarlı olur.
- [ ] Sınıf tabanlı yapılarda gerekli alanlar `@property` ile okunabilir hale getirilir.
- [ ] Değiştirilebilir özellikler için `@<özellik_adı>.setter` yapısı kullanılır.
- [ ] Sınıf içindeki veri erişimi doğrudan değişken kullanımına bırakılmaz; kontrollü erişim tercih edilir.
- [ ] Gerekli görülen yerlerde decorator kullanılır.
- [ ] Loglama, zaman ölçümü, doğrulama, cache veya yetki kontrolü gibi tekrar eden davranışlar uygun decorator yapılarıyla ayrıştırılır.
- [ ] Gerekli durumlarda `@staticmethod`, `@classmethod`, `@dataclass` veya proje ihtiyacına uygun özel decorator yapıları kullanılır.
- [ ] Decorator kullanımı kodun okunabilirliğini düşürmez; her decorator tek ve anlaşılır bir sorumluluk taşır.
- [ ] Kod, farklı ortamda çalışabilecek şekilde yol ve ayar bağımlılıklarını kontrollü yönetir.

## Tip Anotasyonu İsterleri

- [ ] Projedeki tüm fonksiyon ve metotlarda parametre tipleri `type hint` ile belirtilir.
- [ ] Projedeki tüm fonksiyon ve metotlarda dönüş tipi `->` söz dizimiyle açıkça tanımlanır.
- [ ] Hiçbir şey döndürmeyen fonksiyonlar `-> None` ile işaretlenir.
- [ ] Birden fazla olası dönüş tipi varsa `Union[T1, T2]` veya `T1 | T2` (Python 3.10+) kullanılır.
- [ ] Değer döndürmeyebilen fonksiyonlarda `Optional[T]` veya `T | None` kullanılır.
- [ ] Sınıf değişkenleri ve örnek değişkenleri tip anotasyonuyla tanımlanır.
- [ ] `List`, `Dict`, `Tuple`, `Set` gibi koleksiyon tipleri için içerik tipleri belirtilir; örneğin `list[int]`, `dict[str, float]`.
- [ ] Proje genelinde Python sürümüyle uyumlu tip söz dizimi tutarlı biçimde kullanılır.
- [ ] Tip anotasyonları `mypy` veya eşdeğer bir statik tip denetleyiciyle doğrulanabilir olur.
- [ ] `mypy` veya seçilen tip denetleyicisi `requirements.txt` içinde belirtilir.
- [ ] Tip denetimi tek komutla çalıştırılabilir olur.
- [ ] Karmaşık veya tekrar eden tip yapıları için `TypeAlias` veya `TypeVar` kullanılabilir olur.
- [ ] Protokol veya arayüz tanımlamaları gerektiğinde `Protocol` sınıfıyla yapılır.
- [ ] `Any` tipi yalnızca zorunlu durumlarda ve açık bir gerekçeyle kullanılır; gereksiz kullanımdan kaçınılır.

Örnek tip denetimi komutu:

```bash
mypy Scripts/ main_pipeline.py
```

Örnek kullanım:

```python
from typing import Optional
from pathlib import Path

def load_config(config_path: Path, strict: bool = True) -> dict[str, object]:
    ...

def find_checkpoint(run_id: str) -> Optional[Path]:
    ...

def compute_metrics(
    predictions: list[int],
    labels: list[int],
    num_classes: int,
) -> dict[str, float]:
    ...
```

## Deterministlik İsterleri

- [ ] Deneylerin tekrarlanabilir olması için seed değeri dışarıdan alınır.
- [ ] Varsayılan seed değeri belirlenir ve gerektiğinde argümanla değiştirilebilir olur.
- [ ] Python `random` modülü için seed kilitlenir.
- [ ] `numpy` için seed kilitlenir.
- [ ] `torch` için CPU seed değeri kilitlenir.
- [ ] CUDA kullanılıyorsa `torch.cuda` seed değerleri kilitlenir.
- [ ] PyTorch tarafında deterministik davranışı destekleyen ayarlar kullanılır.
- [ ] Veri bölme işlemleri aynı seed ile tekrar üretilebilir olur.
- [ ] `DataLoader` kullanılıyorsa worker seed yönetimi kontrol edilir.
- [ ] Kullanılan seed değeri loglara yazılır.
- [ ] Aynı veri, aynı kod ve aynı seed ile üretilen sonuçların karşılaştırılabilir olması sağlanır.

## Hata Yönetimi ve Loglama

- [ ] Beklenen hatalar kontrollü biçimde yakalanır.
- [ ] Kullanıcıya teknik olmayan, anlaşılır hata mesajları verilir.
- [ ] Pipeline adımları başlangıç ve bitiş durumlarını loglar.
- [ ] Deney başlangıcında kullanılan `run_id` loglanır.
- [ ] Deney başlangıcında kullanılan final config içeriği loglanır.
- [ ] Kritik işlemler için log seviyesi kullanılır.
- [ ] Hata durumunda hangi adımda sorun oluştuğu izlenebilir.
- [ ] Veri doğrulama sonuçları ve veri doğrulama hataları loglanır.
- [ ] Train, validation ve test sonuçlarının tüm değerleri loglanır.
- [ ] Başarı metrikleri loglar üzerinden yeniden gözden geçirilebilir olur.
- [ ] Log çıktıları için `JSON`, `CSV` veya düz metin formatı seçilebilir olur.
- [ ] Log dosyaları `runs/<run_id>/logs/` klasörü altında düzenli biçimde saklanır.

## Metrik ve Sonuç Takibi

- [ ] Eğitim sonucunda train metrikleri kaydedilir.
- [ ] Doğrulama sonucunda validation metrikleri kaydedilir.
- [ ] Test sonucunda test metrikleri kaydedilir.
- [ ] Loss, accuracy, precision, recall, F1-score veya proje için gerekli diğer metrikler takip edilir.
- [ ] Her deney için kullanılan parametreler, tarih bilgisi ve çıktı dosyası yolu loglanır.
- [ ] Her deney için `run_id` bilgisi metrik kayıtlarında yer alır.
- [ ] Farklı deneylerin sonuçları karşılaştırılabilir biçimde saklanır.

## Early Stopping ve Checkpoint Yönetimi

- [ ] Eğitim sırasında early stopping desteği bulunur.
- [ ] Early stopping için izlenecek metrik argümanla veya ayar dosyasıyla belirlenebilir olur.
- [ ] Early stopping için patience değeri belirlenir ve gerektiğinde değiştirilebilir olur.
- [ ] Early stopping için minimum iyileşme eşiği tanımlanabilir olur.
- [ ] Validation metriği iyileşmediğinde eğitim kontrollü biçimde durdurulur.
- [ ] En iyi model otomatik olarak kaydedilir.
- [ ] Son epoch modeli ayrı olarak kaydedilebilir olur.
- [ ] Belirli epoch aralıklarında checkpoint alınabilir olur.
- [ ] Checkpoint dosyaları `runs/<run_id>/checkpoints/` klasörü altında saklanır.
- [ ] Checkpoint ile ilişkili config snapshot dosyası aynı deney kaydı altında saklanır.
- [ ] Checkpoint içinde model ağırlıkları, optimizer durumu, epoch bilgisi, seed değeri ve metrik değerleri tutulur.
- [ ] Eğitim kaldığı checkpoint noktasından devam ettirilebilir olur.
- [ ] Kaydedilen en iyi model ile son model birbirinden ayırt edilebilir adlandırılır.
- [ ] Model kaydetme formatı proje ihtiyacına göre `.pt`, `.pth` veya uygun başka bir format olarak seçilebilir olur.
- [ ] Checkpoint kaydetme ve yükleme işlemleri `Scripts/checkpointing.py` dosyası üzerinden yönetilir.
- [ ] Checkpoint kaydetme, yükleme ve devam ettirme işlemleri loglanır.

## AMP ve Karma Hassasiyet Eğitimi

- [ ] Eğitim sırasında AMP desteği bulunur.
- [ ] AMP kullanımı argümanla veya ayar dosyasıyla açılıp kapatılabilir olur.
- [ ] CUDA destekli ortamda `torch.cuda.amp` veya güncel PyTorch AMP yapısı kullanılır.
- [ ] Forward pass uygun autocast bloğu içinde çalıştırılır.
- [ ] Backward pass için gradient scaling kullanılır.
- [ ] AMP açıkken loss, metrikler ve gradyan değerleri kararlılık açısından izlenir.
- [ ] AMP kullanılamayan ortamda eğitim otomatik olarak tam hassasiyet modunda çalışabilir olur.
- [ ] AMP açık veya kapalı çalışma bilgisi loglara yazılır.
- [ ] Checkpoint içinde AMP için kullanılan scaler durumu saklanabilir olur.
- [ ] Checkpoint üzerinden devam ederken AMP scaler durumu geri yüklenebilir olur.
- [ ] AMP kullanımının bellek tüketimi ve eğitim süresine etkisi loglanabilir olur.
- [ ] AMP açıkken `NaN` veya `Inf` oluşursa hata kontrollü biçimde yakalanır.

## Grafik Yönetimi

- [ ] Loglardan okunabilen tüm metrikler grafikleştirilebilir olur.
- [ ] Grafik üretimi `Scripts/visualization.py` dosyası üzerinden yönetilir.
- [ ] `Scripts/visualization.py`, `JSON`, `CSV` veya düz metin loglarından veri okuyabilir.
- [ ] Train, validation ve test metrikleri ayrı ayrı grafikleştirilir.
- [ ] Train, validation ve test metrikleri aynı grafikte karşılaştırılabilir olur.
- [ ] Loss değişimi epoch bazlı çizgi grafiğiyle gösterilir.
- [ ] Accuracy, precision, recall, F1-score ve proje için kullanılan diğer başarı metrikleri epoch veya deney bazlı grafikleştirilir.
- [ ] Loglardan çıkarılabilen feature değerleri dağılım grafiği, histogram, kutu grafiği veya korelasyon matrisiyle incelenebilir olur.
- [ ] Confusion matrix, ROC eğrisi, precision-recall eğrisi veya proje için uygun diğer değerlendirme grafikleri üretilebilir olur.
- [ ] Farklı deneylerin metrikleri karşılaştırmalı grafiklerle gösterilir.
- [ ] Grafiklerde başlık, eksen adları, açıklama alanı ve kayıt bilgisi anlaşılır biçimde yer alır.
- [ ] Grafik çıktı formatı `PNG`, `SVG` veya `PDF` olarak seçilebilir olur.
- [ ] Üretilen grafikler `runs/<run_id>/graphs/` klasörü altında düzenli biçimde saklanır.
- [ ] Grafik üretim komutu `main_pipeline.py` üzerinden ayrı bir mod olarak çalıştırılabilir olur.
- [ ] Grafik üretiminde kullanılan log dosyası, metrik adı, çıktı yolu ve grafik formatı argümanla verilebilir olur.

Örnek grafik komutu:

```bash
python main_pipeline.py --mode visualize --run-id 20260503-143012-a1b2c3 --log-path runs/20260503-143012-a1b2c3/logs/train_metrics.json --graph-output runs/20260503-143012-a1b2c3/graphs --graph-format png
```

## Test Yönetimi

- [ ] Unit testler `tests/` klasörü altında tutulur.
- [ ] Test dosyaları test edilen modülle uyumlu adlandırılır.
- [ ] Ortak test ayarları ve fixture yapıları `tests/conftest.py` içinde tanımlanır.
- [ ] Veri yükleme fonksiyonları için unit test yazılır.
- [ ] Veri doğrulama fonksiyonları için unit test yazılır.
- [ ] Bozuk, eksik, yanlış formatlı veya beklenen şemaya uymayan veri örnekleri test edilir.
- [ ] Ön işleme adımları için unit test yazılır.
- [ ] Model oluşturma ve forward pass işlemleri için unit test yazılır.
- [ ] Eğitim döngüsü için küçük ve kontrollü veriyle test yazılır.
- [ ] Evaluation fonksiyonları için metrik doğruluğu test edilir.
- [ ] Checkpoint kaydetme, yükleme ve kaldığı yerden devam etme işlemleri test edilir.
- [ ] Grafik üretim fonksiyonları için çıktı dosyası oluşturma testleri yazılır.
- [ ] Config okuma, doğrulama ve argparse ile birleştirme işlemleri test edilir.
- [ ] `run_id` üretimi ve deney klasörlerinin hazırlanması test edilir.
- [ ] `main_pipeline.py` için argüman okuma ve mod seçimi test edilir.
- [ ] Testlerde sahte veri veya küçük örnek veri kullanılır; gerçek büyük veri setine bağımlılık kurulmaz.
- [ ] Testler deterministik seed ile çalışır.
- [ ] Test komutu dokümanda açık biçimde yer alır.
- [ ] Testler `pytest` veya proje için seçilen eşdeğer bir test aracıyla çalıştırılabilir olur.
- [ ] Kritik testler otomatik çalıştırılabilecek şekilde düzenlenir.

Örnek test komutu:

```bash
pytest tests
```

## Eğitim Güvenliği Testleri

- [ ] Model çıktılarında `NaN` veya `Inf` değer oluşup oluşmadığı kontrol edilir.
- [ ] Loss değerinde `NaN`, `Inf` veya beklenmeyen sıçrama olup olmadığı kontrol edilir.
- [ ] Backward pass sırasında gradyanların oluştuğu doğrulanır.
- [ ] AMP açıkken forward ve backward pass işlemlerinin hata üretmeden çalıştığı test edilir.
- [ ] AMP gradient scaler davranışı küçük bir eğitim adımıyla test edilir.
- [ ] Gradyan normları takip edilir ve loglanabilir olur.
- [ ] Gradyan patlaması durumları için eşik değer tanımlanabilir olur.
- [ ] Gradyan patlaması tespit edildiğinde eğitim kontrollü biçimde durdurulabilir veya uyarı loglanabilir.
- [ ] Gerekli durumlarda gradient clipping kullanılabilir olur.
- [ ] Gradient clipping eşiği argümanla veya ayar dosyasıyla değiştirilebilir olur.
- [ ] Model parametrelerinde güncelleme olup olmadığı küçük bir eğitim adımıyla test edilir.
- [ ] Çok küçük bir veri parçası üzerinde overfit sanity check yapılabilir olur.
- [ ] Eğitim sırasında batch boyutu, learning rate veya optimizer ayarlarından kaynaklanan kararsızlıklar test edilebilir olur.
- [ ] GPU ve CPU çalışma yolları mümkünse ayrı ayrı test edilir.
- [ ] Testlerde bellek kullanımı ve beklenmeyen tensor shape hataları kontrol edilir.

## Teslim Kriterleri

- [ ] Proje kök dizininden tek komutla çalışır.
- [ ] Gerekli kurulum ve çalıştırma bilgisi dokümanda yer alır.
- [ ] Örnek komutlar çalışır durumda bulunur.
- [ ] Deney config snapshot'ı `runs/<run_id>/` altında bulunur.
- [ ] Unit testler çalıştırılabilir ve test sonucu raporlanabilir olur.
- [ ] Yeni modül eklemek için mevcut yapı genişletilebilir kalır.
- [ ] Seçilen isterler uygulama sonunda kontrol edilebilir olur.
- [ ] Veri klasörleri, kod klasörleri, `runs/` klasörü ve test klasörleri düzenli biçimde ayrılır.

## Notlar

```text
Ek istekler, sınırlar veya projeye özel kararlar buraya yazılır.
```
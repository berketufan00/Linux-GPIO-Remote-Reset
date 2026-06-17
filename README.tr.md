# Uzaktan Güç Kontrolü Web

Bir tarayıcı kullanarak GPIO tabanlı yeniden başlatma veya sıfırlama işlemlerini uzaktan tetiklemek için tasarlanmış, hafif bir Python web uygulaması.

## Özellikler

- Web tabanlı oturum açma sayfası
- Kontrol panelinde `Restart` düğmesi
- `/execute` isteği yoluyla GPIO pinini etkinleştirerek yeniden başlatma sinyali gönderme
- `/metrics` sayfası üzerinden Prometheus ile uyumlu temel metrikler
- `config.txt` dosyası aracılığıyla yapılandırma desteği

## Gereksinimler

- Python 3.11 veya üstü
- `periphery` modülü (GPIO kontrolü için)

## Kurulum

1. Proje dizinine gidin:

```bash
cd Linux-GPIO-Remote-Reset
```

2. Bağımlılıkları yükleyin:

```bash
pip install -r requirements.txt
```

3. `config.example.txt` dosyasını kopyalayın ve gerektiği gibi düzenleyin:

```bash
copy config.example.txt config.txt
```

4. `Linux-GPIO-Remote-Reset.py` dosyasını çalıştırın:

```bash
python Linux-GPIO-Remote-Reset.py
```

## Kullanım

- Tarayıcınızda `http://localhost:8000` adresini açın.
- Varsayılan kullanıcı adı `admin`, şifre ise `admin`'dir.
- Giriş yaptıktan sonra, kontrol panelindeki `Restart` düğmesine tıklayın.
- Metrikleri görüntülemek için `http://localhost:8000/metrics` adresini kullanın; kullanıcı adı ve şifre her ikisi de `metrics`'tir.

## Notlar

- Fiziksel GPIO kontrolü için `periphery` modülünün kurulu olması gerekir.
- `periphery` modülü yüklü değilse, proje yalnızca web arayüzünü çalıştırır ancak gerçek GPIO çıkışı sağlamaz.
- `config.txt` dosyasındaki değerler sırasıyla şunlardır:
  1. HOST
  2. PORT
  3. USERNAME
  4. PASSWORD
  5. METRICS_USERNAME
  6. METRICS_PASSWORD

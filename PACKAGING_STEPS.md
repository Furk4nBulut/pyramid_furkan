# Python Paketi Yayınlama Adımları

Bu dosya, `furkan_bulut` projesini PyPI'a paketleyip yüklemek için uyguladığımız tüm adımları detaylıca anlatmaktadır.

## 1. Lisans Dosyasının Oluşturulması
İlk olarak, projenin açık kaynak lisansını belirledik.
- **İşlem:** `LICENSE` dosyası oluşturuldu.
- **İçerik:** Standart MIT Lisansı eklendi ve yazar olarak "Furkan Bulut" belirtildi.

## 2. Proje Yapılandırması (`pyproject.toml`)
Python paketleme standartlarına uygun olarak modern bir yapılandırma dosyası hazırlandı.
- **Dosya:** `pyproject.toml`
- **İçerik:**
  - Paket adı: `furkan_bulut`
  - Versiyon: `0.0.1`
  - Yazar bilgileri ve proje açıklaması eklendi.
  - Derleme sistemi (build system) olarak `setuptools` ve `wheel` tanımlandı.

## 3. Dokümantasyon (`README.md`)
Kullanıcıların paketi nasıl kuracağını ve kullanacağını anlatan temel bir doküman oluşturuldu.
- **İçerik:** Kurulum (`pip install furkan_bulut`) ve basit kullanım örnekleri eklendi.

## 4. PyPI Kimlik Doğrulaması (`.pypirc`)
Paketi PyPI'a yükleyebilmek için gerekli olan API token yapılandırması yapıldı.
- **Dosya:** `/home/furkanblt/.pypirc`
- **İşlem:** PyPI'dan aldığınız API token bu dosyaya güvenli bir şekilde kaydedildi. Bu sayede `twine` aracı şifre sormadan yükleme yapabildi.

## 5. Sanal Ortam ve Bağımlılıklar
Sistem paketlerini bozmadan güvenli bir şekilde çalışmak için izole bir ortam kuruldu.
- **Sanal Ortam:** `python3 -m venv venv` komutu ile `venv` klasörü oluşturuldu.
- **Gerekli Araçlar:** Bu ortamın içine paketleme ve yükleme araçları kuruldu:
  - `build`: Paketi derlemek için.
  - `twine`: Paketi PyPI'a yüklemek için.
  - `pip`: Paket yöneticisi güncellendi.

## 6. Paketin Derlenmesi (Build)
Kaynak kodlar dağıtılabilir formatlara dönüştürüldü.
- **Komut:** `python3 -m build`
- **Sonuç:** `dist/` klasörü altında iki dosya oluşturuldu:
  - `.whl` (Wheel): Hızlı kurulum için derlenmiş paket.
  - `.tar.gz` (Source Archive): Kaynak kod arşivi.

## 7. Paketin PyPI'a Yüklenmesi (Upload)
Son olarak, oluşturulan paket dosyaları Python Package Index'e (PyPI) gönderildi.
- **Komut:** `twine upload dist/*`
- **Sonuç:** Paket başarıyla yüklendi ve `https://pypi.org/project/furkan-bulut/0.0.1/` adresinde yayına girdi.

## 8. Güncelleme ve Bakım
Paketinizde değişiklik yaptığınızda (yeni özellikler, hata düzeltmeleri) şu adımları izlemelisiniz:

1.  **Versiyonu Güncelleyin:** `pyproject.toml` dosyasındaki `version` değerini artırın (örneğin `0.0.1` -> `0.0.2`).
2.  **Eski Dosyaları Temizleyin:**
    ```bash
    rm -rf dist/*
    ```
3.  **Yeniden Derleyin:**
    ```bash
    python3 -m build
    ```
4.  **Yeni Versiyonu Yükleyin:**
    ```bash
    twine upload dist/*
    ```

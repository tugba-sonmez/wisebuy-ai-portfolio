# WiseBuy AI — Yapay zekâ destekli alışveriş asistanı

FastAPI ve React ile geliştirdiğim web tabanlı alışveriş asistanı. Kullanıcı ürün ihtiyacını ve bütçesini doğal dille yazar. Uygulama satıcı tekliflerini, inceleme özetlerini ve şikâyetleri bir araya getirir. Gemini bu verilerden bir değerlendirme raporu ve alternatif ürün önerileri üretir. Kullanıcı rapor üzerinden takip soruları sorabilir.

## Projeye katkılarım

- **Gemini entegrasyonu.** Ürün talebinden arama terimi ve bütçe çıkaran, rapor ve skorları ayrı çağrılarda üreten ve gerektiğinde sıradaki Gemini modeline geçen akışı geliştirdim. [Gemini servisi](app/services/ai/gemini_service.py)
- **Veri toplama.** Fiyat ve inceleme kaynaklarını `asyncio.gather` ile eşzamanlı çağırdım. Ürün ve seçili satıcılar için şikâyet aramalarını ikinci adımda yaptım. [Analiz servisi](app/services/product_analysis_service.py) · [Veri toplama servisleri](app/services/scrapers)
- **Analiz ve sohbet kayıtları.** Aramaları ve sonuçları SQLAlchemy Async ile SQLite’a yazdım. Sohbet API’sinde analiz kimliğiyle kayıtlı raporu kullanmayı, arayüzde `localStorage` üzerinden son arama ve sohbeti geri yüklemeyi ekledim. [Veri erişimi](app/repositories/analysis_repository.py) · [API rotaları](app/api/v1/router.py)
- **React arayüzü.** Satıcı tekliflerini, amaca uygunluk ve fiyat/performans skorlarını, inceleme özetlerini ve alternatifleri aynı sonuç ekranında gösterdim. [React uygulaması](frontend/src/App.jsx)

## Uygulama

| Akış | Uygulamadaki kapsam |
| --- | --- |
| Ürün arama | Doğal dildeki istekten ürün arama terimi ve varsa bütçeyi çıkarma |
| Fiyat karşılaştırma | SerpApi üzerinden Google Shopping fiyatlarını ve satıcı tekliflerini alma |
| İnceleme ve şikâyetler | YouTube transkriptleri, TikTok arama açıklamaları ve DuckDuckGo üzerinden bulunan Şikayetvar alıntılarını işleme |
| Öneriler ve sohbet | Gemini raporu, ürün skorları, alternatif öneriler ve raporla ilgili takip soruları |

Sunucu tarafında **Python, FastAPI ve Pydantic**, veri katmanında **SQLAlchemy Async ve SQLite** kullanıldı. Dış kaynaklara **httpx** ile bağlanılıyor ve HTML sonuçları **Beautiful Soup** ile işleniyor. Arayüz **React, Vite ve CSS** ile geliştirildi.

```mermaid
flowchart LR
    UI["React / Vite"] --> API["FastAPI"]
    API --> Service["Analiz servisi"]
    Service -->|"Arama terimi ve rapor"| Gemini["Google Gemini"]
    Service -->|"Fiyat, inceleme ve şikâyet"| Sources["Veri kaynakları"]
    Service --> Repository["Veri erişim katmanı"]
    Repository --> DB[("SQLite")]
```

## Uygulamadan ekran görüntüleri

**Örnek analiz.** Kahve makinesi araması için fiyat teklifleri, skorlar, inceleme notları ve bir ürün alternatifi aynı ekranda. Görsel, yerelde çalışan arayüzden sentetik verilerle alındı.

![WiseBuy AI analiz ekranı. Örnek satıcı teklifleri, ürün skorları, inceleme notları ve bir ürün alternatifi.](docs/analiz-sonuclari.png)

[Ürün arama ekranını görüntüle](docs/ana-ekran.png).

## Yerelde çalıştırma

Python 3.13 ve Node.js 24 kullanın. `python` ve `npm.cmd` komutlarının PowerShell’de erişilebilir olması gerekir. Gemini ile analiz ve sohbet için kendi API anahtarınızı, Google Shopping fiyatlarını almak için ayrıca bir SerpApi anahtarını kullanın.

Depo kökünde sanal ortamı oluşturun ve [ortam değişkenleri örneğini](.env.example) kopyalayın.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

`.env` dosyasında `GEMINI_API_KEY` değerini doldurun. Fiyat karşılaştırmasını kullanacaksanız `SERPAPI_KEY` değerini de ekleyin. Ardından aynı terminalde API’yi başlatın.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

İkinci terminalde, depo kökünden Vite geliştirme sunucusunu başlatın.

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

**Örnek arama.** Arayüzü `http://localhost:5173` adresinden açın ve “Evde espresso yapmak için 20.000 TL bütçeyle bir kahve makinesi arıyorum” yazın. Analiz tamamlandığında raporu inceleyebilir ve sonuç ekranından ürünle ilgili bir takip sorusu sorabilirsiniz.

FastAPI belgeleri `http://127.0.0.1:8000/docs` adresinde açılır. Veritabanı, ilk açılışta depo kökünde `wisebuy.db` olarak oluşturulur.

Fiyat ve inceleme içeriği, arama sırasında dış kaynaklardan dönen veriye bağlıdır. Skorlar Gemini değerlendirmesini yansıtır. Model skoru üretmezse uygulama varsayılan değerler gösterebilir.

## Test ve doğrulama

- React arayüzünün açılması, Vite derlemesi ve geliştirme sunucusunun FastAPI’ye istek iletmesi yerelde doğrulandı.
- FastAPI’nin `/health` ve `/docs` uçları ile ilk açılışta SQLite tablolarının oluşturulması kontrol edildi.
- Dış servisler yerine sentetik yanıtlarla yapılan kontrolde analiz SQLite’a kaydedildi. Sohbet isteğinde analiz kimliği kullanılarak aynı rapor bağlama eklendi. Canlı Gemini ve SerpApi sonuçları bu koşumda doğrulanmadı.

## Lisans

Projede MIT lisansı belirtilmiştir.

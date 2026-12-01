# WiseBuy AI — Yapay zekâ destekli alışveriş asistanı

WiseBuy AI, alışveriş kararı verirken farklı sitelere dağılmış fiyatları, ürün incelemelerini ve satıcı şikâyetlerini tek ekranda bir araya getirir. Kullanıcı ihtiyacını doğal dille yazar. Uygulama bir arama terimi belirler, erişebildiği kaynakları derler ve Gemini ile bir değerlendirme raporu, skorlar ve alternatif ürün önerileri üretir. Kullanıcı rapor üzerinden takip soruları da sorabilir.

**Rolüm.** FastAPI ve React ile uçtan uca geliştirme yaptım. Gemini entegrasyonunu, birden fazla kaynaktan veri toplayan servisleri, SQLite üzerinde analiz kayıtlarını ve sonuçları gösteren React arayüzünü geliştirdim.

![WiseBuy AI ana ekranı. Doğal dilde ürün arama alanı ve örnek sorgular.](docs/ana-ekran.png)

## Alışveriş analizi nasıl çalışıyor?

1. **Talebi yorumlama.** Örneğin “Evde espresso yapmak için 20.000 TL bütçeyle bir kahve makinesi arıyorum” sorgusundan Gemini bir ürün arama terimi ve varsa bütçeyi çıkarır.
2. **Kaynakları toplama.** FastAPI servisi Google Shopping fiyatlarını SerpApi üzerinden alır. YouTube için Türkçe veya İngilizce transkriptleri, TikTok için arama sonuçlarındaki başlık ve açıklamaları kullanır. Şikayetvar için DuckDuckGo arama sonuçlarından ürün ve satıcı şikâyeti alıntılarını toplar.
3. **Sonuçları sunma.** Arayüz, dönen satıcı tekliflerini ve inceleme özetlerini, amaca uygunluk ve fiyat/performans gibi skorları, şikâyet başlıklarını ve ürün alternatiflerini gösterir. Analiz bağlamı ve önceki sohbet mesajları takip sorularına eklenir.

```mermaid
flowchart LR
    UI["React / Vite"] --> API["FastAPI"]
    API --> Service["Analiz servisi"]
    Service -->|"Arama terimi ve rapor"| Gemini["Google Gemini"]
    Service -->|"Fiyat, inceleme ve şikâyet"| Sources["Veri kaynakları"]
    Service --> Repository["Veri erişim katmanı"]
    Repository --> DB[("SQLite")]
```

## Geliştirdiğim parçalar

| Katkı | Kodda nerede? |
| --- | --- |
| **Gemini entegrasyonu** — Doğal dildeki talebi arama terimine dönüştürdüm, rapor ve skor üretimini ayrı çağrılarda işledim ve gerektiğinde sıradaki Gemini modelini deneyen akışı ekledim. | [Gemini servisi](app/services/ai/gemini_service.py) |
| **Kaynakların birleştirilmesi** — Fiyat ve video kaynaklarını `asyncio.gather` ile eşzamanlı çağırdım. Dönen tekliflerden seçilen satıcılar ve ürün için şikâyet aramalarını ikinci adımda yaptım. | [Analiz servisi](app/services/product_analysis_service.py) · [Veri toplama servisleri](app/services/scrapers) |
| **Analiz kayıtları** — Arama ve analiz sonuçlarını SQLAlchemy Async ile SQLite’a yazdım. Sohbette, istekte rapor metni bulunmadığında analiz kimliğiyle kayıtlı rapor okunabiliyor. | [Veri erişimi](app/repositories/analysis_repository.py) · [API rotaları](app/api/v1/router.py) |
| **React arayüzü** — Satıcı tekliflerini, skorları, inceleme özetlerini ve ürün alternatiflerini aynı sonuç ekranında gösterdim. Son sorguyu, sonucu ve sohbeti `localStorage` ile tarayıcı yenilendiğinde geri yükledim. | [React uygulaması](frontend/src/App.jsx) |

**Teknolojiler** · Python, FastAPI, Pydantic, SQLAlchemy Async, SQLite, httpx, Beautiful Soup, Google Gemini API, React, Vite ve CSS.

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

Arayüzü `http://localhost:5173`, FastAPI belgelerini `http://127.0.0.1:8000/docs` adresinden açın. API’nin ayakta olduğunu `http://127.0.0.1:8000/health` adresindeki `status: ok` yanıtıyla kontrol edebilirsiniz. Veritabanı ilk açılışta depo kökünde `wisebuy.db` olarak oluşturulur.

Fiyat ve inceleme içeriği, arama sırasında dış kaynaklardan dönen veriye bağlıdır. Skorlar Gemini değerlendirmesini yansıtır. Model skoru üretmezse uygulama varsayılan değerler gösterebilir.

## Lisans

Projede MIT lisansı belirtilmiştir.

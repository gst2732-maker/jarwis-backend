# JARWIS — Render sunucusu

Bu paket APK değildir. JARWIS 0.1.4 ve önceki uyumlu sürümlerin HTTPS backend'idir.

## GitHub

1. ZIP dosyasını çıkarın.
2. https://github.com/new üzerinden `jarwis-backend` adında **Private** depo oluşturun. README seçeneğini işaretleyebilirsiniz.
3. Depoda **Add file → Upload files** seçin ve bu paketten çıkan `main.py`, `requirements.txt` dosyalarını deponun ana dizinine yükleyin. ZIP dosyasını doğrudan yüklemeyin.
4. Commit changes ile kaydedin.

## Render

https://dashboard.render.com/ adresinde **New → Web Service** açın. GitHub hesabınızı bağlayın, yalnızca jarwis-backend deposuna erişim verin ve depoyu seçin.

| Alan | Değer |
|---|---|
| Name | jarwis-backend (uygunsa, aksi halde benzersiz bir ad) |
| Language / Runtime | Python 3 |
| Branch | main |
| Root Directory | boş bırakın |
| Build Command | pip install -r requirements.txt |
| Start Command | uvicorn main:app --host 0.0.0.0 --port $PORT --no-access-log |
| Instance Type | Free |

Environment Variables bölümünde:
- GEMINI_API_KEY: Google AI Studio'da oluşturduğunuz Gemini anahtarı.
- JARWIS_TOKEN: Parola yöneticinizle ürettiğiniz en az 24 karakterli, rastgele bir erişim kodu. Aynısını APK'nın Sunucu erişim kodu alanına gireceksiniz.
- JARWIS_AI_PROVIDER: gemini
- GEMINI_MODEL: gemini-3.1-flash-lite (hesabınızın ücretsiz kotasına uygun olduğunu Google AI Studio'dan doğrulayın).

Gemini API anahtarını GitHub'a, APK'ya veya sohbete yazmayın. Ücretli planı ya da ücretli API faturalandırmasını etkinleştirmeyin. Ücretsiz kullanım kota ve uygunluk koşullarına tabidir.

**Deploy Web Service** ile başlatın. Live olduktan sonra Render'ın verdiği HTTPS URL'sinin sonuna /v1/health ekleyip tarayıcıda açın. {"status":"ok"} sonucu yalnızca sunucuya erişildiğini doğrular; Gemini kimlik doğrulamasını ayrıca uygulamada soru sorarak test edin.

APK'da Ayarlar → Backend HTTPS adresi alanına URL'nin kökünü (ör. https://<sana-verilen-ad>.onrender.com, /v1/health olmadan), Sunucu erişim koduna JARWIS_TOKEN değerini girip kaydedin. Ücretsiz Render hizmeti boşta kaldığında uykuya geçebilir, ilk istekte gecikme olabilir.

BRAVE_SEARCH_API_KEY isteğe bağlıdır. Olmadığında Türkçe Vikipedi araştırması kullanılır; tam canlı web araması değildir. API'nin ücretsiz katmanına hassas bilgi göndermeyin. Sunucu yalnızca kişisel, düşük hacimli kullanım içindir.

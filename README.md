# LM Studio Token Dashboard

LM Studio'ya gelen **tüm** LLM tahminlerini (uygulama içi sohbet **dahil** + API istemcileri) motor seviyesi sunucu loglarından yakalayan, **model bazlı ve canlı** token kullanım sayacı.

## Özellikler

- **Model bazlı birikimli toplamlar** — üretilen token, prompt token, istek sayısı
- **Canlı panel** (`http://127.0.0.1:8790/`) — 1 saniyede bir yenilenir
- **Tarih filtresi** — başlangıç/bitiş seçici + hızlı düğmeler (Bugün / Dün / Son 7 gün / Tümü); sunucu tarafında süzülür (`/stats?from=YYYY-MM-DD&to=YYYY-MM-DD`)
- **Gün + model kırılımı** süresiz saklanır (`state.json`, atomik yazım, 5 saniyede bir)
- **"Şu an üretimde" göstergesi** — uzun üretimlerde `n_gen` ilerleme satırlarından canlı tahmin
- **Sıfır veri kaybı tasarımı:** tek sayma kaynağı dosya sistemidir; bağlantı durumu yoktur, zombi bağlantı sorunu yaşayamaz. Daemon yeniden başlasa log konumları sayesinde çift sayım olmaz.
- **Uygulama içi sohbet de sayılır** — LM Studio'nun kendi arayüzünden yapılan sohbetler HTTP API'sine uğramaz; bu araç motor seviyesi kayıtları okuduğu için onları da yakalar.

## Nasıl çalışır

Tek veri kaynağı LM Studio'nun yazdığı llama.cpp sunucu loglarıdır:

```
~/.lmstudio/apps/bionic/server-logs/YYYY-MM/YYYY-MM-DD.N.log
```

Ayrıştırıcı; her görevin `prompt eval time` ve `eval time` satırlarını (aynı görev anahtarıyla) birleştirir, llama.cpp'nin görev kimliklerini yeniden kullandığı yerlerde **nesil (generation) sayacı** ile çakışmayı engeller, modeli `load_model` satırından atar. Geriye dönük açılışta mevcut tüm logları okur.

> Not: `lms log stream` bilinçli olarak kullanılmaz — TCP bağlantısı kurulu görünürken olay göndermeyi bırakabildiği gözlemlendi (zombi bağlantı).

## Kurulum

```bash
# 1) counter.py'ı kalıcı bir yere koy
mkdir -p ~/lmstudio/token-counter && cp counter.py ~/lmstudio/token-counter/

# 2) systemd kullanıcı servisi
mkdir -p ~/.config/systemd/user
cp deploy/lmstudio-token-counter.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now lmstudio-token-counter.service

# 3) (opsiyonel) masaüstü kısayolu
cp deploy/lmstudio-token-sayac.desktop ~/.local/share/applications/

# 4) (opsiyonel) sohbet içi widget — panel adresini işaret eden bağımsız HTML
#    widget/token-sayac-widget.html
```

Gereksinim: Python 3.10+ (yalnızca standart kütüphane), çalışan LM Studio (Bionic).

## API

| Uç nokta | Açıklama |
|---|---|
| `GET /` | Canlı gösterge paneli (TR) |
| `GET /stats` | Tam durum JSON'u (CORS `*`) |
| `GET /stats?from=YYYY-MM-DD&to=YYYY-MM-DD` | Tarih aralığına göre süzülmüş görünüm |
| `POST /reset` | Sayaçları sıfırla (log konumları korunur) |

## Dosyalar

```
counter.py                        # daemon + ayrıştırıcı + HTTP sunucu
widget/token-sayac-widget.html    # herhangi bir sayfaya gömülebilir canlı widget
deploy/lmstudio-token-counter.service  # systemd kullanıcı birimi
deploy/lmstudio-token-sayac.desktop    # masaüstü kısayolu
state.json (gitignored)           # kalıcı sayaç durumu — çalışma anında oluşur
```

## Doğrulama

Geriye dönük sayım, loglardan bağımsız grep sayımıyla birebir eşleşecek şekilde doğrulanmıştır (14–18 Ekim arası: 559K+ üretilen token, gün ve model kırılımı dahil).

## ⭐ Projeyi destekle

Bu proje işinize yaradıysa, verdiğiniz **yıldız** başkalarının da onu bulmasını sağlar. Tek tık sürer ve bu projeyi sürdürmeye değip değmediğine dair aldığım en net sinyal budur.

[![GitHub stars](https://img.shields.io/github/stars/tekinaltun2025/token_dashboard?style=social)](https://github.com/tekinaltun2025/token_dashboard/stargazers)


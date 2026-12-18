# REVIEW.md

Otomatik review kuralları. Repo tek dosyalık bir GTM şablonu (`template.tpl`); testler yalnızca
GTM Template Editor'da çalışır, CI yok. Davranış iddiaları `template.tpl:satır` kanıtı ister.

## Important (bunlar PR'ı bloklar)

- **Pixel sözleşmesi `magfi-pixel-js` ile aynı kalmalı.** Burada davranış değişirse karşılığı
  `magfi-pixel-js/src/pixel.js`'te de değişmeli (tersi de geçerli); yalnız endpoint yolu farklıdır
  (`/gtm/` burada `template.tpl:154`, `/js/` orada). PR'da karşı değişiklik yoksa Important.
- **`mgfclid` formatı:** `mgf.1.{communityId}.{adsId}.{matchId}.{timestamp}.{random}`,
  `parseMgfclid()` (`template.tpl:281`); indeks 2/3/4 = community/ads/match (`:246-252`).
  services (üretim), share-service (linke gömme) ve iki pixel paylaşır; kayma dört repoda kırar.
- **4 çerez:** `mgfcid` (oturum, 30g), `mgfcid_cid` (30g, her ziyarette üzerine yazılır `:199`),
  `mgfcid_uid` ve `mgfcid_fcid` (365g, değer write-once, süre yenilenir `:201-223`). İsim, ömür veya
  yazma kuralı değişimi attribution'ı bozar.
- **Click id yoksa gönderim yok** (`:176-182`, PR #2). Organik ziyaretin pixel atması regresyondur.
- **Consent Mode v2:** `analytics_storage` kapalıyken pixel ve çerez yazılmaz (`:134-147`).
- **Olay modeli / sorgu parametreleri** (`:236-270`): tid, eid, et, sid, cid, url, ref, ts, uid,
  community_id, ads_id, match_id, fcid, fc_community_id, fc_ads_id, val, cur. Ekleme/çıkarma backend
  sözleşmesini değiştirir.
- **Sandbox JS sınırı:** `window`, `document`, global yok; yalnız `require()` API'leri. Kod ile
  `___WEB_PERMISSIONS___` (`:304`) birebir uyumlu olmalı (endpoint `:328`, çerez adları `:362-413`, `:449-452`).
- **WEB_PERMISSIONS değişikliği** (yeni endpoint/çerez/izin) GTM Gallery review'unu etkiler; PR
  açıklamasında açıkça belirtilmeli.
- **`metadata.yaml`:** sürümler yeni → eski sıralı (759e212); `template.tpl` değişen her PR'da en üste
  o değişikliğin commit SHA'sıyla yeni kayıt gerekir; SHA default branch'te var olan commit olmalı.

## Daha önce kırılan yerler

- Metadata sırası ve eksik son sürüm (759e212); organik ziyaretin izlenmesi (c683a8c).
- Davranış değişince `___TESTS___`'e senaryo eklenmeli (CONTRIBUTING). Testler CI'da koşmaz;
  reviewer senaryonun değişikliği gerçekten kapsadığını okuyarak doğrular.

## Skip

- `LICENSE`, `CHANGELOG.md` metin düzeni, `___INFO___` içindeki base64 `thumbnail`.
- Stil ve isimlendirme: Nit, en fazla 5 adet.

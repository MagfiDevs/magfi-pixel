# CLAUDE.md

## Genel Bakış

Magfi reklam tıklamalarını ve dönüşümleri (page_view, purchase, lead, sign_up, add_to_cart, custom)
sitenin GTM container'ından `events.magfiads.com`'a taşıyan Google Tag Manager Community Template.
Her şey tek dosyada: `template.tpl` (`___SECTION___` bölümleri). Build, paket yöneticisi ve bağımlılık yok.

`magfi-pixel-js` aynı sözleşmenin düz script versiyonudur. Burada davranış değişirse orada da değiştir
(ve tersi); sözleşmede tek fark endpoint yolu: `/gtm/` burada (`template.tpl:154`), `/js/` orada.
Sözleşme dışı kod farkları "Bilinen tuzaklar"da.

## Komutlar

Yok: derleme, lint veya CLI test koşucusu bulunmuyor. Testler `template.tpl` içindeki `___TESTS___`
bölümünde (`mock()`, `runCode()`, `assertThat()`) ve yalnızca GTM Template Editor'da koşar: şablonu
Import et, **Tests** sekmesinde Run. Düzenleme ve gerçek container testi adımları için
`CONTRIBUTING.md` "Development setup". Bu yüzden `verify.sh` ve CI yok.

## Mimari

- **Akış** (`executeTag()`, `:149`): consent kontrolü → click id (URL'den ya da `_cid` çerezinden) →
  yoksa çık → oturum/uid/fcid çerezleri → sorgu parametreleriyle `sendPixel`.
- **Endpoint:** `https://events.magfiads.com/gtm/api/v1/events` (`:154`). `send_pixel` izni sadece
  `https://events.magfiads.com/gtm/*` için (`:328`); endpoint değişirse ikisi birlikte değişir.
- **Sorgu parametreleri** (`:236-270`): `tid, eid, et, sid, cid, url, ref, ts, uid`; click id
  çözülebiliyorsa `community_id, ads_id, match_id`; first-touch varsa `fcid, fc_community_id, fc_ads_id`;
  doluysa `val, cur`. `url` ve `ref` yalnızca host+path (query yok). `Custom event` seçilince `et`
  alanına `customEventName` yazılır (`:152`).
- **`mgfclid`:** `mgf.1.{communityId}.{adsId}.{matchId}.{timestamp}.{random}`; `parseMgfclid()`
  (`:281`) noktadan böler, indeks 2/3/4 = community/ads/match. `magfi-services` üretir, `magfi-share-service`
  linke gömer, iki pixel ayrıştırır; format değişikliği dört depoda koordinasyon ister.
- **Çerezler** (`setTrackingCookie`, `:294`: `domain: 'auto'`, `path: '/'`, `secure`, `SameSite=Lax`):

  | Çerez | Ömür | Kural |
  |---|---|---|
  | `mgfcid` | `cookieDays` (30g) | URL'de yeni click id varsa ya da çerez yoksa yeni oturum (`:193`) |
  | `mgfcid_cid` | `cookieDays` (30g) | Her ziyarette güncel click id ile üzerine yazılır (`:199`) |
  | `mgfcid_uid` | 365g | Değer write-once, her ziyarette süre yenilenir (`:201-211`) |
  | `mgfcid_fcid` | 365g | Değer write-once (ilk click id), süre yenilenir (`:213-223`) |

- **Click id yoksa gönderim yok** (`:176-182`, PR #2): ne URL'de `mgfclid` ne `_cid` çerezi varsa
  pixel atılmaz, `gtmOnSuccess()` çağrılıp çıkılır. Organik ziyaret izlenmez.
- **Consent Mode v2** (`:134-147`): `analytics_storage` verilmemişse hiçbir şey yazılmaz/gönderilmez;
  `gtmOnSuccess()` hemen çağrılır (GTM timeout göstermesin) ve consent listener verilince `executeTag()` çalışır.

## Konvansiyonlar

- Sandbox JS: `window`, `document` ve global yok; her şey `require()` ile alınan API'lerden
  (`:119-130`). Mutable yerel için `var`, `const` import/config için; yardımcı fonksiyonlar dosya
  sonunda. Ayrıntı `CONTRIBUTING.md` "Code style".
- Kodda kullanılan her API için `___WEB_PERMISSIONS___` (`:304`) güncel olmalı. Yeni çerez adı
  `set_cookies` (`:340`) ve `get_cookies` (`:430`) listelerine birlikte eklenir. Yeni izin/endpoint/çerez
  GTM Gallery review'unu etkiler; PR açıklamasında belirt (`CONTRIBUTING.md`).
- Davranış değişikliğine `___TESTS___` senaryosu ekle (şu an 7 senaryo, `:559-804`).
- Yayın: `metadata.yaml` sürümleri yeni → eski sıralı (759e212); sıra bozulursa Gallery reddeder.
  `template.tpl` değişince en üste o commit SHA'sıyla kayıt ekle. Adımlar `CONTRIBUTING.md` "Releasing";
  Gallery kurulum akışı `README.md`.
- Template alanları ve help metinleri İngilizce (Gallery style guide, 3ad99a6).

## Bilinen tuzaklar

- **`cookieName` değiştirilemez gibi davranır:** izinler yalnızca `mgfcid`, `mgfcid_cid`, `mgfcid_uid`,
  `mgfcid_fcid` adlarına açık (`:362-413`, `:449-452`); başka isim girilirse çerez okuma/yazma sandbox'ta
  reddedilir. `cookieDays` sadece oturum ve `_cid` çerezlerini etkiler; uid/fcid 365 gün sabit.
- **Para birimi varsayılanı `TRY`** (`:85`): `eventCurrency` boş bırakılmazsa her olayda `cur=TRY` gider.
- **pixel-js ile bilinen farklar** (sözleşme dışı, değiştirirken dikkat): burada `url` host+path, orada
  tam `href`; burada `src=pixel` ve `custom_name` yok; burada oturum/uid `s_…`/`u_…` biçimli ve uid/fcid
  süresi her ziyarette yenilenir, orada rastgele base36 ve yenilenmez; burada `secure` bayrağı var, orada yok;
  `parseMgfclid` orada `mgf` önekini doğrular, burada doğrulamaz.
- Consent sonradan verilirse listener her `granted` olayında `executeTag()` çalıştırır; ilk çağrıdan
  sonra kaldırılmaz (`:137-141`), `gtmOnSuccess()` iki kez tetiklenebilir.

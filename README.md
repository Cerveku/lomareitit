# Lomareitit

Lomareissun suunnittelu: kirjaa löytämäsi lennot, junat ja bussit, katso niistä syntyvä
reittiverkko ja laske koko reissun hinta majoituksineen ja ruokineen.

Sama sivu (`www/index.html`) toimii kahdessa paikassa:

- **Android-sovelluksena** (Capacitor). Tiedot tallentuvat vain puhelimeen (Preferences).
- **Verkkosovelluksena** claude.ai:ssa. Tiedot tallentuvat artefaktin tietokantaan.

Sivu valitsee tallennuksen itse. Tiedot siirretään näiden välillä **Tietojen siirto** -osiossa
JSON-tiedostona (`"format": "lomareitit", "version": 1`): Vie tai Kopioi toisessa, Tuo toisessa.
Tuonti yhdistää: yhteydet ja reitit tunnisteen mukaan, paikat koodin mukaan.

## APK

GitHub Actions (`.github/workflows/android.yml`) rakentaa APK:n jokaisesta mainiin tulevasta
muutoksesta ja julkaisee sen Releases-sivulle. Lataa APK puhelimella ja salli asennus
tuntemattomasta lähteestä.

Päivitys asentuu vanhan päälle (ja tiedot säilyvät) vain, jos jokainen versio on allekirjoitettu
samalla avaimella. Avain on kansiossa `signing/` (omistajan päätös: henkilökohtainen sovellus).
Jos haluat siirtää sen pois koodista, aseta repon Actions-salaisuudet, joita koonti käyttää ensisijaisesti:

| Salaisuus | Sisältö |
|---|---|
| `LOMAREITIT_KEYSTORE_B64` | avaintiedosto base64-muodossa |
| `LOMAREITIT_STORE_PASSWORD` | avaintiedoston salasana |

Uuden avaimen luonti (säilytä tiedosto ja salasana itselläsi; ilman niitä et voi enää päivittää):

```bash
keytool -genkeypair -keystore lomareitit.jks -alias lomareitit -keyalg RSA -keysize 4096 -validity 36500 -dname "CN=Lomareitit"
base64 -w0 lomareitit.jks   # → LOMAREITIT_KEYSTORE_B64
```

## Kehitys

```bash
npm ci                  # vaatii Node 24
npx cap sync android    # kopioi www/ Android-projektiin
```

Muokkaa vain `www/index.html`:ää. Versio on `package.json`issa; koontinumero tulee Actionsin ajonumerosta.

# Allekirjoitusavain

Allekirjoitusavain ei ole repossa. GitHub Actions lukee sen repon salaisuuksista
`LOMAREITIT_KEYSTORE_B64` ja `LOMAREITIT_STORE_PASSWORD`. Ilman niitä koonti pysähtyy virheeseen.

Säilytä sama avain: päivitys asentuu vanhan version päälle (ja tiedot säilyvät) vain,
jos jokainen versio on allekirjoitettu samalla avaimella.

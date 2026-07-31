# PCS RistoCloud — Download

Distribuzione pubblica di **PCS RistoCloud**, il gestionale per ristoranti che continua a
lavorare anche senza Internet.

Questo repository contiene **solo i file da scaricare**: il codice sorgente resta privato.

➡️ **Istruzioni complete e guidate: <https://pcs-ristocloud.vercel.app/download>**

## Cosa scaricare

| File | A cosa serve |
| --- | --- |
| `PCS-RistoCloud-Cassa-<versione>-setup.exe` | Cassa e server del ristorante, per il mini PC Windows |
| `PCS-RistoCloud-Cameriere-v<versione>-debug.apk` | App camerieri per Android (installazione manuale) |
| `PCS-RistoCloud-Cameriere-v<versione>-release-non-firmato.aab` | Bundle per Google Play, ancora da firmare |

Il **Kitchen Display** non si scarica: è servito dal mini PC stesso all'indirizzo
`http://<indirizzo-del-mini-pc>:4310/kds`, si apre dal browser del tablet di cucina.

## L'installer non è firmato digitalmente

Al primo avvio Windows mostra l'avviso **«Windows ha protetto il PC»**. Non è un errore e non è
un virus: è il comportamento normale con un programma privo di certificato. Seleziona
**«Ulteriori informazioni»** e poi **«Esegui comunque»**.

Ogni file è pubblicato insieme al proprio `.sha256` per verificarne l'integrità.

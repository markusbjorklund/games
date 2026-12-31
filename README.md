# Games

Små webbspel som körs direkt i webbläsaren, utan installation.

| Spel | Beskrivning | Spela |
|---|---|---|
| Nattbibliotekarien | Stephen Kings skurkar har rymt ur sina böcker. Ställ tillbaka dem innan dörren öppnas. | [Spela](https://markusbjorklund.com/games/nattbibliotekarien/) |
| Vuoden viimeinen kaljakävely | Årets sista ölpromenad i 3D. Drick sex öl på en snöig gata, svär på finska och ramla in i det nya året. | [Spela](https://markusbjorklund.com/games/kaljakavely/) |

## Teknik
HTML, CSS och JavaScript i en enda fil per spel, plus bild och ljudklipp där det behövs. 3D-grafik med [Three.js](https://threejs.org/). Musik och ljudeffekter skapas direkt i webbläsaren. Byggt med hjälp av Claude.

## Källor
**Nattbibliotekarien:** bokdata från [Stephen King API](https://stephen-king-api.onrender.com/).
Ett inofficiellt fanprojekt utan koppling till Stephen King.

**Vuoden viimeinen kaljakävely:** gubbens röst är gjord med talmotorn [Piper](https://github.com/OHF-Voice/piper1-gpl) och den finska rösten [Harri](https://huggingface.co/rhasspy/piper-voices/tree/main/fi/fi_FI/harri/medium), tränad på ett [CC0-licensierat röstmaterial](https://www.kaggle.com/bryanpark/finnish-single-speaker-speech-dataset).

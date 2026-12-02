# Liv i lägenheten – som app på mobilen

Den här mappen är spelet paketerat som en installerbar webbapp (PWA). När den ligger på en egen webbadress kan du lägga den på hemskärmen, spela offline och få notiser.

## Lägg upp den gratis på GitHub Pages

1. Logga in på github.com och skapa ett nytt repository, t.ex. `livet`. Det måste vara **Public** för gratis Pages.
2. Klicka **Add file → Upload files** och dra in alla filer i den här mappen: `index.html`, `manifest.json`, `sw.js`, `icon-192.png` och `icon-512.png`. Klicka **Commit changes**.
3. Gå till **Settings → Pages**. Under *Build and deployment* väljer du **Deploy from a branch**, branch **main** och mapp **/(root)**. Spara.
4. Efter någon minut finns appen på `https://DITT-ANVÄNDARNAMN.github.io/livet/`.

## Installera på mobilen

- **Android (Chrome):** öppna adressen och tryck på menyn (⋮) → **Installera app** eller **Lägg till på startskärmen**.
- **iPhone (Safari):** öppna adressen, tryck **Dela** → **Lägg till på hemskärmen**. Notiser kräver iOS 16.4 eller nyare och att appen startas från hemskärmen.

Tryck sedan på **Slå på notiser** längst ner i appen.

## Bra att veta

- **Notiser** skickas när din människa blir hungrig, trött eller ensam, när ett barn gråter och när ett val väntar. De fungerar medan appen är igång i bakgrunden. När telefonen stänger ner appen helt kommer inga notiser, men allt som hänt räknas ut och visas när du öppnar den igen. Notiser som kommer även när appen är helt stängd kräver en push-server.
- **Sparning** sker på enheten. Vill du flytta din människa mellan dator och mobil: tryck **Flytta sparning** längst ner, kopiera koden och klistra in den på den andra enheten.
- **Uppdatera spelet:** ladda upp en ny `index.html` på samma sätt. Ändra gärna `livet-v1` till `livet-v2` i `sw.js` samtidigt, så hämtar alla den nya versionen direkt.

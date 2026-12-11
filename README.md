# Metodstöd energiplanering – skrivbordsprogram

Metodstöd för kommunal energiplanering och strategisk miljöbedömning, utvecklat av Energikontoret i Mälardalen
i projektet SUVERÄN. Programmet installeras lokalt på datorn i Windows. Energiplaner och miljökonsekvensbeskrivningar
som läses in analyseras bara på datorn och skickas inte till någon molntjänst. AI-funktionerna i webbversionen
finns inte i programmet.

## Installera

1. Öppna [senaste versionen](https://github.com/Energikontoret-i-Malardalen/metodstod-energiplanering/releases/latest).
2. Ladda ner `Metodstod-energiplanering-x.y.z-setup.exe` och kör den.
   - Programmet är inte digitalt signerat, så Windows kan visa en varning (*Windows skyddade datorn*). Välj
     *Mer information → Kör ändå* om filen kommer från den här sidan.
3. Programmet uppdaterar sig självt: en ny version hämtas i bakgrunden och installeras när du stänger programmet.

`…-portable.exe` kan köras utan installation, men uppdateras inte automatiskt.

## Om det här repot

Repot innehåller bara de färdiga programfilerna (under *Releases*). De publiceras automatiskt när programmet byggs.
Varje release innehåller `latest.yml` med filernas kontrollsummor (sha512), som programmet kontrollerar innan en
uppdatering installeras.

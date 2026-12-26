JOP CDP Přerov – Android obal prototypu 0.1

CO JE UVNITŘ
- Android projekt s jednoduchou nativní aktivitou WebView.
- Simulátor je v app/src/main/assets/index.html.
- Aplikace se spouští na šířku a funguje offline.
- Připravený GitHub Actions workflow automaticky sestaví APK v cloudu.

JAK ZÍSKAT APK PŘES TELEFON (BEZ PC)
1. Na telefonu otevři https://github.com a přihlas se nebo si vytvoř účet.
2. Vytvoř nový veřejný nebo soukromý repozitář, například JOP-CDP-Prerov.
3. Nahraj do něj obsah této složky projektu včetně skryté složky .github/workflows/build-apk.yml.
   Důležité: nenahrávej pouze ZIP jako jeden soubor; GitHub musí vidět soubory projektu a workflow.
4. Po nahrání otevři v repozitáři kartu Actions. Pokud se zobrazí výzva, povol Actions.
5. Vyber workflow „Build Android APK“ a klepni na „Run workflow“ (případně se sestavení spustí automaticky po nahrání do větve main).
6. Počkej, až běh skončí zelenou fajfkou. Otevři dokončený běh a dole v části Artifacts stáhni „JOP-CDP-Prerov-APK“.
7. ZIP s APK otevři v telefonu, rozbal ho a nainstaluj app-debug.apk. Android může požádat o povolení instalace z tohoto zdroje.

POZNÁMKA K NAHRÁVÁNÍ Z ANDROIDA
GitHub mobilní web neumí vždy pohodlně nahrát celou složku včetně skrytých souborů. Pokud se ti nedaří zachovat cesty souborů, napiš, na kterém kroku jsi; navedu tě podle obrazovky. Workflow musí být přesně v cestě .github/workflows/build-apk.yml.

BEZPEČNOST A OMEZENÍ
Jde o výukový/herní prototyp s modelovým kolejištěm, nikoliv o systém Správy železnic.
Není určen k řízení skutečného provozu. APK bude debug sestavení, nikoliv podepsaná
produkční aplikace distribuovaná přes Google Play.

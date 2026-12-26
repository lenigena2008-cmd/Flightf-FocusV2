# FocusFlight v2

Application Android de concentration basée sur la simulation de vol (**Kotlin 1.9.24**, **Jetpack Compose**, **Gradle 8.7**, **JDK 17**).

## Nouveautés & recommandations intégrées
- **Interface 100 % en français**, thème sombre chaleureux (`BgDark = #0E1117`, `AccentBlue = #6B9EFF`) et écran d'embarquement accueillant.
- **Noms complets des villes avec leurs abréviations IATA** affichés partout (ex. `Bruxelles (BRU)`, `Paris (CDG)`, `Tokyo (HND)`).
- **42 aéroports mondiaux** répartis sur tous les continents (Europe, Amérique du Nord, Amérique du Sud, Asie, Moyen-Orient, Afrique, Océanie) avec filtres et recherche.
- **3 modes immersifs** en vol :
  - **Hublot** : aile, réacteur, feu de navigation, nuages parallaxe, ciel dégradé propre (sans surcharge d'étoiles) et **monuments reconnaissables** au décollage et à l'atterrissage (Atomium, Tour Eiffel, Big Ben, Colisée, Statue de la Liberté, Golden Gate, Mont Fuji & Tokyo Tower, Pyramides, Burj Khalifa, Opéra de Sydney, etc.).
  - **Cabine Mii** : cabine chaleureuse avec passagers style **Mii** personnalisables (coiffure, teint, tenue, lunettes/casque/livre/PC) et **choix explicite entre regarder par le hublot ou rester assis dans la cabine**.
  - **Carte hors ligne détaillée** : **globe orthodromique 3D** interactif (glisser pour tourner, zoom +/-) + bascule **Planisphère**, contours continentaux embarqués localement et trajectoire grand cercle.
- **Passeport & cachets authentiques** : couverture cuir + pages crème, tampons d'immigration variés (rectangle arrondi, ovale, octogone, hexagone, double cercle, bouclier) générés automatiquement à l'atterrissage avec animation de tampon.
- **Onglet Statistiques** : KPIs (temps total, distance, pays visités, série et taux de réussite), graphique des 7 derniers jours, répartition par continent, badges de pilote et historique des vols.
- **Audio de cabine hors ligne** (`CabinSoundPlayer`) : bruit rose synthétisé + ronronnement turbine modulé selon la phase + carillon doux.
- **Blocage d'applications & Ne pas déranger** (`FlightBlockerService`) : `UsageStatsManager` avec correctif de compatibilité **AppOpsManager API 26–28** (`checkOpNoThrow` vs `unsafeCheckOpNoThrow`), service premier plan `specialUse` conforme Android 14–16.
- **Vitesse de simulation ajustée** (`1× Réel`, `5× Rapide`, `20× Démo`, `60× Express`) sans dérive temporelle (`SystemClock.elapsedRealtime()`).

## Compiler l'APK avec GitHub Actions
1. Créez un dépôt GitHub et envoyez tout le contenu de ce dossier à la racine du dépôt.
2. Ouvrez l'onglet **Actions** → workflow **Build FocusFlight APK** (lancé automatiquement sur push ou via *Run workflow*).
3. Une fois le build terminé, téléchargez l'artefact **`FocusFlight-v2-debug-apk`** (`app-debug.apk`).

*(Aucun fichier `gradle-wrapper.jar` requis pour GitHub Actions : le workflow utilise `gradle/actions/setup-gradle@v4` avec Gradle 8.7 et JDK 17.)*

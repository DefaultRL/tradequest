# 🎯 TradeQuest · Mon Desk Trading

[![Ouvrir TradeQuest Desk](https://img.shields.io/badge/🚀_ACCÉDER_AU_DESK_LIVE-defaultrl.github.io%2Ftradequest-2ee59d?style=for-the-badge)](https://defaultrl.github.io/tradequest/)

> 🌐 **Application en ligne (24h/24) :** **[https://defaultrl.github.io/tradequest/](https://defaultrl.github.io/tradequest/)**

**TradeQuest Desk** est un terminal d'aide à la décision et d'exécution dédié au trading de session sur Bitcoin (`BTCUSDT` et autres paires Spot/Perp), conçu dans un fichier HTML unique, **100 % autonome (zéro serveur, zéro dépendance externe)** et pensé pour tenir sur un seul écran sans défilement.

Il automatise la lecture de confluence institutionnelle (**Session Strategy** calée sur l'heure de Paris), propose des entrées **Ordre Limit anti-FOMO** sur **FVG** (et **OTE Fibonacci** en 2e option), intègre la détection **OPR London & New York** (Scénarios A et B avec resets horaires stricts), cartographie les **murs d'ordres Whales sur** $\pm$ **10 000 USD** et embarque un **moteur de backtest jusqu'à 30 000 bougies** avec suggestions d'optimisation.

## ✨ Fonctionnalités Principales

* **Cockpit Zéro-Scroll & Redimensionnable :** interface sombre ou claire à deux panneaux séparés par des poignées glissantes (largeur des signaux et hauteur du ticket ajustables et mémorisées).

* **Double Moteur Temps Réel (Anti-Ban IP `-1003`) :**

  * **Mode `WS Live` (par défaut) :** flux WebSocket multiplexés Spot + Futures consommant **0 point de quota REST**, couplés à un cache local `IndexedDB` pour recharger la page instantanément.

  * **Mode `REST` :** scanner HTTP classique à la demande conservé avec bouclier anti-ban automatique et bascule multi-exchange de secours.

* **Graphique `<canvas>` Haute Précision (façon TradingView) :** zoom molette ancré sous le curseur, navigation horizontale dans le passé, étirement vertical de l'axe des prix, réticule OHLC et filtres de couches individuels (`Position`, `FVG`, `OTE`, `OPR`, `Asie`, `Swings`, `PDH/PDL`, `SMA200`, `Whales`, `Textes`).

* **Ticket d'Ordre Calibré au Risque :** calcul instantané du prix d'entrée Limit (arrondi à 10 USD), du Stop Loss structurel, du Take Profit et de la taille exacte du lot en BTC selon ton capital et ton levier.

* **Radar Whales (**$\pm$ **10 000 USD) & Funding 8h :** agrégation multi-carnets (Spot + Perp + Deep Book USD) filtrée par paliers psychologiques ronds (100 USD à 2 000 USD), courbe de profondeur cumulée et flux Taker/CVD (affichés à titre purement informatif, hors vote).

* **Backtest Walk-Forward & Auto-Optimiseur :** simulation chronologique sans biais de lecture du futur jusqu'à 30 000 bougies avec encart de suggestions automatiques applicables en un clic.

## 🆕 Nouveautés v2.1 (23/12/2026)

* **Affichage mobile retravaillé :** barre du haut compacte (paire, unités de temps, `WS`), texte d'aide qui ne déborde plus, bouton `Scanner REST` masqué en mode `WS Live`.
* **Rappel discret des règles de gestion** (sessions, jour, risque) dans les onglets **Signaux** et **Journal**, sans aucun blocage.
* **Stop Loss minimum de 0,5 %** du prix d'entrée (le lot est recalculé).
* **Alertes (notifications)** : setup validé, prix proche de l'entrée, rappel des règles et **changement de biais**.
* **Installable sur l'écran d'accueil** (PWA) tout en restant **un seul fichier `index.html`** : manifeste et icône sont intégrés au fichier.

## 🧠 Règles de la Stratégie (Session Strategy · Fuseau `Europe/Paris`)

Toutes les heures et clôtures journalières sont verrouillées sur le fuseau horaire français (`Europe/Paris`, gestion automatique heure d'hiver `UTC+1` / heure d'été `UTC+2`).

### Les 5 Conditions de Confluence

À chaque mise à jour, le moteur évalue 5 critères directionnels indépendants (visualisés sous forme d'anneau à 5 segments et de liste détaillée) :

| \# | Condition | Paramétrage | Règle de validation |
| :--- | :--- | :--- | :--- |
| **1** | **SMA 200** | **Verrouillée en `30m`** | Prix $>$ SMA 200 (`30m`) = **Long** · Prix $<$ SMA 200 (`30m`) = **Short** (quelle que soit l'unité de temps affichée). |
| **2** | **Daily Bias (TFO)** | Bougies `1d` closes | Compare la clôture d'hier ($J-1$) au haut/bas d'avant-hier ($J-2$) pour déterminer si le marché cible **PDH** (haut d'hier) ou **PDL** (bas d'hier). |
| **3** | **Jour de Paris** | Ouverture à `00h00 FR` | Compare le prix actuel au prix d'ouverture de minuit à Paris (bougie du jour haussière ou baissière). |
| **4** | **Sweep Asie** | **Verrouillée `00h00-08h00 FR`** | Passage sous le bas d'Asie après `08h00` suivi d'une réintégration au-dessus = **Long** (et inversement sur le haut d'Asie = **Short**). |
| **5** | **Signal OPR (LDN / NY)** | **LDN `09h45-10h00` (Reset `13h00`)** <br> **NY `15h30-15h45` (Reset `23h00`)** | Valide **Scénario A** (clôture hors de l'OPR) ou **Scénario B** (mèche de Sweep hors OPR suivie d'une clôture réintégrée). |

### Fonctionnement Détaillé de l'OPR (Opening Price Range)

L'outil isole les 15 premières minutes d'ouverture institutionnelle européenne et américaine (y compris lorsque tu consultes le graphique en `30m`, `1h` ou `4h` grâce au flux `15m` lu en arrière-plan) :

* **Scénarios validés sur bougies clôturées :**
  * **Scénario A (*OPR Breakout*) :** une bougie clôture franchement au-dessus de l'`OPR High` (**Long**) ou en dessous de l'`OPR Low` (**Short**).
  * **Scénario B (*OPR Sweep / Judas*) :** une mèche chasse la liquidité sous l'`OPR Low` puis la bougie clôture de nouveau à l'intérieur du range (**Long**), ou inversement au-dessus de l'`OPR High` (**Short**).

* **Chronologie quotidienne et Resets stricts (heure de Paris) :**

| Plage horaire (Paris FR) | État de la condition n°5 (`OPR`) | Comportement sur le Desk & en Backtest |
| :--- | :--- | :--- |
| **`00h00 - 09h45`** | **Neutre** (*Attente OPR London*) | Seuls les setups alignant déjà les 4 autres critères (`4/4`) peuvent valider le `4/5`. |
| **`09h45 - 10h00`** | **Neutre** (*Formation OPR London*) | Phase d'observation de 15 min : construction des bornes `OPR High`, `OPR Low` et `OPR Mid`. |
| **`10h00 - 13h00`** | **OPR London Actif** | Évaluation en direct des **Scénarios A & B** (tracé indigo sur le graphique). |
| **`13h00 - 15h30`** | **Neutre (Reset London à `13h00`)** | Remise à zéro automatique du vote OPR et arrêt du tracé London à `13h00` pile. |
| **`15h30 - 15h45`** | **Neutre** (*Formation OPR NY*) | Phase d'observation des 15 premières minutes d'ouverture de Wall Street. |
| **`15h45 - 23h00`** | **OPR NY Actif** | Évaluation en direct des **Scénarios A & B** (tracé orange sur le graphique). |
| **`23h00 - 00h00`** | **Neutre (Reset NY à `23h00`)** | Remise à zéro automatique du vote OPR et arrêt du tracé NY à `23h00` pile. |

### Validation Stricte ($\ge$ 4/5 minimum)

* Un setup n'est validé que si **au moins 4 conditions sur 5** pointent dans la même direction, avec alignement sur la SMA 200 (`30m`), présence d'une zone d'entrée valide et ratio rendement/risque suffisant.

* En dessous de 4/5, le Desk passe automatiquement en statut **`EN ATTENTE`** en indiquant précisément les critères manquants pour éviter tout trade impulsif.

## 🎯 Prise de Position & Gestion du Risque

L'outil interdit les entrées au marché pour éliminer le FOMO : toutes les entrées sont des **Ordres Limit** arrondis à la dizaine de dollars la plus proche (10 USD).

### Hiérarchie des 2 Options d'Entrée

1. **`1A. Entrée FVG` (Prioritaire par défaut) :**

   * Sélectionnée automatiquement à chaque analyse.

   * Placée sur le haut de la dernière *Fair Value Gap* d'impulsion haussière non comblée en Long (ou le bas en Short), exigeant un corps d'impulsion franc ($\ge 0.35 \times \text{ATR}_{14}$).

2. **`1B. Option OTE` (2e option d'entrée non prioritaire) :**

   * Calculée sur la zone *Optimal Trade Entry* de Fibonacci (61,8 % à 79 %, niveau optimal à 70,5 %) de la jambe d'impulsion active.

   * Affichée en ligne pointillée secondaire sur le graphique ; un clic sur la carte `1B` permet de basculer volontairement le ticket et le calcul de lot sur cette seconde option.

### Stop Loss, Take Profit & Taille de Lot

* **Swings Dynamiques :** le **Stop Loss** et le **Take Profit** s'adaptent automatiquement aux derniers *Swing Low* et *Swing High* majeurs non cassés de l'unité de temps choisie (`5m`, `15m`, `30m`, `1h`, `4h`), avec un coussin de sécurité de $0.12 \times \text{ATR}_{14}$ sur le Stop Loss pour éviter les chasses de mèches.

* **Calculateur de Position :** la quantité de BTC ($Q_{\text{BTC}}$) à engager est ajustée selon ton capital $C$, ton pourcentage de risque $r$, ton levier maximal $L_{\max}$, le prix d'entrée $E$ et le Stop Loss $S$ :

$$
R_{\text{eff}} = \min\left(C \times \frac{r}{100},\; \frac{C \times L_{\max}}{E} \times \vert{}E - S\vert{}\right)
$$

$$
Q_{\text{BTC}} = \frac{R_{\text{eff}}}{\vert{}E - S\vert{}} \qquad \text{et} \qquad \text{RR} = \frac{\vert{}TP - E\vert{}}{\vert{}E - S\vert{}}
$$

* Chaque carte du ticket (`1A`, `1B`, `SL`, `TP`, `Lot`) copie sa valeur exacte dans le presse-papiers en un clic.

* **Stop Loss minimum de 0,5 % :** si le Stop Loss structurel est plus serré que 0,5 % du prix d'entrée, il est automatiquement élargi à 0,5 % et le lot est recalculé en conséquence. La carte `SL` l'indique (`Élargi à 0,5 % mini du prix`). Le tracé du graphique reste celui du swing d'origine.

## 🛡️ Règles de Gestion : rappel discret (sans blocage)

Un petit encart gris, sous les 5 conditions et en haut du Journal, rappelle tes règles et affiche où tu en es. **Il ne bloque jamais** la validation d'un ordre : la décision reste la tienne. Quand une limite est atteinte, la ligne passe en orange avec le motif.

| Règle | Valeur |
| :--- | :--- |
| Fin de session après | **2 gains**, ou **2 stops**, ou **3 trades** |
| Trades max par jour | **4** |
| Perte max du jour | **-4 %** du capital de début de journée |
| Risque par trade (référence) | **≤ 2 %** (l'encart le signale au-dessus, sans changer ta valeur) |
| Stop Loss minimum | **0,5 %** du prix d'entrée |

* **Découpage des sessions (heure de Paris) :** Asie avant `08h00`, Londres de `08h00` à `14h30`, New York à partir de `14h30`.
* **Comptage :** il s'appuie sur ton Journal. Un trade compte dès qu'il est enregistré ; marque-le `TP`, `SL` ou `BE` pour qu'il compte comme gain, stop ou neutre. Le `BE` ne compte ni comme gain ni comme stop.
* **Valeur du risque par trade :** elle reste celle que tu as saisie dans `💼 Capital & Gestion du risque` ; l'application ne la modifie pas.

## 🐋 Microstructure : Radar Whales ($\pm$ 10 000 USD) & Funding

Ces deux modules sont **strictement informatifs** : ils n'influencent jamais le score des 5 conditions.

* **Radar Ordres Whales sur** $\pm$ **10 000 USD :**

  * Fusionne la liquidité **Binance Spot** (`USDT`, `USDC`, `FDUSD`), **Binance Futures** (`USD-M`, `COIN-M`) et un flux **Deep Book USD** pour couvrir un corridor réel de -10 000 USD à +10 000 USD autour du prix actuel.

  * Regroupe tous les ordres par paliers ronds sans bruit (100 USD, 250 USD, 500 USD par défaut, 1 000 USD, 2 000 USD).

  * Affiche le **Spread** (en USD et en bps), le **Delta Net** (en BTC et en millions USD), le **Flux Taker / CVD** sur les 1 000 derniers trades exécutés, 4 jauges de déséquilibre ($\pm$ 1 000 USD, $\pm$ 2 500 USD, $\pm$ 5 000 USD, $\pm$ 10 000 USD), une courbe de profondeur cumulée et des badges de confluence (`FVG`, `OTE`, `TP`, `SL`) si un mur institutionnel protège ton niveau.

* **Funding Rate 8h :**

  * Indique en direct le taux de financement des contrats perpétuels, l'heure française du prochain règlement et l'état du levier ambiant (*Sain*, *Euphorie Long* si $> +0.03\,\%$, ou *Shorts majoritaires* si $< -0.005\,\%$).

## 📊 Backtest Walk-Forward & Auto-Optimiseur

L'onglet **Backtest** évalue objectivement la stratégie dans le passé sur l'unité de temps choisie :

* **Jusqu'à 30 000 bougies d'historique :** pagination automatique par blocs de 1 000 bougies sur l'API Binance (1 000, 3 000, 5 000, 10 000, 20 000 ou 30 000 bougies) avec recalcul continu de la SMA 200 (`30m`) et de la précision OPR `15m`.

* **Zéro biais sur le futur (*No Look-Ahead*) & Resets OPR respectés :**

  * À chaque bougie $i$, seuls les prix passés ($\le i$) sont connus.

  * Un ordre Limit en attente est annulé si le prix atteint le `TP`, casse le `SL` avant exécution, dépasse sa durée d'expiration (16 bougies par défaut), ou **atteint l'heure de Reset OPR (`13h00` pour London / `23h00` pour NY)** lorsque la validité du setup reposait sur le vote OPR.

  * Priorité pessimiste : si une bougie touche à la fois le `SL` et le `TP`, une perte ($-1\text{R}$) est systématiquement comptabilisée.

* **Filtres OPR & Encart Suggestions d'Optimisation :**

  * Permet de comparer en un clic les modes `OPR: Libre (A+B)`, `OPR Obligatoire (A+B)`, `OPR Scénario A seul` (*Breakout*) et `OPR Scénario B seul` (*Sweep*), avec affichage séparé des performances `OPR A` et `OPR B`.

  * Teste en arrière-plan plusieurs variantes (`Break-Even à +1R`, `SMA 200 obligatoire`, `Score 5/5`, `Filtres OPR`, `RR minimum`, `Expiration courte`, `Long/Short`) et propose les 3 meilleures améliorations chiffrées applicables en un clic.

* **Inspection Visuelle :** cliquer sur n'importe quel trade historique centre automatiquement le graphique principal sur ce setup passé avec son tracé `Entrée / SL / TP`.

## 📡 Architecture Réseau : `WS Live` vs `REST`

Pour éviter les blocages temporaires d'IP par Binance (`HTTP 418 / 429`, code `-1003 : Way too much request weight used`), l'application laisse le choix entre deux modes dans la barre supérieure :

| Mode | Quota REST utilisé | Fonctionnement |
| :--- | :--- | :--- |
| **`WS Live` (Défaut)** | **0 weight** en continu | Charge instantanément le cache `IndexedDB` local au démarrage, complète uniquement les quelques bougies manquantes (`weight = 1`), puis écoute en direct les flux WebSocket `@kline`, `@depth20`, `@aggTrade` et `@markPrice@1s`. |
| **`REST` (Manuel)** | À la demande | Coupe les WebSockets et exécute un scan HTTP complet uniquement lorsque tu cliques sur le bouton `Scanner REST`. |

En cas de détection d'un code `-1003`, un bouclier met automatiquement en pause les requêtes REST vers l'hôte concerné jusqu'à l'expiration exacte du ban, affiche un bandeau d'information avec l'heure de reprise et bascule sur le flux WebSocket ainsi que sur des bougies publiques de secours (`Bybit` / `Bitfinex`) ou l'import manuel `JSON`.

## 🔔 Alertes (notifications)

Active-les dans **☰ → `Alertes`** (ou dans la fenêtre `💼 Capital & Gestion du risque`). Le navigateur demande l'autorisation une seule fois.

| Alerte | Déclenchement |
| :--- | :--- |
| **Setup validé** | Score atteint, entrée valide et RR suffisant : message avec `Limit`, `SL`, `TP`, `RR` et lot. Une seule fois par niveau d'entrée (pause de 30 min). |
| **Prix proche de l'entrée** | Le prix est à moins de 0,15 % du `Limit` d'un setup validé. |
| **Changement de biais** | Le biais (Long / Short / Neutre, selon la majorité des 5 conditions) change. Notification **silencieuse** qui détaille les conditions qui ont basculé (ex. `SMA 200 ▲→▼`). Pause de 5 min par biais pour éviter les rafales. Le dernier changement du jour est aussi noté dans l'onglet Signaux. |
| **Rappel de règles** | Une limite de session ou de jour est atteinte (simple rappel, rien n'est bloqué). |

**Limites à connaître**

* Les alertes sont **locales** : elles ne partent que **tant que l'application est ouverte**. iOS suspend les pages web en arrière-plan, donc rien n'arrive app fermée.
* Sur **iPhone**, les notifications web ne sont proposées que si l'app est **installée sur l'écran d'accueil** (voir ci-dessous), sous iOS 16.4 ou plus récent.
* Selon le navigateur, il peut être nécessaire d'ajouter le fichier optionnel **`sw.js`** à la racine du dépôt (voir Installation). Sans lui, l'app fonctionne normalement mais les notifications peuvent ne pas s'afficher sur iOS.
* Des alertes **app fermée** demanderaient un petit serveur d'envoi (non inclus).

## 📱 Mobile & Installation sur l'écran d'accueil (PWA)

* **Navigation du bas à 5 vues :** `Graphe`, `Ordre`, `Signaux`, `Backtest`, `Journal`. Une barre rapide sous le graphique affiche signal, `1A`, `1B`, `SL`, `TP` et lot ; un appui copie la valeur.
* **Paysage :** passage automatique en mode graphique plein écran avec ticket compact.
* **Installer l'application sur iPhone :** ouvre `https://defaultrl.github.io/tradequest/` dans **Safari**, puis `Partager` → `Sur l'écran d'accueil`. Ouvre ensuite l'app depuis son icône : elle s'affiche en plein écran, sans barre Safari.
* **Mise à jour :** remplace `index.html` dans le dépôt ; le navigateur récupère la nouvelle version au prochain chargement.

## 🖱️ Raccourcis & Contrôles du Graphique

* **Molette souris / Pincement tactile :** zoomer et dézoomer exactement à l'emplacement du curseur.

* **Clic-glisser sur le graphique :** naviguer horizontalement dans l'historique des bougies.

* **Clic-glisser sur l'axe des prix (à droite) :** étirer ou compresser manuellement l'échelle verticale.

* **Bouton `10k` (**$\pm$ **10 000 USD) :** élargir l'axe vertical en un clic pour visualiser simultanément tous les murs Whales entre -10 000 USD et +10 000 USD.

* **Double-clic (ou bouton `Auto`) :** réinitialiser le cadrage automatique sur l'ordre actif.

* **Filtres de notations (barre du haut) :** activer ou masquer individuellement `Position`, `FVG`, `OTE (Opt.2)`, `Swings`, `PDH/PDL`, `Asie`, `OPR`, `SMA200`, `Whales`, `Textes`, ou basculer en graphique vierge via `Nu / Tout`.

## 🚀 Installation & Hébergement (GitHub Pages H24)

Aucune compilation ni installation de paquets (`npm`, `Python`, etc.) n'est requise.

### Fichiers du dépôt

| Fichier | Rôle | Obligatoire ? |
| :--- | :--- | :--- |
| `index.html` | **Toute l'application** (code, style, manifeste et icône intégrés) | **Oui** |
| `README.md` | Cette documentation | Non |
| `sw.js` | *Service worker* : cache hors-ligne et clic sur notification (peut être requis pour les notifications sur iOS) | Non |

L'application fonctionne **avec le seul `index.html`**, y compris sur GitHub Pages.

### Utilisation locale

1. Télécharge le fichier HTML principal (`TradeQuest-Desk-Simple-2026-v8.html`).

2. Ouvre-le simplement par double-clic dans n'importe quel navigateur moderne (Chrome, Brave, Edge, Firefox, Safari).

### Hébergement gratuit en ligne 24h/24 sur GitHub Pages

1. Renomme le fichier HTML en **`index.html`** (en minuscules).

2. Crée un nouveau dépôt **Public** sur GitHub (ex. `tradequest`).

3. Dépose **`index.html`** (et, si tu veux les notifications sur iOS, `sw.js`) ainsi que ce fichier **`README.md`** à la racine du dépôt puis valide via **Commit changes**.

4. Ouvre **Settings > Pages**, sélectionne la branche **`main`** (`/ (root)`) sous *Build and deployment*, puis clique sur **Save**.

5. Ton Desk est accessible 24h/24 en HTTPS à l'adresse :
   `https://defaultrl.github.io/tradequest/`

## 🔒 Confidentialité & Avertissement

* **Stockage 100 % local :** ton capital, tes paramètres de risque, ton journal de trades et ton cache de marché sont enregistrés exclusivement dans le navigateur de ton appareil (`localStorage` et `IndexedDB`). Aucune donnée personnelle n'est envoyée vers un serveur tiers ni visible sur GitHub.

* **Avertissement sur les risques :** cet outil est un support technique d'analyse et de gestion du risque à vocation éducative et informative. Il ne constitue en aucun cas un conseil en investissement financier. Le trading de crypto-actifs avec effet de levier comporte un risque élevé de perte en capital.

<div align="center">

# ♞ Chess Bot

**Chaque coup a une raison.**<br>
Jouer contre Stockfish, comprendre ses erreurs et progresser aux échecs, en français, directement dans le navigateur.

[![Déploiement](https://github.com/GuillBla/chess-bot/actions/workflows/deploy.yml/badge.svg)](https://github.com/GuillBla/chess-bot/actions/workflows/deploy.yml)
![React 18](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Stockfish 17.1](https://img.shields.io/badge/Stockfish-17.1_WASM-b27c4e)
[![Licence GPLv3](https://img.shields.io/badge/licence-GPLv3-3a2a20)](LICENSE)

### [▶ Essayer en ligne](https://guillbla.github.io/chess-bot/)

<img src="docs/media/accueil.gif" width="860" alt="Page d’accueil : la partie de l’Opéra de Morphy se rejoue toute seule, coups commentés, jusqu’au mat">

</div>

Un moteur d'échecs donne le meilleur coup, rarement la raison. Chess Bot traduit l'analyse de Stockfish en phrases claires : menaces, tactiques, structure, plan. Il vise les joueurs qui veulent dépasser 1200 Elo.

**Gratuit, sans compte, sans clé API et sans IA générative** : le moteur tourne dans ton navigateur et les explications sont produites par des règles.

## Sommaire

[Jouer](#jouer) · [Analyser](#analyser) · [Ouvertures](#ouvertures) · [Professeur](#professeur) · [Moteurs](#moteurs) · [Statistiques](#statistiques) · [Thème sombre et mobile](#thème-sombre-et-mobile) · [Lancer en local](#lancer-en-local)

## Jouer

Affronte Stockfish, réglable de 400 à 3000 Elo. Bloqué ? **Indice** montre le meilleur coup *et* explique ce qu'il fait, ce qu'il menace, le plan qui suit et pourquoi les autres coups sont moins bons.

<img src="docs/media/jouer.gif" width="860" alt="Demande d’un indice : le coup Nxe5 est fléché et expliqué, puis joué, et le bot répond">

## Analyser

Colle une FEN ou un PGN : courbe d'évaluation, précision de chaque camp, coups classés (meilleur coup, imprécision, gaffe…) et explication du coup joué comme du meilleur coup.

<img src="docs/media/analyse.gif" width="860" alt="Analyse coup par coup de la partie de l’Opéra, avec la courbe d’évaluation et l’explication du sacrifice de dame">

## Ouvertures

8 ouvertures, dont le Système de Londres, la Caro-Kann et la Slave, travaillées en trois temps : **comprendre** les idées, **explorer** l'arbre des variantes, **mémoriser** par répétition espacée (1, 3, 7, 16, 35 puis 90 jours).

<img src="docs/media/ouvertures.gif" width="860" alt="Entraînement au Système de Londres : chaque coup est expliqué avant d’être joué">

<details>
<summary>Voir l'explorateur de variantes</summary>
<br>
<img src="docs/media/explorateur.png" width="860" alt="Explorateur de la Caro-Kann, variante d’avance, avec les réponses possibles de l’adversaire">
</details>

## Professeur

11 leçons (structures de pions, prophylaxie, calcul, finales de tours…) et 34 exercices. Si tu trouves un autre bon coup que la solution prévue, Stockfish le vérifie et l'accepte. **Survole un coup cité** pour voir la position sur l'échiquier.

<img src="docs/media/exercice.gif" width="860" alt="Exercice Lasker – Bauer 1889 : le double sacrifice de fous est trouvé, puis la solution est rejouée au survol">

<details>
<summary>Voir une page de leçon</summary>
<br>
<img src="docs/media/lecon.png" width="860" alt="Leçon sur les structures de pions, avec un diagramme annoté sur le pion isolé">
</details>

Le Professeur analyse aussi tes parties chess.com et recommande les leçons qui correspondent à tes erreurs.

## Moteurs

Une encyclopédie illustrée : comment réfléchissent Stockfish, Leela, AlphaZero, Torch ou Maia, avec des schémas à dérouler pas à pas et une démo du moteur en direct.

<img src="docs/media/moteurs.png" width="860" alt="Schéma interactif de l’élagage alpha-bêta">

## Statistiques

Évolution de l'Elo, ouvertures, résultats et points faibles, à partir d'un simple pseudo chess.com.

<img src="docs/media/stats.png" width="860" alt="Tableau de bord d’un joueur fictif : courbe d’Elo, ouverture préférée, point faible">

<sub>Joueur et parties fictifs, générés pour la capture.</sub>

## Thème sombre et mobile

<table>
<tr>
<td width="56%"><img src="docs/media/sombre.png" alt="Accueil en thème sombre"></td>
<td width="22%"><img src="docs/media/mobile-accueil.png" alt="Accueil sur mobile"></td>
<td width="22%"><img src="docs/media/mobile.png" alt="Partie en cours sur mobile"></td>
</tr>
</table>

Quatre thèmes d'échiquier (bois, analyse, club, marbre), sons et coordonnées se règlent dans le menu des préférences.

## Lancer en local

Prérequis : Node.js 20+.

```bash
npm install      # copie aussi Stockfish (WASM) dans public/stockfish
npm run dev      # http://localhost:5173
npm test         # tests unitaires (Vitest)
npm run build    # build de production dans dist/
```

## Déployer sur GitHub Pages

1. Crée un dépôt GitHub (ex. `chess-bot`) et pousse la branche `main` :
   ```bash
   git remote add origin https://github.com/<ton-compte>/chess-bot.git
   git push -u origin main
   ```
2. Sur GitHub : **Settings → Pages → Build and deployment → Source : GitHub Actions**.
3. Le workflow `.github/workflows/deploy.yml` teste, construit (avec `BASE_PATH=/<nom-du-repo>/`) et publie le site à chaque push sur `main`.
   Le site sera disponible sur `https://<ton-compte>.github.io/chess-bot/`.

## Notes techniques

- **Stack** : Vite, React 18, TypeScript, chess.js, react-chessboard, recharts, HashRouter (pas de 404 au rafraîchissement sur Pages).
- **Moteur** : Stockfish 17.1 « lite single-thread » en WebAssembly dans un Web Worker. La version multi-thread exige des en-têtes COOP/COEP que GitHub Pages ne fournit pas.
- **Force du bot** : `UCI_LimitStrength` + `UCI_Elo` à partir de 1320 ; en dessous, `Skill Level`, profondeur réduite et erreurs aléatoires choisies parmi les lignes MultiPV (`src/engine/strength.ts`). L'Elo Stockfish (échelle CCRL) ne correspond pas exactement à l'Elo chess.com.
- **Explications** : générées par règles (`src/analysis/`) à partir de l'analyse Stockfish et de la détection de motifs tactiques et positionnels.
- **Données chess.com** : API publique `api.chess.com/pub`, mise en cache dans le navigateur.

## Licence

Ce projet est distribué sous licence **GNU GPL v3 ou ultérieure** (voir [`LICENSE`](LICENSE)).
Il embarque [Stockfish](https://stockfishchess.org/) 17.1 (WebAssembly, via le paquet npm `stockfish`), lui-même sous GPLv3 ; son code source est disponible sur https://github.com/official-stockfish/Stockfish.

Les pièces d'échecs SVG sont le jeu « cburnett » de Colin M.L. Burnett (GPLv2 ou ultérieure), tel que distribué par [Lichess](https://github.com/lichess-org/lila/tree/master/public/piece/cburnett).

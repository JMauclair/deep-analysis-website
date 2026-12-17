# deep-analysis-website

Un skill Claude qui analyse ton site et te dit **où tu perds de l'argent** : l'étape de ton tunnel de vente qui casse, pourquoi elle casse (replays, heatmaps, clics de frustration) et combien elle te coûte en euros par mois.

Il s'appuie sur [Watchvisitor](https://watchvisitor.com) et son connecteur MCP pour Claude.

## Ce que tu obtiens

- Ton tunnel de conversion reconstruit à partir de ton vrai trafic (e-commerce, lead gen B2B ou SaaS)
- Les 3 fuites les plus chères, classées en €/mois (gain réaliste et plafond)
- Les preuves pour chaque fuite : profondeur de scroll, clics morts, chemins de sortie, replay de session
- Une correction concrète à tester cette semaine pour chacune

## Prérequis

1. Un compte Watchvisitor : https://app.watchvisitor.com/signup (connecteur Claude inclus dans le plan Business)
2. Le tag Watchvisitor installé sur ton site
3. Le connecteur Watchvisitor ajouté dans Claude : connecteur personnalisé avec l'URL `https://app.watchvisitor.com/api/mcp` (détails : https://watchvisitor.com/features/claude-mcp)

Si le connecteur n'est pas branché, le skill te guide pour l'installer avant toute analyse.

## Installation du skill

1. Télécharge `SKILL.md` (ou clone ce dépôt).
2. Ajoute-le comme skill dans Claude (dossier `deep-analysis-website` zippé, contenant `SKILL.md`).
   Pour Claude Code : copie le dossier dans `~/.claude/skills/deep-analysis-website/`.
3. Lance `/deep-analysis-website` ou demande simplement : « Où est-ce que mon site perd de l'argent ? »

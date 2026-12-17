# deep-analysis-website

Un skill Claude qui analyse ton site et te dit **où tu perds de l'argent** : l'étape de ton tunnel de vente qui casse, pourquoi elle casse (replays, heatmaps, clics de frustration) et combien elle te coûte en euros par mois.

Il s'appuie sur [Watchvisitor](https://watchvisitor.com) et son connecteur MCP pour Claude.

## Installation en 1 copier-coller

### Avec Claude (claude.ai, Claude Desktop, app mobile)

Colle ce prompt dans une nouvelle conversation :

```
Installe-moi le skill « deep-analysis-website ».
1. Lis le fichier https://raw.githubusercontent.com/JMauclair/deep-analysis-website/main/SKILL.md
2. Crée un skill avec exactement ce contenu (même nom, même description, même texte), sans rien modifier, et propose-le moi pour que je l'enregistre.
3. Vérifie ensuite si le connecteur Watchvisitor est branché dans cette conversation. S'il ne l'est pas, explique-moi comment l'ajouter : connecteur personnalisé avec l'URL https://app.watchvisitor.com/api/mcp (compte sur https://app.watchvisitor.com/signup).
Quand c'est fait, dis-moi comment lancer l'analyse de mon site.
```

### Avec Claude Code

Colle ce prompt dans Claude Code :

```
Installe le skill « deep-analysis-website » pour tous mes projets :
1. Crée le dossier ~/.claude/skills/deep-analysis-website
2. Télécharge https://raw.githubusercontent.com/JMauclair/deep-analysis-website/main/SKILL.md dans ce dossier, sous le nom SKILL.md, sans le modifier
3. Ajoute le serveur MCP Watchvisitor : claude mcp add --transport http watchvisitor https://app.watchvisitor.com/api/mcp
4. Vérifie que le fichier est bien en place et que le serveur MCP apparaît dans claude mcp list
Ensuite, dis-moi de redémarrer Claude Code et de lancer /mcp pour me connecter à mon compte Watchvisitor, puis /deep-analysis-website pour analyser mon site.
```

Ou en ligne de commande :

```bash
mkdir -p ~/.claude/skills/deep-analysis-website && \
curl -fsSL https://raw.githubusercontent.com/JMauclair/deep-analysis-website/main/SKILL.md \
  -o ~/.claude/skills/deep-analysis-website/SKILL.md && \
claude mcp add --transport http watchvisitor https://app.watchvisitor.com/api/mcp
```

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

## Utilisation

Lance `/deep-analysis-website` ou demande simplement : « Où est-ce que mon site perd de l'argent ? »

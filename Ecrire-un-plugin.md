# Écrire un plugin

## Installation

```bash
npm install @la_minute_code/sdk@~0.3.0 discord.js
```

`discord.js` est une dépendance paire (`peerDependency`) — installez-la vous-même, ce SDK ne
choisit pas la version à votre place.

## Le manifeste `plugin.json`

Chaque plugin a besoin d'un manifeste à côté de son code :

```json
{
  "name": "hello-plugin",
  "version": "1.0.0",
  "author": "Votre nom",
  "description": "Répond bonjour",
  "apiVersion": "^1.0.0",
  "sdk": "^0.3.0",
  "main": "dist/index.js",
  "permissions": ["commands"]
}
```

| Champ | Contrainte |
|---|---|
| `name` | kebab-case, doit correspondre au nom du dossier du plugin côté bot |
| `version` | semver (`x.y.z`) — informatif, non vérifié par le SDK |
| `author` | non vide |
| `description` | libre, `""` par défaut |
| `apiVersion` | version exacte ou plage caret (`^1.0.0`) — **appliqué** : le bot refuse d'activer un plugin dont la plage ne couvre pas son `SDK_API_VERSION` réel |
| `sdk` (optionnel) | même syntaxe, purement indicatif — quelle version npm du SDK a servi à écrire ce plugin, non vérifiée |
| `main` | chemin **relatif** au dossier du plugin, `.js`/`.ts`. Les chemins absolus, les remontées `..`, les antislashs et les URL sont rejetés |
| `permissions` | tableau parmi `commands`, `events`, `tasks`, `discord:read`, `discord:send`, `discord:roles`, `discord:moderate`, `network`, `http-server`, `database` |

Voir [Versioning](Versioning) pour la différence entre `apiVersion` et `sdk`.

## Le premier plugin

```typescript
import { Plugin, type PluginContext } from '@la_minute_code/sdk';

export default class HelloPlugin extends Plugin {
  readonly name = 'hello-plugin';

  async onEnable(context: PluginContext): Promise<void> {
    context.commands.register({
      name: 'hello',
      description: 'Répond bonjour',
      execute(invocation) {
        return invocation.reply('Bonjour !');
      },
    });
  }
}
```

`onLoad?(context)` (optionnel) → `onEnable(context)` (obligatoire) → ... → `onDisable?()`
(optionnel). Le bot révoque automatiquement tout ce que `commands.register`, `events.on` et
`tasks.register` ont retourné à la désactivation — `onDisable` ne sert qu'au nettoyage de
ressources que le plugin a créées lui-même en dehors de ces trois API.

## `PluginContext`

| Membre | Toujours disponible | Rôle |
|---|---|---|
| `logger` | oui | Logger scopé au plugin |
| `config` | oui | Configuration persistée, isolée par plugin |
| `cache` | oui | Cache en mémoire, recréé à chaque activation |
| `commands` | permission `commands` | Enregistrer des commandes slash |
| `events` | permission `events` | S'abonner aux événements du bot |
| `tasks` | permission `tasks` | Planifier des tâches récurrentes |
| `discord.read` | permission `discord:read` | Lire guildes, membres, salons |
| `discord.send` | permission `discord:send` | Envoyer des messages et des embeds |
| `discord.roles` | permission `discord:roles` | Ajouter/retirer des rôles |
| `discord.moderate` | permission `discord:moderate` | Expulser, bannir |
| `http` | permission `network` | Client HTTP avec timeout |
| `routes` | permission `http-server` | Pas encore implémenté — `register()` prend `never`, un appel ne compile pas |
| `database` | permission `database` | Pas encore implémenté — `query()` prend `never`, un appel ne compile pas |

Chaque membre soumis à permission n'est exposé que si le manifeste déclare la permission
correspondante — y accéder sans l'avoir déclarée est une erreur au runtime, côté bot. Les quatre
espaces de noms de `discord` sont gouvernés séparément : `discord:send` n'ouvre aucun droit
`discord:moderate`.

Détails et code complet : [README du dépôt](https://github.com/La-minute-de-code/minute-bot-sdk#readme).

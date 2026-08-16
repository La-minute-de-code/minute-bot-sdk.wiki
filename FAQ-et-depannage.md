# FAQ et dépannage

## Messages d'erreur

### `Plugin "X" accessed an API requiring the "Y" permission. Add it to the "permissions" array of its plugin.json.`

Le code du plugin a lu un membre de `PluginContext` (`context.commands`, `context.discord.send`,
...) sans que la permission correspondante soit déclarée dans `plugin.json`. Ajoutez-la au tableau
`permissions`. Voir [Écrire un plugin](Ecrire-un-plugin) pour la liste complète.

### `Plugin "X" is incompatible with this bot: requires apiVersion "^Y", bot exposes "Z"`

Le manifeste est valide, mais sa plage `apiVersion` ne couvre pas la version du contrat
(`SDK_API_VERSION`) réellement exposée par le bot. Deux solutions : mettez à jour le SDK que le bot
consomme si vous contrôlez le bot, ou mettez à jour `apiVersion` dans `plugin.json` si le plugin
peut réellement fonctionner avec la version plus récente (auquel cas testez-le d'abord). Voir
[Versioning](Versioning).

### `Plugin "X" has an invalid manifest: ...`

`plugin.json` a échoué la validation Zod — champ manquant, mal typé, ou hors des contraintes
(longueur, kebab-case, chemin `main` qui sort du dossier du plugin, etc.). Le message qui suit
nomme le champ en cause.

### `routes.register() is not available before phase 2 (REST API).` / `database.query() is not available before phase 2 (Prisma).`

Ces deux capacités sont déclarées dans le contrat (`RouteApi`, `DatabaseApi`) pour que leur forme
soit stable quand elles seront implémentées, mais elles ne le sont pas encore. Depuis `0.3.0`,
`DatabaseApi.query()` (comme `RouteApi.register()` déjà avant) prend un paramètre typé `never` : un
appel avec de vrais arguments ne **compile** plus, plutôt que de compiler et échouer seulement à
l'exécution.

### `main must stay inside the plugin directory` / `main must not be an absolute path` / `main must not be a URL`

Le champ `main` du manifeste doit être un chemin relatif qui reste dans le dossier du plugin. Les
remontées (`../`), les chemins absolus (POSIX ou Windows), les antislashs et les URL sont tous
rejetés — c'est délibéré, `main` est ce que le bot importe dynamiquement.

## Questions courantes

**Pourquoi `apiVersion` et pas juste la version npm du paquet ?**
Parce qu'un correctif npm (`0.2.0` → `0.2.1`) ne change presque jamais la forme du contrat plugin.
Voir [Versioning](Versioning) pour le détail des trois numéros.

**Les permissions sandboxent-elles mon plugin ?**
Non. Voir [Modèle de sécurité](Modele-de-securite) — c'est la question la plus importante à
comprendre avant d'activer un plugin tiers.

**Quelle version installer ?**
La plus récente `0.3.x`, épinglée en exact (`~0.3.0`). Le SDK est pré-1.0 : une plage `^` laisserait
passer une future rupture de compatibilité sans avertissement.

**Comment savoir si `database`/`routes` seront un jour utilisables ?**
Suivez le [CHANGELOG](https://github.com/La-minute-de-code/minute-bot-sdk/blob/main/CHANGELOG.md) —
elles resteront des appels qui ne compilent pas tant qu'elles ne sont pas implémentées, jamais un
appel qui compile et échoue silencieusement.

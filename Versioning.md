# Versioning

Trois numéros distincts apparaissent autour d'un plugin, et ils ne bougent pas ensemble :

| Numéro | Où | Sens | Vérifié comment |
|---|---|---|---|
| Version npm du paquet (`0.3.0`) | `package.json` de `@la_minute_code/sdk` | Suit semver du point de vue de tout le paquet — bump à chaque changement, cassant ou non | `npm install @la_minute_code/sdk@~0.3.0` — géré par npm/pnpm |
| `SDK_API_VERSION` (`1.0.0`) | Exporté par le SDK, lu par le bot en cours d'exécution | Le contrat plugin lui-même — `PluginContext`, le schéma du manifeste, le jeu de permissions. Bumpé à la main, uniquement quand ce contrat change de forme | Comparé à `apiVersion` du plugin via `isApiVersionCompatible()`, appelé par le loader du bot |
| `apiVersion` (ex. `"^1.0.0"`) | `plugin.json`, champ du plugin | La plage de `SDK_API_VERSION` que ce plugin déclare supporter | **Appliqué** : le bot refuse d'activer un plugin dont la plage ne couvre pas son `SDK_API_VERSION` réel |
| `sdk` (ex. `"^0.3.0"`, optionnel) | `plugin.json`, champ du plugin | Indicatif seulement — quelle version npm du SDK a servi à écrire ce plugin | Non vérifié par `parseManifest` ni par le loader ; sert au diagnostic humain |

## Pourquoi séparer `apiVersion` de la version npm

Un correctif ou un ajout du paquet npm (`0.2.0` → `0.2.1`) ne change presque jamais la forme du
contrat plugin — le faire bumperait `apiVersion` sur chaque plugin existant sans raison.
`SDK_API_VERSION` ne bouge que quand le contrat bouge réellement, ce que le
[CHANGELOG](https://github.com/La-minute-de-code/minute-bot-sdk/blob/main/CHANGELOG.md) documente
sous « Rupture de compatibilité ».

C'est précisément ce qui manquait avant `0.3.0` : `apiVersion` était une valeur littérale
(`z.literal('1.0')`) jamais comparée à rien au runtime. La version `0.2.0` a cassé le contrat
plugin (la permission `discord` éclatée en quatre) sans qu'`apiVersion` ne bouge — rien ne pouvait
détecter ni refuser un plugin devenu incompatible.

## Grammaire

`apiVersion` et `sdk` acceptent la même syntaxe, deux formes :

- une version exacte (`"1.0.0"`) — seule cette version précise satisfait ;
- une plage caret (`"^1.0.0"`) — même majeur, mineur.patch au moins égal au plancher (sémantique
  npm standard, celle de `engines` dans `package.json`).

```typescript
import { isApiVersionCompatible, SDK_API_VERSION } from '@la_minute_code/sdk';

isApiVersionCompatible('^1.0.0', SDK_API_VERSION); // true tant que le bot expose 1.x, x >= 0
isApiVersionCompatible('^2.0.0', SDK_API_VERSION); // false — majeur différent
```

## Ce qui se passe côté bot

`discover()` appelle `isApiVersionCompatible()` après avoir validé la syntaxe du manifeste. Un
manifeste syntaxiquement valide peut quand même être refusé si sa plage ne couvre pas la version
réellement exposée — le plugin est alors marqué `incompatible`, un état distinct d'`invalid`
(le manifeste lui-même n'a rien de mal formé). `/plugin list` et `/plugin enable` affichent la
plage demandée et la version exposée.

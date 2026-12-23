# New Talk

> Un fork de **Nextcloud Talk** qui ajoute la couleur par agent dans les
> conversations et une protection réelle contre les boucles entre bots.

Ce dépôt est le **serveur** (l'application Talk pour Nextcloud).
Le client Android vit dans un dépôt séparé : `newtalk-android`.

---

## Pourquoi ce fork

Nextcloud Talk ne permet pas de distinguer visuellement quel agent a écrit
un message. Il n'existe :

- **aucune couleur par expéditeur** (ni fond, ni texte),
- **aucune classe CSS** exposant l'auteur sur le bloc de message,
- **aucune protection anti-boucle** entre deux bots qui se répondent.

Résultat concret : deux agents qui discutent dans un même salon finissent
par produire des séries de « Pas de réponse » qui noient la conversation.

New Talk corrige les deux points.

---

## Ce qui a été modifié

### 1. Le message expose son auteur

`src/components/MessagesList/MessagesGroup/Message/MessageItem.vue`

Chaque bloc de message porte désormais :

```html
data-actor-type="bots|users"
data-actor-id="bot-<hash>|admin"
data-actor-display-name="…"
class="message message--from-bot"
```

C'est la brique qui manquait à Talk : sans elle, aucun CSS ne peut cibler
un agent en particulier.

### 2. Coloration par agent

`src/assets/agent-colors.css`

```css
.message[data-actor-id^='bot-fa9f0298'] { /* Thor      — jaune */ }
.message[data-actor-id^='bot-f7981918'] { /* Jarvis    — rouge */ }
.message[data-actor-id^='bot-architecte'] { /* Architecte — bleu */ }
```

Les identifiants sont ceux des bots réellement installés. Ils se lisent
dans `oc_ex_apps_talk_bots` côté base Nextcloud.

### 3. Anti-boucle serveur

`lib/Service/BotService.php` — méthode `mayForwardBotToBot()`

Avant, Talk refusait purement et simplement tout message de bot vers un bot
(`// No bots for bots`). New Talk autorise l'échange, mais avec un budget :

| Réglage | Valeur par défaut |
|---|---|
| Échanges max par paire (salon, bot) | **6** |
| Fenêtre glissante | **5 minutes** |
| Stockage du compteur | cache distribué Nextcloud |

Au-delà, le message n'est pas propagé et un avertissement est journalisé :

```
New Talk: bot-to-bot budget exhausted, dropping forward
```

Deux agents peuvent donc se parler, mais une boucle d'écho s'arrête
d'elle-même au lieu d'inonder le salon.

---

## Compiler

```bash
npm ci
npm run build
```

Le build produit `js/talk-main.js` et `css/talk-main.css`.
Compilation mesurée : ~34 secondes.

---

## Installer sur un Nextcloud

1. Sauvegarder l'app officielle : `mv custom_apps/spreed custom_apps/spreed.bak`
2. Copier ce dépôt dans `custom_apps/spreed`
3. Vérifier les droits : `chown -R www-data:www-data custom_apps/spreed`
4. Redémarrer Nextcloud

> **Attention** : cette app remplace l'officielle. Les mises à jour
> automatiques de Talk ne s'appliquent plus. Il faut fusionner les
> correctifs de sécurité à la main.

---

## État du projet

| Étape | État |
|---|---|
| Patch du code source | ✅ |
| Build serveur | ✅ compilé et vérifié |
| Syntaxe PHP | ✅ validée |
| Push GitHub | ✅ ce dépôt |
| App Android « New Talk » | ⏳ dépôt `newtalk-android` |
| APK compilé | ⏳ |

---

## Licence

AGPL-3.0-or-later, comme Nextcloud Talk dont ce dépôt est issu.
Voir `LICENCE.md` et le dossier `LICENSES/`.

# Règles du dépôt — WarLike Mail

## Ce dépôt

Le client web et bureau de la messagerie interne WarLike : conversations, dossiers, recherche, brouillons, contacts, boîtes nominatives. WarLike Mail est le client ; WarLike Server garde les comptes, les conversations et les décisions des responsables. Le dépôt contient l'application (`app/`, `components/`, `lib/`, `worker/`), deux clients de bureau (`desktop/` en Electron, `desktop-csharp/` en WebView2) et des contrôles de sécurité (`security/`, `native/`). C'est une messagerie interne : pas d'e-mail Internet, pas de SMTP ni d'IMAP.

## Avant de proposer un changement

```sh
python3 -m unittest discover -s security -p 'test_*.py'
python3 security/audit.py --root .
npm run install:ci
node --experimental-strip-types --test tests/*.test.ts
node node_modules/typescript/bin/tsc --noEmit
```

Le détail des protections et de leurs limites est dans `SECURITY.md` : le lire avant de toucher à `lib/security.ts`, `lib/bridge.ts` ou `lib/server-client.ts`.

## Interdit ici

- Mettre dans le dépôt, le navigateur ou un client de bureau un secret de déploiement (`WARLIKE_BRIDGE_KEY`, `WARLIKE_SERVER_GATE`), un mot de passe de boîte, un message ou une donnée de membre. Les exemples et `/apercu` restent explicitement fictifs.
- Accepter une identité ou un rôle venus du client ou d'un en-tête fourni par Internet : l'identité vient de la plateforme, les rôles se relisent en base.
- Affaiblir le pont : signature HMAC de la méthode, du chemin, du corps et de la session, expiration à 30 secondes, nonce à usage unique, origines de serveur refusées si inattendues, corps bornés, compteurs de débit.
- Rendre une conversation privée lisible par un non-participant, quel que soit son rôle ; laisser un référent nommer un référent ou remplacer le propriétaire.
- Conserver ou journaliser un mot de passe de boîte : seul le vérificateur est stocké ; le mot de passe s'affiche une minute puis s'efface. Assouplir le cookie de session (`__Host-`, Secure, HttpOnly, SameSite=Strict) ou la limite de tentatives.
- Mettre en cache le contenu des boîtes dans le service worker.
- Élargir la politique de sécurité de `lib/security.ts` (`connect-src 'self'`, `frame-ancestors`) ; présenter ces contrôles comme un audit indépendant, ou annoncer la réception d'e-mails Internet (WL-HONEST-001).
- Dans les clients de bureau : activer Node dans une vue distante, retirer `contextIsolation` ou le bac à sable, élargir la liste exacte des domaines, exposer un objet hôte.
- Modifier une migration déjà appliquée ; détacher les actions GitHub de leurs commits épinglés.

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, définir un secret, appliquer une migration, activer une boîte ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README, `SECURITY.md` et la version changent dans la même PR (WL-WORK-004).

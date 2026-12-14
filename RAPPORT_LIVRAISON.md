# NIK — Reconstruction mobile Android (PWA)

## Livrables

| Fichier | Description |
|---------|-------------|
| `index.html` | Application complète (client + admin) — nouvelle UX |
| `manifest.json` | Manifest PWA |
| `sw.js` | Service Worker (cache shell + network-first API) |
| `icons/icon-192.png` | Icône provisoire 192×192 (remplaçable) |
| `icons/icon-512.png` | Icône provisoire 512×512 (remplaçable) |

## Backend conservé (inchangé)

- **Projet Supabase** : `https://qxgdygcvbpwywilyrdbq.supabase.co`
- **Edge Function** : `nik-api` (toutes les actions financières)
- **Tables** : members, member_wallets, plans, investments, deposit_requests, withdrawals, payout_accounts, referrals, support_messages, admins, wallet_ledger…
- **RPC** : `nik_my_referrals`
- **Auth** : email technique dérivé du téléphone normalisé (+225…)
- **Clé** : publishable uniquement (jamais service_role côté client)

### Actions `nikApi` utilisées

`get_balances`, `create_deposit`, `submit_deposit_proof`, `buy_plan`, `create_withdrawal`, `save_payout_account`, `attach_referral`, `touch_member_activity`, `admin_send_deposit_link`, `review_deposit`, `admin_reject_deposit`, `review_investment`, `review_withdrawal`, `admin_referral_commissions`, `admin_send_all_referral_commissions`, `create_plan`, `update_plan`, `set_plan_active`, …

## Ce qui a été reconstruit

### Espace client
- Accueil avec prénom + 2 soldes distincts (dépôt / retrait)
- Navigation basse 5 onglets (Accueil, Plans, Portefeuille, Équipe, Compte)
- Plans VIP depuis Supabase (cartes modernes, verrouillage respecté)
- Dépôts (création, historique, lien de paiement)
- Retraits (solde retrait uniquement, comptes de réception, historique)
- Parrainage (code, lien, taux 30/3/2 %, filleuls)
- Messagerie in-app + Telegram
- Design lime / noir / fond clair (inspiration premium)

### Espace administrateur
- Dashboard stats (membres, dépôts, retraits, commissions)
- Navigation basse dédiée admin
- Dépôts : envoyer lien, valider, refuser preuve, rejeter
- Retraits : marquer payé / refuser
- Investissements : approuver / refuser
- Plans : créer, activer / verrouiller
- Membres : liste + soldes
- Commissions : **un seul bouton** « ENVOYER TOUTES LES COMMISSIONS » + résultat réel
- Messages clients avec réponse directe

### PWA Android
- `manifest.json` (standalone, theme lime)
- Service Worker
- Icônes provisoires (à remplacer par ton logo)
- Viewport + safe-area Android
- Session restaurée au démarrage

## Règles financières respectées

- Exactement **deux soldes** (pas de troisième solde bonus)
- Bonus inscription 1 000 FCFA → solde dépôt (côté serveur)
- Investissements uniquement depuis solde dépôt
- Retraits uniquement depuis solde retrait
- Commissions créditées **uniquement** après `admin_send_all_referral_commissions`
- Aucun calcul de crédit côté navigateur

## Installation / test

1. Héberger le dossier `artifacts` (HTTPS recommandé pour PWA).
2. Ouvrir `index.html` sur Android Chrome.
3. « Ajouter à l’écran d’accueil » pour installer.
4. Tester :
   - Inscription / connexion / déconnexion / restauration session
   - Affichage des plans (actifs / verrouillés)
   - Création dépôt + historique
   - Demande de retrait
   - Parrainage (code + lien)
   - Espace admin (si compte dans table `admins`)
   - Envoi global des commissions
   - Messagerie

## Limites & suite

- L’icône est provisoire (NIK sur fond lime). Remplace `icons/icon-*.png` par ton logo.
- Certaines colonnes de `member_wallets` ou retours exacts de `nik-api` peuvent varier selon ton schéma réel ; les appels restent identiques à l’ancien fichier.
- Le flux complet « upload preuve de dépôt + compte à rebours 5 min + reprise » peut être enrichi en réintégrant le wizard détaillé de l’ancien fichier si besoin.
- Aucune migration SQL n’a été nécessaire.

## Sécurité

- Pas de clé service_role dans le client.
- Toutes les écritures financières passent par l’Edge Function `nik-api`.
- Les montants ne sont jamais « inventés » côté navigateur pour être crédités.

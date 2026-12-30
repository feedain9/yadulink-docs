---
sidebar_position: 8
title: Utiliser Yadulink dans Make
description: Connecter Yadulink à Make, lancer un scénario quand une personne vous répond, ajouter des contacts et demander des actions LinkedIn.
---

# Utiliser Yadulink dans Make

Avec Make, vos autres outils ajoutent des contacts dans Yadulink et demandent des actions LinkedIn. Un scénario peut aussi démarrer dès qu'une personne accepte votre invitation ou vous répond.

Dans Make, les modules Yadulink sont en anglais.

## Connecter Yadulink à Make

1. Dans Yadulink, ouvrez **[Intégrations > Make](https://app.yadulink.com/signin?next=/integrations/make)**.
2. Cliquez sur **Installer dans Make**, choisissez votre organisation et confirmez.
3. Revenez dans Yadulink, cliquez sur **Créer la clé** et copiez-la. Yadulink ne l'affiche qu'une fois.
4. Dans Make, ajoutez un module Yadulink à un scénario, cliquez sur **Create a connection** et collez la clé.

Votre essai ou votre abonnement Yadulink doit être en cours. Les actions LinkedIn demandent aussi un compte LinkedIn connecté et des [crédits API](/api/credits-api/).

## Ce qui lance un scénario

| Module | Le scénario démarre quand |
| --- | --- |
| **Watch accepted invitations** | Une personne accepte votre invitation |
| **Watch received messages** | Une personne vous écrit sur LinkedIn |
| **Watch new contacts** | Un contact est ajouté à une liste |
| **Watch contact status changes** | Un contact change de statut |
| **Watch finished actions** | Une action demandée avec Make ou l'API est faite, a échoué ou est annulée |

:::note
Les contacts importés depuis LinkedIn ou copiés depuis une autre liste ne lancent pas **Watch new contacts**.
:::

## Ce qu'un scénario peut faire

| Pour | Modules |
| --- | --- |
| Vos contacts | **Search contacts**, **Get a contact**, **Create or update a contact**, **Update a contact** |
| Vos listes | **List contact lists**, **Create a contact list** |
| LinkedIn | **Send an invitation**, **Send a message**, **Visit a profile**, **Like a post**, **Comment on a post** |
| Suivre une action | **Get an action**, **Cancel an action** |
| Le reste de l'API | **Make an API call**, avec un chemin de la [référence des endpoints](/api/endpoints/) |

Lire vos contacts et vos listes est gratuit. Ajouter un contact coûte 1 crédit, une invitation ou un message 10 crédits : [voir tous les coûts](/api/credits-api/#ce-qui-consomme-des-crédits).

## Les actions LinkedIn partent plus tard

Yadulink étale les actions sur vos heures d'envoi et respecte les limites de votre compte LinkedIn. Le module répond tout de suite, avec la date prévue dans **Planned date**.

Pour continuer une fois l'action faite, créez un second scénario qui commence par **Watch finished actions**.

## Envoyer un message

**Send a message** vous demande quoi faire si vous avez déjà écrit à cette personne : envoyer le message dans votre conversation, ou ne rien envoyer.

Pour répondre à un message reçu, choisissez la personne par **Conversation ID**, avec l'ID donné par **Watch received messages**.

Si la personne vous écrit avant le départ du message, il n'est pas envoyé.

## Si Yadulink refuse une personne

Par exemple, vous avez déjà invité cette personne, ou son profil LinkedIn manque. Le scénario continue quand même, et **Explanation** donne la raison. Aucun crédit n'est utilisé.

- Pour **Create or update a contact**, **Skipped** vaut `true` et **Contact ID** est vide. Avant **Get a contact** ou **Update a contact**, ajoutez un filtre : **Skipped** égal à `false`.
- Pour une action LinkedIn, **Status** vaut `skipped`. C'est aussi le cas quand **Contact ID** est vide : pas besoin de filtre ici.

Pour recevoir une erreur à la place, ouvrez les réglages avancés du module et changez **If Yadulink refuses the action** ou **If Yadulink refuses the contact**.

## Exemples

### Inviter les prospects d'un tableur

1. **Google Sheets** : le scénario démarre à chaque nouvelle ligne, avec un nom et un profil LinkedIn.
2. **Create or update a contact** : choisissez la liste, puis reliez le nom et le profil.
3. **Send an invitation** : choisissez la personne par **Contact ID**, avec l'ID donné par l'étape 2.

Une ligne sans profil LinkedIn est ignorée, et le scénario continue avec la suivante.

### Prévenir votre équipe d'une réponse

1. **Watch received messages**.
2. **Slack** : envoyez **Sender name** et **Message** dans un canal.

### Créer une affaire quand une invitation est acceptée

1. **Watch accepted invitations**.
2. Votre CRM : créez l'affaire avec le nom et le profil LinkedIn de la personne.

## Problèmes fréquents

| Ce que vous voyez | Que faire |
| --- | --- |
| Make refuse la clé | Créez-en une autre sur la page Make de Yadulink et collez-la dans la connexion |
| `[402]` | Votre abonnement est terminé, ou il ne vous reste pas assez de crédits |
| `[403] Missing required scopes` | Cette clé n'a pas tous les droits. Utilisez celle de la page Make de Yadulink |
| `[429]` | Trop de demandes à la fois, ou plus de place dans les 7 jours pour cette action. Le message le précise |
| Un contact n'est pas ajouté, sans erreur | Lisez **Explanation** dans le résultat du module. Souvent, le profil LinkedIn manque ou son adresse n'est pas de la forme `linkedin.com/in/…` |
| Un scénario ne démarre plus | Ouvrez **[Intégrations > Webhooks](https://app.yadulink.com/integrations/webhooks)** dans Yadulink. Après 10 refus de suite de Make, Yadulink arrête ses envois et vous prévient par email. Rallumez le scénario dans Make, puis cliquez sur **Réactiver** |

Pour tout arrêter, révoquez la clé dans Yadulink : ses scénarios ne démarrent plus et ses actions prévues sont annulées.

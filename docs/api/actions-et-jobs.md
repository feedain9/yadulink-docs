---
sidebar_position: 5
title: Actions et jobs
description: Lancer des actions LinkedIn via l'API Yadulink, comprendre les jobs asynchrones, les budgets de sécurité, les statuts et les remboursements de crédits.
---

# Actions et jobs

Les actions LinkedIn sensibles ne sont pas exécutées comme de simples requêtes synchrones. Chacune devient un job, auquel Yadulink donne une date : votre compte LinkedIn est protégé, les doublons sont évités et les crédits sont remboursés si l'action ne peut pas aboutir.

## Pourquoi des jobs ?

Un job est nécessaire quand l'action :

- touche LinkedIn ;
- peut prendre du temps ;
- doit respecter un budget de sécurité ;
- peut être reprogrammée ;
- doit réserver puis confirmer ou rembourser des crédits.

Exemples : visite de profil, like, commentaire, demande de connexion, message.

## Opérations disponibles

| Opération | Description | Scope requis | Coût |
| --- | --- | --- | ---: |
| `profile_visit` | Visiter un profil LinkedIn | `profiles:write` | 2 crédits |
| `post_like` | Liker un post LinkedIn | `posts:write` | 2 crédits |
| `post_comment` | Commenter un post LinkedIn | `posts:write` | 8 crédits |
| `send_connection_request` | Envoyer une demande de connexion | `connections:write` | 10 crédits |
| `send_message` | Envoyer un message à un contact éligible | `messages:write` | 10 crédits |

Chaque création de job exige aussi `jobs:write`.

## Lire les actions disponibles

```bash
curl https://app.yadulink.com/api/v1/actions \
  -H "Authorization: Bearer yd_votre_cle_api"
```

Cet endpoint renvoie les opérations disponibles, le scope requis, le coût unitaire et l'état du budget de sécurité.

## Cibles acceptées

Pour une action sur profil, indiquez au moins un identifiant de cible :

| Champ | Usage |
| --- | --- |
| `lead_id` | ID du lead Yadulink |
| `profile_id` | ID de profil interne si disponible |
| `provider_id` | ID fournisseur LinkedIn si disponible |
| `public_identifier` | Identifiant public LinkedIn |
| `profile_url` | URL de profil LinkedIn |
| `linkedin_url` | Alias accepté pour l'URL LinkedIn |

Utilisez `lead_id` quand vous le pouvez. C'est le plus stable dans Yadulink.

## Créer un job

Endpoint :

```text
POST /actions/{operation}/jobs
```

### Visite de profil

```bash
curl https://app.yadulink.com/api/v1/actions/profile_visit/jobs \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: profile-visit-lead-123" \
  -d '{
    "lead_id": 123
  }'
```

### Demande de connexion

```bash
curl https://app.yadulink.com/api/v1/actions/send_connection_request/jobs \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: connection-request-lead-123" \
  -d '{
    "lead_id": 123,
    "note": "Bonjour Ada, votre travail sur les moteurs analytiques me parle beaucoup."
  }'
```

### Message

```bash
curl https://app.yadulink.com/api/v1/actions/send_message/jobs \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: send-message-lead-123-step-1" \
  -d '{
    "lead_id": 123,
    "message": "Bonjour Ada, je me permets de vous écrire car votre activité semble proche de nos clients actuels."
  }'
```

### Like de post

```bash
curl https://app.yadulink.com/api/v1/actions/post_like/jobs \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: post-like-urn-123" \
  -d '{
    "post_id": "urn:li:activity:123"
  }'
```

### Commentaire de post

```bash
curl https://app.yadulink.com/api/v1/actions/post_comment/jobs \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: post-comment-urn-123" \
  -d '{
    "post_id": "urn:li:activity:123",
    "comment": "Très intéressant, merci pour le partage."
  }'
```

## Quand l'action part

Une action ne part pas tout de suite. Yadulink lui donne une date qui respecte vos heures d'envoi, un écart entre deux actions et les limites de votre compte LinkedIn. Ces limites sont partagées avec vos séquences. Vingt invitations demandées d'un coup partent donc l'une après l'autre, sur la journée ou sur plusieurs jours.

La réponse `202` donne cette date :

```json
{
  "success": true,
  "data": {
    "job": {
      "id": "149dc5ba-a9e5-4122-86b4-0ee7af587f07",
      "status": "queued",
      "operation": "send_connection_request"
    },
    "execution": {
      "mode": "planned",
      "planned_for": "2027-01-13T07:00:37+00:00",
      "planned_for_local": "2027-01-13 08:00",
      "time_zone": "Europe/Paris",
      "reason": "sending_hours_closed",
      "explanation": "Yadulink only sends during the sending hours of this account. They are 08:00 to 21:00 (Europe/Paris), every day."
    }
  }
}
```

`reason` dit ce qui fait attendre l'action :

| Valeur | Sens |
| --- | --- |
| `sending_hours_closed` | Vos heures d'envoi sont passées |
| `previous_action_too_recent` | L'action précédente vient de partir |
| `behind_planned_actions` | D'autres actions du même type passent avant |
| `daily_pace_reached` | Le nombre par jour choisi dans vos réglages est atteint |
| `daily_limit_reached` | La limite quotidienne est atteinte |
| `weekly_limit_reached` | La limite hebdomadaire est atteinte |
| `linkedin_refused_invitations` | LinkedIn a refusé plusieurs invitations aujourd'hui |

Yadulink cherche une place dans les 7 jours. S'il n'y en a plus, l'API répond `action_queue_full` : rien n'est planifié et aucun crédit n'est utilisé.

## Quand une personne ne peut pas être contactée

Une personne déjà invitée, déjà contactée, exclue de vos contacts ou sans profil LinkedIn est refusée. Par défaut, l'API renvoie une erreur :

| Code | Sens |
| --- | --- |
| `send_connection_request_already_done` | Vous avez déjà invité cette personne, ou elle vous a déjà invité |
| `send_message_already_done` | Vous avez déjà écrit à cette personne |
| `action_already_planned` | La même action est déjà prévue |
| `person_excluded` | Vous avez exclu cette personne de vos contacts |
| `person_opted_out` | Cette personne a demandé à ne plus être contactée |
| `profile_target_required` | L'adresse de son profil LinkedIn manque ou n'est pas la bonne |

Dans un workflow, une erreur arrête souvent tout le reste. Ajoutez `"if_refused": "skip"` pour recevoir une réponse `200` à la place, avec le même code dans `reason` :

```json
{
  "success": true,
  "data": {
    "job": null,
    "execution": {
      "mode": "skipped",
      "status": "skipped",
      "reason": "action_already_planned",
      "explanation": "The same action is already planned, so nothing new was created."
    }
  }
}
```

Dans les deux cas, rien n'est créé, aucun crédit n'est utilisé et la clé d'idempotence reste libre : complétez le contact, puis renvoyez la même demande.

## Écrire à une personne déjà contactée

`send_message` sert à un premier message. Pour continuer une conversation, ajoutez `"if_contacted": "reply"` : le message part dans la conversation existante. Vous pouvez aussi indiquer la conversation avec `chat_id`, sans nommer la personne.

Si la personne vous écrit avant le départ du message, il n'est pas envoyé : le job passe en `failed` avec le code `conversation_moved_on`, et les crédits sont remboursés.

## Cycle des crédits

Quand vous créez un job :

1. Yadulink vérifie le scope et cherche une date.
2. Yadulink vérifie que le solde disponible couvre le coût.
3. Yadulink réserve les crédits.
4. Le job est mis en file.
5. Si le job réussit, les crédits réservés sont confirmés.
6. Si le job échoue définitivement ou est annulé, les crédits réservés sont remboursés.

Le solde `available` baisse dès la réservation. Le solde `reserved` augmente tant que le job n'est pas terminé.

## Statuts de job

| Statut | Sens | Crédits |
| --- | --- | --- |
| `queued` | En attente d'exécution | Réservés |
| `running` | Exécution en cours | Réservés |
| `completed` | Action terminée | Confirmés |
| `failed` | Échec définitif | Remboursés si réservés |
| `canceled` | Annulé | Remboursés si possible |

## Lire un job

```bash
curl https://app.yadulink.com/api/v1/jobs/job_123 \
  -H "Authorization: Bearer yd_votre_cle_api"
```

La réponse contient notamment :

- `status` ;
- `operation` ;
- `result` si disponible ;
- `error` si le job a échoué ;
- `planned_for`, la date à laquelle l'action part ;
- `credits.reserved`, `credits.committed`, `credits.refunded`.

## Annuler un job

```bash
curl https://app.yadulink.com/api/v1/jobs/job_123/cancel \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Idempotency-Key: cancel-job-123"
```

Une annulation rembourse les crédits si l'action n'est pas encore partie.

## Budgets de sécurité

Les budgets de sécurité sont séparés des crédits. Ils évitent qu'un workflow n8n ou un script lance trop d'actions LinkedIn.

| Opération | Limite quotidienne | Limite hebdomadaire | Intervalle minimum |
| --- | ---: | ---: | ---: |
| `profile_visit` | 80 | Aucun | 120 s |
| `post_like` | 80 | Aucun | 60 s |
| `post_comment` | 80 | Aucun | 90 s |
| `send_connection_request` | 60 | 200 | 90 s |
| `send_message` | 80 | Aucun | 60 s |

Une action demandée au-delà d'une limite n'est pas refusée : Yadulink la planifie pour plus tard.

## Si l'action ne peut pas partir à sa date

Si LinkedIn est déconnecté ou si votre clé est suspendue, l'action attend et ses crédits restent réservés. Elle part quand le problème est réglé.

Si rien n'a changé 3 jours après sa date, elle s'arrête : le job passe en `failed` et les crédits sont remboursés. C'est immédiat quand LinkedIn refuse l'action.

Révoquer la clé annule tout de suite les actions qu'elle avait demandées.

## Bonnes pratiques

- Utilisez toujours une clé d'idempotence pour créer un job.
- Testez d'abord avec un seul lead.
- Ne faites pas attendre votre workflow : une action peut partir le lendemain.
- Pour la suite, utilisez les webhooks `job.completed`, `job.failed` et `job.canceled` plutôt que le polling.
- Ne lancez pas plusieurs workflows qui contactent le même lead au même moment.

---
sidebar_position: 6
title: Webhooks
description: Recevoir chaque réponse LinkedIn, chaque nouvelle relation et chaque lead dans votre outil. Événements, contenu, signature HMAC, retries et replay.
---

# Webhooks

Les webhooks permettent à Yadulink d'envoyer un événement vers votre outil quand quelque chose se produit : une réponse LinkedIn, une nouvelle relation, un lead ajouté, un changement de statut ou la fin d'un job.

Ils sont utiles pour :

- prévenir votre équipe ou votre CRM à chaque réponse LinkedIn ;
- déclencher un workflow n8n, un Zap ou un scénario Make ;
- recevoir le résultat d'un job sans polling ;
- auditer les événements Yadulink dans un système externe.

## Événements disponibles

| Événement | Quand il est envoyé |
| --- | --- |
| `message.received` | Une personne vous écrit sur LinkedIn |
| `connection.accepted` | Une personne rejoint votre réseau, après votre invitation ou la sienne |
| `lead.created` | Un lead est ajouté à une liste, hors import groupé |
| `lead.status_changed` | Le statut d'un lead change |
| `job.completed` | Un job API réussit |
| `job.failed` | Un job API échoue définitivement |
| `job.canceled` | Un job API est annulé |
| `test` | Événement de test |

À savoir :

- Un message part dès que Yadulink le reçoit. Vos propres messages, les publicités et les messages supprimés ne déclenchent rien.
- Une nouvelle relation peut arriver plusieurs heures après : LinkedIn ne prévient pas tout de suite.

## Créer un webhook

La clé API doit avoir le scope `webhooks:manage`. Pour recevoir `message.received`, elle doit aussi avoir `messages:read`. L'adresse commence par `https://`.

Le webhook suit la clé qui l'a créé : il s'arrête pour de bon quand vous supprimez la clé, et n'envoie rien tant qu'elle est suspendue ou expirée.

```bash
curl https://app.yadulink.com/api/v1/webhooks \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/yadulink/webhook",
    "events": ["message.received", "connection.accepted"],
    "description": "Webhook production CRM"
  }'
```

Réponse typique :

```json
{
  "success": true,
  "message": "Webhook created successfully",
  "data": {
    "id": 456,
    "url": "https://example.com/yadulink/webhook",
    "events": ["message.received", "connection.accepted"],
    "active": true,
    "secret": "64 caractères hexadécimaux"
  }
}
```

:::warning
Le secret de signature ne s'affiche qu'une fois. Gardez-le comme un mot de passe : ne l'exposez pas dans un navigateur ou dans un log.
:::

## Payload reçu

Tous les événements ont la même enveloppe. Seul `data` change. Exemple pour une réponse LinkedIn :

```json
{
  "id": "evt_4d7e5526b7ee50dcbc6947364d0e45e3",
  "event": "message.received",
  "api_version": "v1",
  "schema_version": "2026-05-11",
  "created_at": "2026-12-29T20:09:12.368712+00:00",
  "timestamp": "2026-12-29T20:09:12.368712+00:00",
  "delivery": {
    "id": 123,
    "attempt": 1,
    "max_attempts": 5,
    "webhook_id": 456
  },
  "account": {
    "user_id": 789,
    "email": "user@example.com"
  },
  "data": {
    "message": {
      "id": 4821,
      "type": "received",
      "content": "Bonjour, votre offre m'intéresse. On en parle jeudi ?",
      "sender_name": "Claire Martin",
      "sender_linkedin_url": "https://www.linkedin.com/in/claire-martin",
      "chat_id": "conversation-1",
      "is_group": false,
      "has_attachments": false,
      "received_at": "2026-12-29T20:09:12.334008+00:00"
    },
    "lead": {
      "id": 48213,
      "full_name": "Claire Martin",
      "link": "https://www.linkedin.com/in/claire-martin",
      "status": "Intéressé",
      "list_id": 512
    }
  }
}
```

Identifiants importants :

| Champ | Usage |
| --- | --- |
| `id` | Identifiant stable de l'événement métier |
| `delivery.id` | Identifiant de la tentative de livraison |
| `delivery.attempt` | Numéro de tentative |
| `api_version` | Version de l'API qui produit l'événement |
| `schema_version` | Version du schéma de payload |

Si Yadulink retente une livraison, `id` reste identique. Utilisez-le pour dédupliquer côté client.

### Contenu de `data` par événement

| Événement | Contenu de `data` |
| --- | --- |
| `message.received` | `message` : le texte, la personne et son profil, comme ci-dessus ; `lead` |
| `connection.accepted` | `contact`, `accepted_at` et `lead` |
| `lead.created` | `lead` et `list_id` |
| `lead.status_changed` | `lead`, `old_status` et `new_status` |
| `job.completed`, `job.failed`, `job.canceled` | Le job, comme dans [`GET /jobs/{job_id}`](/api/actions-et-jobs/) : `id`, `operation`, `status`, `result`, `error`, `credits`… |

Avec un message ou une nouvelle relation, `lead` est la personne dans vos listes Yadulink, avec tous les champs de l'exemple « changement de statut ». Il vaut `null` si elle n'est dans aucune liste.

Pour retrouver la personne dans votre CRM, utilisez `lead.link` : l'adresse qui accompagne un message contient souvent un identifiant interne de LinkedIn.

Une nouvelle relation, absente de vos listes :

```json
{
  "contact": {
    "full_name": "Claire Martin",
    "linkedin_url": "https://www.linkedin.com/in/claire-martin",
    "public_identifier": "claire-martin",
    "profile_picture_url": "https://..."
  },
  "accepted_at": "2026-12-29T18:40:00+00:00",
  "lead": null
}
```

Un changement de statut :

```json
{
  "lead": {
    "id": 48213,
    "full_name": "Claire Martin",
    "first_name": "Claire",
    "last_name": "Martin",
    "position": "Head of Sales",
    "company_name": "Acme Studio",
    "location": "Lyon, France",
    "link": "https://www.linkedin.com/in/claire-martin",
    "status": "Intéressé",
    "list_id": 512,
    "created_at": "2026-12-29T09:30:00+00:00"
  },
  "old_status": "À contacter",
  "new_status": "Intéressé"
}
```

Les champs `email` et `phone` d'un lead sont présents mais toujours vides.

## Headers envoyés

Yadulink ajoute des headers utiles :

```http
X-Yadulink-Event: job.completed
X-Yadulink-Event-Id: evt_xxx
X-Yadulink-Webhook-Id: 456
X-Yadulink-Delivery-Id: 123
X-Yadulink-Delivery-Attempt: 1
X-Yadulink-Api-Version: v1
X-Yadulink-Schema-Version: 2026-05-11
X-Yadulink-Signature: t=...,v1=...
```

## Vérifier la signature

Yadulink signe le corps exact de la requête avec HMAC-SHA256.

Header :

```http
X-Yadulink-Signature: t=timestamp,v1=signature
```

Payload signé :

```text
timestamp.raw_json_payload
```

Exemple Node.js :

```js
import crypto from "node:crypto";

function verifyYadulinkSignature({ rawBody, signatureHeader, secret }) {
  const parts = Object.fromEntries(
    signatureHeader.split(",").map((part) => part.split("="))
  );

  const timestamp = parts.t;
  const signature = parts.v1;

  if (!timestamp || !signature) {
    return false;
  }

  const signedPayload = `${timestamp}.${rawBody}`;
  const expected = crypto
    .createHmac("sha256", secret)
    .update(signedPayload)
    .digest("hex");

  const received = Buffer.from(signature);
  const computed = Buffer.from(expected);
  return received.length === computed.length && crypto.timingSafeEqual(received, computed);
}
```

Exemple Python :

```python
import hashlib
import hmac


def verify_yadulink_signature(raw_body: bytes, signature_header: str, secret: str) -> bool:
    parts = dict(part.split("=", 1) for part in signature_header.split(",") if "=" in part)
    signed_payload = parts.get("t", "").encode() + b"." + raw_body
    expected = hmac.new(secret.encode(), signed_payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts.get("v1", ""))
```

:::warning
Vérifiez la signature sur le corps brut, avant parsing JSON. Si votre framework modifie le body avant vérification, la signature ne correspondra plus.
:::

Pour refuser une ancienne requête renvoyée par quelqu'un d'autre, comparez aussi `t` à l'heure actuelle : quelques minutes d'écart suffisent.

## Retries

Votre outil a 30 secondes pour répondre avec un code `2xx`. Yadulink retente automatiquement les erreurs temporaires :

- timeout ;
- erreur réseau ;
- HTTP `408` ;
- HTTP `409` ;
- HTTP `425` ;
- HTTP `429` ;
- HTTP `5xx`.

Yadulink ne retente pas les erreurs considérées comme non récupérables :

- HTTP `400` ;
- HTTP `401` ;
- HTTP `403` ;
- HTTP `404` ;
- HTTP `410`.

Une redirection est aussi un échec : donnez l'adresse finale.

Yadulink essaie 5 fois en tout, après 1, 2, 4 puis 8 minutes.

## Santé des webhooks

Lire l'état :

```bash
curl https://app.yadulink.com/api/v1/webhooks/health \
  -H "Authorization: Bearer yd_votre_cle_api"
```

Le payload expose les endpoints à surveiller, les compteurs d'échec et les dernières deliveries en erreur.

Après 10 échecs de suite, Yadulink désactive l'endpoint pour éviter une boucle d'échecs, et vous prévient par email. Une livraison réussie remet le compteur à zéro.

La page [Webhooks](https://app.yadulink.com/integrations/webhooks) de Yadulink montre la raison et permet de le réactiver.

Pour réactiver avec l'API :

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/activate \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api"
```

## Tester un webhook

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/test \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api"
```

Yadulink envoie un événement `test`. Il vérifie que votre adresse répond, sans exemple de message ni de lead.

## Rejouer une livraison

1. Listez les deliveries :

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/deliveries \
  -H "Authorization: Bearer yd_votre_cle_api"
```

2. Rejouez une tentative précise :

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/deliveries/123/replay \
  -X POST \
  -H "Authorization: Bearer yd_votre_cle_api"
```

Le replay garde le même `id` d'événement métier, ce qui permet de dédupliquer côté client.

## n8n, Zapier et Make

Pas de code à écrire. Dans Make, l'application Yadulink crée et supprime le webhook pour vous. Ailleurs, donnez à Yadulink l'adresse créée par le node Webhook de n8n ou par Webhooks by Zapier. Nos guides montrent chaque étape :

- [Yadulink dans n8n](https://yadulink.com/integrations/n8n), avec des workflows à importer ;
- [Yadulink dans Zapier](https://yadulink.com/integrations/zapier) ;
- [Yadulink dans Make](/api/make/).

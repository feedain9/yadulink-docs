---
sidebar_position: 7
title: Utiliser Yadulink dans n8n
description: Utiliser Yadulink dans n8n avec les nodes HTTP Request et Webhook, créer une clé API, lancer des workflows, gérer les crédits, les jobs et les webhooks.
---

# Utiliser Yadulink dans n8n

n8n est l'intégration recommandée pour automatiser Yadulink sans développer une application complète. n8n appelle l'API Yadulink : votre compte, votre abonnement, vos crédits, vos scopes et vos limites de sécurité restent donc contrôlés par Yadulink.

:::warning Le node Yadulink n'est pas encore publié
N'installez aucun paquet npm au nom de Yadulink : nous n'en avons publié aucun, et votre clé API pourrait être volée.

Utilisez les nodes **HTTP Request** et **Webhook** de n8n, qui font la même chose aujourd'hui. Notre [guide Yadulink dans n8n](https://yadulink.com/integrations/n8n) montre chaque étape et donne des workflows à importer. Les passages de cette page qui parlent du node `Yadulink` ou de `Yadulink Trigger` serviront à sa sortie.
:::

## Ce que vous pouvez automatiser

Avec n8n, vous pouvez notamment :

- créer ou mettre à jour des leads depuis un formulaire, un CRM ou une base interne ;
- lire vos listes et vos leads Yadulink ;
- consulter le solde de crédits API ;
- lancer une visite de profil ;
- envoyer une demande de connexion ;
- envoyer un message à un contact éligible ;
- liker ou commenter un post ;
- suivre l'état d'un job ;
- déclencher un workflow quand un job se termine.

## Prérequis

- Un compte Yadulink actif.
- Un abonnement Yadulink actif.
- Un compte LinkedIn connecté dans Yadulink pour les actions LinkedIn.
- Des crédits API disponibles pour les actions payantes.
- Une clé API Yadulink avec les scopes nécessaires.
- Un n8n Cloud ou self-hosted.

## Créer le credential Yadulink

1. Dans Yadulink, ouvrez **Integrations**.
2. Créez une clé API n8n quand l'option est disponible.
3. Copiez la clé.
4. Dans n8n, créez un credential `Yadulink API`.
5. Collez la clé API.
6. Gardez l'URL par défaut :

```text
https://app.yadulink.com/api/v1
```

## Tester la connexion

Ajoutez un node `Yadulink`.

Paramètres :

| Champ | Valeur |
| --- | --- |
| Resource | `Account` |
| Operation | `Get Current User` |

Si la connexion fonctionne, Yadulink renvoie les informations du compte authentifié.

Tests utiles ensuite :

| Test | Ce qu'il vérifie |
| --- | --- |
| `Account > Get Account Status` | Abonnement, éligibilité API, connexion LinkedIn |
| `Account > Get Limits` | Limites et budgets disponibles |
| `Credits > Get Balance` | Solde de crédits |
| `Account > Get Developer Manifest` | Contrat API exploitable par les utilisateurs avancés |

## Utiliser le node HTTP Request

Si une opération n'existe pas encore dans le community node, vous pouvez utiliser le node HTTP Request natif de n8n.

Configuration :

| Champ | Valeur |
| --- | --- |
| Method | Selon endpoint |
| URL | `https://app.yadulink.com/api/v1/...` |
| Authentication | Header Auth |
| Header | `Authorization: Bearer yd_votre_cle_api` |
| Body Content Type | JSON |

Le schéma OpenAPI est disponible ici :

```text
GET https://app.yadulink.com/api/v1/openapi.json
```

## Workflow recommandé : créer un lead

Cas d'usage : un formulaire ou un CRM envoie un prospect dans n8n, puis n8n crée le lead dans Yadulink.

Le node HTTP Request envoie `POST https://app.yadulink.com/api/v1/leads` avec ce body :

```json
{
  "list_id": 123,
  "full_name": "Ada Lovelace",
  "company_name": "Analytical Engines",
  "position": "Founder",
  "link": "https://www.linkedin.com/in/example"
}
```

`link` est l'adresse du profil LinkedIn. Sans elle, Yadulink ne peut pas contacter la personne.

Clé d'idempotence recommandée, dans le header `Idempotency-Key` :

```text
{{$json.external_id}}-create-lead
```

Si le CRM rejoue l'événement, Yadulink ne recrée pas un doublon.

## Workflow recommandé : lancer une action

Cas d'usage : créer un lead puis visiter son profil.

Étapes :

1. Node déclencheur : webhook n8n, CRM, Google Sheets ou autre source.
2. Node Yadulink : créer ou mettre à jour le lead.
3. Node Yadulink : `Action > Create Job`.
4. La réponse donne `planned_for`, la date à laquelle l'action part. Voir [Quand l'action part](/api/actions-et-jobs/#quand-laction-part).
5. Pour la suite, un second workflow démarre avec `Yadulink Trigger` et branche selon `data.status`.

Statuts possibles :

- `queued`
- `running`
- `completed`
- `failed`
- `canceled`

L'action peut partir le lendemain : n'attendez pas son résultat dans le même workflow.

## Workflow recommandé : recevoir les résultats par webhook

Avec `Yadulink Trigger`, vous pouvez écouter :

- `job.completed`
- `job.failed`
- `job.canceled`
- `lead.created`
- `lead.status_changed`

Le trigger crée le webhook dans Yadulink quand le workflow est activé et le supprime quand il est désactivé.

La vérification HMAC est prise en charge par le node.

## Gérer les crédits dans n8n

Avant une action en volume :

1. Utilisez `Credits > Get Balance`.
2. Utilisez `Credits > Quote Action`.
3. Comparez `total_cost` et `balance.available`.
4. Arrêtez le workflow si `can_run` vaut `false`.

Exemple de seuil :

```text
Si available < 150, arrêter le workflow et envoyer une alerte.
```

Ce contrôle évite les workflows qui échouent au milieu d'une boucle.

## Idempotence dans n8n

Utilisez une clé d'idempotence sur toute opération qui crée ou modifie quelque chose.

Exemples :

```text
{{$execution.id}}-{{$itemIndex}}-create-lead
{{$json.external_id}}-create-lead
{{$json.crm_id}}-send-message-step-1
{{$json.linkedin_url}}-profile-visit-{{$now.format("yyyy-MM-dd")}}
```

Bonnes pratiques :

- Utilisez un identifiant métier stable quand il existe.
- Ajoutez `{{$itemIndex}}` si une même exécution traite plusieurs items.
- Ne réutilisez pas la même clé pour une opération différente.
- Gardez la clé identique si vous voulez que le retry soit dédupliqué.

## Erreurs fréquentes dans n8n

| Code | Cause | Action |
| --- | --- | --- |
| `invalid_api_key` | Clé absente ou incorrecte | Vérifier le credential |
| `subscription_required` | Abonnement inactif | Réactiver Yadulink |
| `insufficient_scope` | Scope manquant | Recréer une clé avec le bon preset |
| `insufficient_api_credits` | Solde trop bas | Acheter des crédits ou réduire le volume |
| `action_queue_full` | Plus de place dans les 7 jours pour cette action | Relancer plus tard ou réduire le volume |
| `linkedin_account_required` | LinkedIn non connecté | Reconnecter LinkedIn dans Yadulink |
| `idempotency_key_reused` | Même clé avec payload différent | Corriger la clé d'idempotence |
| `rate_limit_exceeded` | Plus de 300 requêtes dans la minute | Ajouter un Wait entre les items |

## Checklist de production

- Tester sur un seul lead avant une boucle.
- Ajouter une clé d'idempotence à chaque mutation.
- Vérifier le solde avant les gros volumes.
- Utiliser les webhooks de jobs quand c'est possible.
- Garder la clé API dans les credentials n8n.
- Ajouter un Wait dans les boucles.
- Ne pas lancer deux workflows qui contactent le même lead en même temps.
- Prévoir une branche d'erreur pour `insufficient_api_credits` et `action_queue_full`.

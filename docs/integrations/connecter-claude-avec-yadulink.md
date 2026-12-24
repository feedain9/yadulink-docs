---
sidebar_position: 1
title: Connecter Claude avec Yadulink
---

# Connecter Claude avec Yadulink

Yadulink expose un serveur MCP distant qui permet à Claude d'accéder à tes données Yadulink et de piloter tes actions de prospection LinkedIn depuis une conversation Claude.

Une fois le connecteur activé, tu peux demander à Claude de préparer un brief prospect, d'analyser tes séquences, de repérer les contacts prioritaires du jour, d'écrire et de programmer tes posts ou de répondre à tes commentaires.

## Pourquoi connecter Claude à Yadulink ?

Quand tu prospectes sur LinkedIn, tu dois souvent passer d'une étape à l'autre manuellement : trouver les bons profils, construire une liste, identifier les signaux utiles, écrire un message, suivre les réponses, puis comprendre ce qui a fonctionné.

Avec Claude connecté à Yadulink, tu peux piloter ce travail depuis une conversation. Claude garde le contexte, appelle les outils Yadulink quand c'est nécessaire et t'aide à transformer une intention de prospection en action concrète.

## Prérequis

- Un compte Yadulink. Tu as 14 jours d'essai si tu découvres Yadulink, et 7 jours offerts si ton essai ou ton abonnement est terminé. Sans carte bancaire.
- Ton compte LinkedIn connecté dans Yadulink.
- Un compte Claude. Toutes les formules conviennent, même la gratuite.

:::info
Le connecteur utilise OAuth. Claude te redirige vers Yadulink pour autoriser l'accès, puis récupère uniquement les données et actions disponibles pour ton compte.
:::

## Vérifier la connexion LinkedIn dans Yadulink

Avant de connecter Claude, assure-toi que LinkedIn est bien synchronisé dans Yadulink.

1. Ouvre **Yadulink > Paramètres > Système**.
2. Vérifie que ton compte LinkedIn apparaît comme connecté.
3. Si besoin, clique sur **Synchroniser** ou **Reconnecter LinkedIn**.

Cette étape est importante : Claude utilise Yadulink comme passerelle. Si LinkedIn n'est pas connecté dans Yadulink, Claude ne pourra pas préparer correctement tes actions de prospection.

## Connexion en un clic

1. Clique sur **[Ajouter Yadulink à Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Yadulink&connectorUrl=https%3A%2F%2Fmcp.yadulink.com%2Fmcp%2F)**.
2. Claude s'ouvre avec le nom et l'adresse de Yadulink déjà remplis. Garde les réglages proposés, puis confirme. S'il te demande une méthode de connexion, choisis **OAuth**.
3. Quand Claude affiche **Connecter**, clique dessus. Il peut le demander tout de suite, ou à ta première demande.
4. Yadulink s'ouvre : connecte-toi, vérifie le compte utilisé, puis autorise l'accès.

Le connecteur Yadulink apparaît alors comme connecté dans Claude.

:::info Formules Team et Enterprise
Seul un propriétaire de l'organisation peut ajouter le connecteur, dans **Paramètres de l'organisation > Connecteurs**. Chaque membre se connecte ensuite avec son propre compte Yadulink.
:::

## Connexion à la main

Si le lien ne s'ouvre pas, ajoute Yadulink toi-même :

1. Dans Claude, ouvre la [page Connecteurs](https://claude.ai/customize/connectors).
2. Clique sur **Ajouter**, puis sur **Ajouter un connecteur personnalisé**.
3. Colle l'adresse `https://mcp.yadulink.com/mcp/`, puis clique sur **Continuer**.
4. Donne-lui le nom `Yadulink`. La méthode de connexion est **OAuth**. Garde les autres réglages proposés : Yadulink n'a pas besoin d'identifiant client.
5. Clique sur **Ajouter**, puis sur **Connecter** pour autoriser l'accès.

## Faire un premier essai

Commence par une demande simple, puis valide les actions importantes avant exécution :

```text
Utilise le connecteur Yadulink pour trouver 100 agences marketing à Paris, cibler les fondateurs, importer les contacts dans une liste, puis attendre ma validation avant de lancer une séquence.
```

## Activer le connecteur dans une conversation

Dans une nouvelle conversation Claude :

1. Clique sur le bouton **+** ou sur le menu des outils.
2. Ouvre **Connecteurs**.
3. Active **Yadulink** pour la conversation.

Claude peut maintenant appeler les outils Yadulink quand ta demande le nécessite.

## Exemples de demandes utiles

Tu peux commencer avec des prompts simples :

```text
Résume mes priorités de contact Yadulink pour aujourd'hui.
```

```text
Prépare un brief sur ce prospect avant que je lui réponde : [nom ou URL LinkedIn].
```

```text
Analyse les fuites de mes séquences sur les 30 derniers jours et propose les trois actions les plus importantes.
```

```text
Montre-moi les messages de ma séquence « Fondateurs SaaS ». Propose une première relance plus courte et attends ma validation.
```

```text
Trouve des VP Sales dans des SaaS B2B en France, prévisualise la recherche, puis attends ma validation avant l'import.
```

```text
À partir de mes meilleures conversations, déduis l'ICP qui répond le mieux et propose une nouvelle recherche LinkedIn.
```

```text
Lis mes 10 derniers posts LinkedIn et écris le prochain dans le même style. Mentionne Marie Dupont.
```

```text
Quels commentaires attendent ma réponse sous mon dernier post ? Prépare une réponse pour chacun.
```

```text
Crée un fil d'actu avec ces cinq profils LinkedIn, puis montre-moi leurs derniers posts.
```

## Ce que Claude peut faire avec Yadulink

**Prospection**

- te dire qui contacter aujourd'hui et retrouver les opportunités oubliées ;
- préparer un brief avant un échange avec un prospect ;
- prévisualiser une recherche de leads, puis créer la liste ;
- préparer une séquence, la lancer, la mettre en pause ou la reprendre ;
- changer les textes et les délais d'une séquence, même déjà lancée ;
- montrer où tes séquences perdent des prospects et proposer des améliorations.

**Messagerie et CRM**

- résumer ta boîte LinkedIn et lire une conversation ;
- préparer une réponse, la laisser en brouillon dans ton inbox ou l'envoyer ;
- changer le statut d'un contact, ajouter une note ou une étiquette ;
- lister tous les contacts d'un statut, avec leur date de relance et leur dernier message.

**Posts**

- écrire un post, le garder en brouillon, le programmer ou le publier ;
- ajouter jusqu'à 20 images, un PDF ou une vidéo MP4, et jusqu'à 3 commentaires épinglés ;
- mentionner une personne ou une page dans le post ou dans un commentaire ;
- lire tes posts et leurs statistiques, même ceux que tu as publiés directement sur LinkedIn.

**Commentaires et fils d'actu**

- lire les commentaires d'un post et y répondre, au bon endroit ;
- aimer ou commenter un post ;
- créer un fil d'actu avec les personnes à suivre, puis lire leurs derniers posts.

Rien ne part sur LinkedIn sans ton accord. Quand une action ne peut pas partir tout de suite, par exemple en dehors de tes horaires d'envoi, Yadulink la prévoit et elle part toute seule. Demande à Claude de te montrer ce qui est prévu ou de l'annuler.

## Modifier une séquence déjà lancée

Demande à Claude de changer le texte d'un message, d'une relance ou d'une note d'invitation. Il te montre le nouveau texte et attend ton accord. Tu n'as pas besoin de mettre la séquence en pause.

- **Le nouveau texte** sert pour tous les messages qui ne sont pas encore partis. Les messages déjà envoyés ne changent pas.
- **Le nouveau délai** sert pour les contacts qui terminent l'étape à partir de maintenant. Ceux qui attendent déjà gardent leur date.
- **Les étapes** d'une séquence lancée ne peuvent pas être ajoutées ni supprimées.

Si ta séquence a des branches, Claude peut changer ses textes, mais pas ses délais.

## Mentionner quelqu'un

Donne simplement le nom de la personne ou de la page. Claude cherche le profil sur LinkedIn. S'il en trouve plusieurs, il te demande lequel choisir. Tu peux aussi lui donner le lien du profil.

## Ajouter un fichier de ton ordinateur

Claude voit une image collée dans la conversation, mais il ne peut pas l'envoyer lui-même. Demande-lui un lien d'envoi : il te donne une page où déposer tes images, ton PDF ou ta vidéo. Dis-lui ensuite de les ajouter au post.

## Ce que coûtent les actions

Ton abonnement comprend 250 crédits par mois. Lire ce qui est déjà dans Yadulink, écrire un brouillon ou modifier ton CRM ne coûte rien.

| Action demandée à Claude | Crédits |
| --- | ---: |
| Aimer un post ou visiter un profil | 2 |
| Lire sur LinkedIn une page de commentaires, les posts d'un profil ou la suite d'un fil d'actu | 2 |
| Commenter ou répondre à un commentaire | 8 |
| Envoyer un message ou une invitation | 10 |
| Publier un post | 10 |
| Créer une liste | 1, plus 1 par contact |
| Préparer une séquence | 5 |

Si une action échoue ou si tu l'annules, ses crédits te sont rendus.

## Bonnes pratiques

- Demande toujours une prévisualisation avant de lancer un import ou une séquence.
- Donne à Claude un ICP clair : rôle, secteur, zone géographique, taille d'entreprise et signaux à exclure.
- Vérifie les actions d'écriture avant de les valider.
- Désactive le connecteur dans les conversations qui n'ont pas besoin d'accéder à Yadulink.

## Résoudre les problèmes courants

### Claude ne voit pas le connecteur

Vérifie que Yadulink est bien dans [tes connecteurs](https://claude.ai/customize/connectors/yours), puis active-le dans la conversation en cours.

### Yadulink est dans Claude, mais il n'affiche aucun outil

Ton compte Yadulink n'est pas lié à Claude. Cela peut arriver aux connecteurs ajoutés en novembre ou en décembre 2026. Depuis le 24 décembre 2026, Yadulink demande la connexion dès le départ, mais Claude ne permet pas de modifier un connecteur déjà ajouté. Il faut donc le remettre :

1. Dans Claude, ouvre [tes connecteurs](https://claude.ai/customize/connectors/yours).
2. Clique sur **Yadulink**, ouvre le menu à trois points, puis clique sur **Supprimer**.
3. [Ajoute Yadulink à Claude](#connexion-en-un-clic) de nouveau et autorise l'accès.

Tes listes, tes séquences et tes conversations ne bougent pas.

### Claude dit qu'il ne peut pas publier un post ou répondre à un commentaire

Ta connexion date sans doute d'avant septembre 2026. Elle n'a pas les autorisations ajoutées depuis : tes posts, les commentaires et l'envoi de messages.

1. Dans Claude, ouvre [tes connecteurs](https://claude.ai/customize/connectors/yours).
2. Clique sur **Yadulink**, puis sur **Déconnecter**.
3. Clique sur **Connecter** et autorise l'accès.

Tes listes, tes séquences et tes conversations ne bougent pas.

### L'autorisation tourne en boucle

Reconnecte-toi sur `https://app.yadulink.com`, puis relance la connexion depuis Claude.

### Claude indique que LinkedIn n'est pas connecté

Retourne dans **Yadulink > Paramètres > Système** et clique sur **Reconnecter LinkedIn**.

### Claude Desktop ne fonctionne pas avec `claude_desktop_config.json`

Pour le serveur MCP distant de Yadulink, ajoute le connecteur depuis la [page Connecteurs](https://claude.ai/customize/connectors) de Claude. Le fichier `claude_desktop_config.json` sert aux serveurs MCP locaux, pas à ce connecteur distant.

## Vidéo de démonstration

<iframe
  width="100%"
  height="420"
  src="https://www.youtube.com/embed/pauObl0A-O0"
  title="Connecter Claude avec Yadulink"
  frameBorder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
/>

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

- Un compte Yadulink actif.
- Ton compte LinkedIn connecté dans Yadulink.
- Un compte Claude avec accès aux connecteurs personnalisés.
- Une session ouverte sur `https://app.yadulink.com` au moment de l'autorisation.

:::info
Le connecteur utilise OAuth. Claude te redirige vers Yadulink pour autoriser l'accès, puis récupère uniquement les données et actions disponibles pour ton compte.
:::

## Vérifier la connexion LinkedIn dans Yadulink

Avant de connecter Claude, assure-toi que LinkedIn est bien synchronisé dans Yadulink.

1. Ouvre **Yadulink > Paramètres > Système**.
2. Vérifie que ton compte LinkedIn apparaît comme connecté.
3. Si besoin, clique sur **Synchroniser** ou **Reconnecter LinkedIn**.

Cette étape est importante : Claude utilise Yadulink comme passerelle. Si LinkedIn n'est pas connecté dans Yadulink, Claude ne pourra pas préparer correctement tes actions de prospection.

## Connexion pas à pas

### Étape 1 - Ouvrir Claude

Rends-toi sur [claude.ai](https://claude.ai/) ou ouvre Claude Desktop.

### Étape 2 - Ouvrir les connecteurs

Dans Claude, ouvre **Paramètres > Connecteurs**.

Sur un compte Team ou Enterprise, le propriétaire de l'espace peut devoir ajouter le connecteur côté organisation avant que chaque utilisateur puisse se connecter individuellement.

### Étape 3 - Ajouter Yadulink

Dans Claude, ajoute un connecteur personnalisé avec les informations suivantes :

| Champ | Valeur |
| --- | --- |
| Nom du connecteur | `Yadulink` |
| URL du connecteur | `https://mcp.yadulink.com/mcp/` |
| Authentification | OAuth |

Laisse les champs avancés OAuth vides si Claude les affiche : Yadulink supporte l'enregistrement dynamique du client OAuth.

### Étape 4 - Connecter ton compte Yadulink

Après l'ajout du connecteur, clique sur **Connecter** dans Claude.

Claude ouvre une page d'autorisation Yadulink.

### Étape 5 - Accepter la connexion

1. Connecte-toi à Yadulink si ce n'est pas déjà fait.
2. Vérifie le compte utilisé.
3. Autorise l'accès demandé.

### Étape 6 - Revenir dans Claude

Quand l'autorisation est terminée, le connecteur Yadulink apparaît comme connecté dans Claude.

### Étape 7 - Vérifier l'état du connecteur

Dans Claude, vérifie que le connecteur est disponible. Le bouton peut passer en **Configurer** ou afficher l'état connecté selon l'interface Claude.

### Étape 8 - Tester avec un premier prompt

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

Vérifie que le connecteur est bien ajouté dans **Paramètres > Connecteurs**, puis active-le dans la conversation en cours.

### Claude dit qu'il ne peut pas publier un post ou répondre à un commentaire

Ta connexion date sans doute d'avant septembre 2026. Elle n'a pas les autorisations ajoutées depuis : tes posts, les commentaires et l'envoi de messages.

1. Dans Claude, ouvre **Paramètres > Connecteurs**.
2. Clique sur **Yadulink**, puis sur **Déconnecter**.
3. Clique sur **Connecter** et autorise l'accès.

Tes listes, tes séquences et tes conversations ne bougent pas.

### L'autorisation tourne en boucle

Reconnecte-toi sur `https://app.yadulink.com`, puis relance la connexion depuis Claude.

### Claude indique que LinkedIn n'est pas connecté

Retourne dans **Yadulink > Paramètres > Système** et clique sur **Reconnecter LinkedIn**.

### Claude Desktop ne fonctionne pas avec `claude_desktop_config.json`

Pour le serveur MCP distant de Yadulink, ajoute le connecteur depuis **Paramètres > Connecteurs** dans Claude. Le fichier `claude_desktop_config.json` sert aux serveurs MCP locaux, pas à ce connecteur distant.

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

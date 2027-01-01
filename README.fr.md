# Kelki — serveur MCP (distant)

**Kelki** transforme un besoin écrit avec des mots simples en demande de rappel envoyée aux professionnels du bon métier
dans le secteur de la personne — plombiers, électriciens, serruriers, couvreurs, experts-comptables, avocats,
déménageurs et plus de 1 000 autres métiers — dans **21 pays et 13 langues**. Le service est gratuit pour la personne
qui demande.

Ce dépôt contient **seulement de la documentation** : comment brancher un assistant IA sur le serveur MCP de Kelki.
Le serveur est exploité par Kelki ; aucun code, aucune clé et aucune donnée ne sont publiés ici.

- Adresse MCP : `https://kelki.ai/mcp` (HTTP « streamable », sans authentification)
- Nom dans le registre : `ai.kelki/kelki`
- Page du connecteur : https://kelki.ai/fr/fr/connecteur-mcp/
- Portail développeurs (API) : https://kelki.ai/developers/fr/

## Outils

- `trouver_service` : trouve les métiers qui correspondent à un besoin écrit dans n'importe quelle langue.
- `lister_prestations` : prestations, délais possibles et texte exact de consentement d'un métier.
- `verifier_lieu` : vérifie une ville ou un code postal.
- `demander_rappel` : crée la demande et envoie à la personne un lien de confirmation par e-mail.

## Le consentement d'abord

Rien n'est transmis à un professionnel tant que la personne n'a pas cliqué sur « Confirmer ma demande » dans l'e-mail
(lien valable 48 h). Sans clic, la demande et les coordonnées sont supprimées.

## Usage loyal

Le connecteur sert à **utiliser** le service : une personne, un besoin. Les réponses sont volontairement limitées et le
débit est plafonné ; l'extraction en masse est interdite.
Conditions : https://kelki.ai/fr/fr/conditions-d-utilisation/ · Confidentialité : https://kelki.ai/fr/fr/politique-de-confidentialite/

Aide et support : une question, un problème, une idée ? Écrivez-nous, nous répondons à chaque message.

- Page support : https://kelki.ai/fr/fr/contact/
- E-mail : contact@kelki.ai
- Développeurs : https://kelki.ai/developers/en/support/

<p align="center"><img src="assets/social-preview.png" alt="Kelki" width="720"></p>

# Kelki — serveur MCP distant, agent A2A et skills

**La version agentique de la mise en relation.** Kelki transforme un besoin écrit avec des mots simples en demande de
rappel envoyée aux professionnels du bon métier dans le secteur de la personne — plombiers, électriciens, serruriers,
couvreurs, experts-comptables, avocats, déménageurs et plus de 1 000 autres métiers — dans **21 pays et 13 langues**.
Le service est gratuit pour la personne qui demande.

Ce dépôt contient la **documentation**, des **exemples de configuration**, des **tutoriels** et des **skills** pour
brancher un assistant IA sur le serveur MCP de Kelki. Le serveur est exploité par Kelki : aucun code, aucune clé et
aucune donnée ne sont publiés ici.

## Se brancher

- Adresse MCP : `https://kelki.ai/mcp` (HTTP « streamable », **sans clé ni compte**)
- Nom dans le registre : `ai.kelki/kelki`
- Page du connecteur : https://kelki.ai/fr/fr/connecteur-mcp/
- Portail développeurs (API) : https://kelki.ai/developers/fr/

```json
{ "mcpServers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

Tutoriels (en anglais) : [Claude](docs/tutorials/claude.md) · [ChatGPT](docs/tutorials/chatgpt.md) ·
[Gemini CLI](docs/tutorials/gemini-cli.md) · [Cursor, VS Code, Windsurf, Cline](docs/tutorials/ide.md) ·
[Codex, Goose, Mistral](docs/tutorials/other-agents.md) · [n8n, Make](docs/tutorials/automation.md) ·
[Python / TypeScript](docs/tutorials/build-your-own-client.md) · [API REST](docs/tutorials/rest-api.md) ·
[A2A](docs/tutorials/a2a.md).

## Outils

- `trouver_service` : trouve les métiers qui correspondent à un besoin écrit dans n'importe quelle langue.
- `lister_prestations` : prestations, délais possibles et texte exact de consentement d'un métier.
- `verifier_lieu` : vérifie une ville ou un code postal.
- `demander_rappel` : crée la demande et envoie à la personne un lien de confirmation par e-mail.

Détails : [référence des outils](docs/tools-reference.md).

## Le consentement d'abord

L'assistant montre le texte exact de consentement et attend le « oui » explicite de la personne. Ensuite, rien n'est
transmis à un professionnel tant que la personne n'a pas cliqué sur « Confirmer ma demande » dans l'e-mail (lien valable
48 h). Sans clic, la demande et les coordonnées sont supprimées.

## Skills

Cinq skills au format ouvert `SKILL.md` : [`find-a-local-pro`](skills/find-a-local-pro/SKILL.md),
[`urgent-home-repair`](skills/urgent-home-repair/SKILL.md), [`plan-a-home-project`](skills/plan-a-home-project/SKILL.md),
[`business-and-advice-services`](skills/business-and-advice-services/SKILL.md),
[`everyday-services`](skills/everyday-services/SKILL.md). Installation dans Claude Code :

```
/plugin marketplace add kelki-ai/kelki-mcp
/plugin install kelki@kelki
```

## Usage loyal

Le connecteur sert à **utiliser** le service : une personne, un besoin. Les réponses sont volontairement limitées et le
débit est plafonné ; l'extraction en masse est interdite. Kelki ne publie ni classement ni avis sur des professionnels
nommés et ne promet ni nombre d'appels, ni délai, ni prix, ni garantie. Les métiers de santé ne sont pas proposés.

## Aide

- Support : https://kelki.ai/fr/fr/contact/ · contact@kelki.ai
- Développeurs : https://kelki.ai/developers/fr/
- Tickets : https://github.com/kelki-ai/kelki-mcp/issues
- Sécurité : [SECURITY.md](SECURITY.md)

Licence : [CC BY 4.0](LICENSE) — voir [NOTICE](NOTICE.md).

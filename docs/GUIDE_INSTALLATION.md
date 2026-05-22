# Guide d'installation — Wiki.js MCP

Ce guide explique comment configurer le serveur MCP Wiki.js pour l'utiliser avec **Claude Code**, **Gemini CLI**, **Antigravity IDE** et **Mistral-Viber**.

---

## Prérequis

- Le dépôt cloné localement : `/Users/eloi/mcp/wiki-js-mcp`
- Python 3.10+ installé
- KeeWeb ouvert pour récupérer le token API Wiki.js

---

## 1. Configuration initiale

### Copier le fichier d'environnement

```bash
cd /Users/eloi/mcp/wiki-js-mcp
cp config/example.env .env
```

### Récupérer le token depuis KeeWeb

Dans KeeWeb, cherche l'entrée **Wiki.js API Token** et copie la valeur du champ `Token`.

### Injecter le token dans le `.env`

```bash
# Remplace YOUR_TOKEN_HERE par le token copié depuis KeeWeb
sed -i '' 's|WIKIJS_TOKEN=.*|WIKIJS_TOKEN=YOUR_TOKEN_HERE|' .env
```

Ou édite manuellement `.env` et mets à jour la ligne :

```dotenv
WIKIJS_API_URL=https://wiki.hupi.io
WIKIJS_DEFAULT_LOCALE=fr
WIKIJS_TOKEN=<token_copié_depuis_keeweb>
```

### Installer les dépendances Python

```bash
./setup.sh
```

---

## 2. Ajouter le MCP dans Claude Code

```bash
claude mcp add wikijs /Users/eloi/mcp/wiki-js-mcp/start-server.sh
```

Ou en éditant manuellement `~/.claude/settings.json` :

```json
{
  "mcpServers": {
    "wikijs": {
      "command": "/Users/eloi/mcp/wiki-js-mcp/start-server.sh"
    }
  }
}
```

Vérifie que le MCP est bien chargé :

```bash
claude mcp list
```

---

## 3. Ajouter le MCP dans Gemini CLI

Édite `~/.gemini/settings.json` (crée le fichier s'il n'existe pas) :

```json
{
  "mcpServers": {
    "wikijs": {
      "command": "/Users/eloi/mcp/wiki-js-mcp/start-server.sh"
    }
  }
}
```

Redémarre Gemini CLI pour que la configuration soit prise en compte.

---

## 4. Ajouter le MCP dans Antigravity IDE

Dans Antigravity IDE, ouvre les paramètres MCP (Settings → MCP Servers) et ajoute une entrée manuelle, ou édite le fichier de configuration MCP du projet :

```json
{
  "mcpServers": {
    "wikijs": {
      "command": "/Users/eloi/mcp/wiki-js-mcp/start-server.sh"
    }
  }
}
```

---

## 5. Ajouter le MCP dans Mistral-Viber

Édite `~/.mistral/mcp.json` (crée le fichier s'il n'existe pas) :

```json
{
  "mcpServers": {
    "wikijs": {
      "command": "/Users/eloi/mcp/wiki-js-mcp/start-server.sh"
    }
  }
}
```

Redémarre Mistral-Viber pour charger la configuration.

---

## Vérification

Pour tester que le serveur démarre correctement :

```bash
/Users/eloi/mcp/wiki-js-mcp/start-server.sh
```

Le serveur doit afficher qu'il est en écoute sans erreur. Arrête-le avec `Ctrl+C` — les clients MCP le gèrent eux-mêmes en production.

---

## Résumé des fichiers clés

| Fichier | Rôle |
|---|---|
| `.env` | Configuration locale (URL + token) |
| `config/example.env` | Template de référence |
| `start-server.sh` | Point d'entrée du serveur MCP |
| `setup.sh` | Installation des dépendances Python |

# NOVA AI — Bot conversationnel mono-salon

Bot Discord IA (via l'API gratuite Groq) qui ne répond que dans **un seul
salon désigné**, sans avoir besoin d'être mentionné : tout message posté
dans ce salon reçoit une réponse automatique, en embed.

## ✨ Fonctionnement

- Configure l'ID d'un salon dans `NOVA_CHANNEL_ID`.
- Dans ce salon, **et uniquement celui-ci**, NOVA AI répond à chaque
  message envoyé par un humain — pas besoin de la mentionner avec `@`.
- Elle ignore silencieusement tout message posté dans n'importe quel autre
  salon du serveur (elle n'a même pas besoin d'y avoir la permission
  d'écrire).
- Ses réponses sont envoyées **en embed** (pas en texte brut), avec un
  découpage automatique en plusieurs embeds si la réponse dépasse la
  limite Discord de 4096 caractères par embed.
- La mémoire de conversation est conservée pour ce salon (les derniers
  échanges, nombre configurable via `MAX_HISTORY`), pour garder des
  réponses cohérentes dans la durée.

## 🛠️ Étape 1 — Créer l'application Discord

1. Va sur https://discord.com/developers/applications
2. "New Application" → nomme-la **NOVA AI** (ou autre)
3. Onglet **Bot** → "Reset Token" → copie le token (➡️ `DISCORD_TOKEN`)
4. Active **MESSAGE CONTENT INTENT** (Bot > Privileged Gateway Intents) —
   obligatoire puisque le bot lit le contenu de chaque message dans le
   salon désigné
5. Onglet **OAuth2 > URL Generator** :
   - Scopes : `bot`
   - Permissions : `Send Messages`, `Embed Links`, `Read Message History`
   - Ouvre l'URL générée pour inviter le bot sur ton serveur

## 🛠️ Étape 2 — Créer la clé API Groq

1. Va sur https://console.groq.com/keys (connexion gratuite, sans carte
   bancaire)
2. "Create API Key" → copie la clé (➡️ `GROQ_API_KEY`)

## 🛠️ Étape 3 — Récupérer l'ID du salon

Active le mode développeur dans Discord (Paramètres > Avancés > Mode
développeur), puis clic droit sur le salon où NOVA AI doit discuter →
Copier l'ID (➡️ `NOVA_CHANNEL_ID`).

## 🛠️ Étape 4 — Configurer les variables d'environnement

Sur Railway : onglet **Variables** de ton service → ajoute toutes les
valeurs listées dans `.env.example`.

## 🚀 Étape 5 — Déployer sur Railway

1. Crée un repo GitHub avec ce projet (le `.gitignore` empêche d'y inclure
   `.env`)
2. Sur [Railway](https://railway.app) : "New Project" → "Deploy from GitHub repo"
3. Vérifie que `package.json` est bien à la racine du repo
4. Ajoute les variables d'environnement (étape 4 ci-dessus)
5. Railway utilise le `Procfile` pour exécuter `node index.js`

**Aucun script à lancer en plus** : dès que le bot affiche "Connectée en
tant que..." dans les logs Railway, il répond immédiatement à tout message
posté dans `NOVA_CHANNEL_ID`.

## 📁 Structure du projet

```
nova-ai-channel-bot/
├── index.js               # Écoute des messages, restriction au salon, réponse en embed
├── package.json
├── Procfile                # Pour Railway
├── .env.example
├── config/
│   └── persona.js           # <-- Personnalité / prompt de NOVA AI (modifiable)
└── utils/
    └── llm.js                # Appel à l'API Groq + mémoire de conversation
```

## ✏️ Personnaliser la personnalité de NOVA AI

Tout se passe dans `config/persona.js`, dans la constante `SYSTEM_PROMPT`.
Tu peux changer le ton, les règles de comportement, le contexte RP, la
langue par défaut, etc. Aucune autre partie du code n'a besoin d'être
modifiée pour ça.

## 🔧 Notes techniques

- Groq propose un vrai tier gratuit (contrairement à l'API Gemini,
  désactivée pour les comptes UE/EEE) : environ 30 requêtes/minute et
  1000 requêtes/jour pour `llama-3.3-70b-versatile`, largement suffisant
  pour un salon de discussion.
- Si tu veux que NOVA AI opère dans plusieurs salons différents, il
  faudrait adapter `NOVA_CHANNEL_ID` en une liste (séparée par des
  virgules, comme `VIEWER_ROLE_IDS` dans d'autres bots NOVA) — dis-le si
  tu veux cette variante.
- La mémoire de conversation est en RAM uniquement : elle est perdue à
  chaque redémarrage du bot (redéploiement Railway inclus). C'est
  volontaire pour rester simple ; dis-le si tu veux une persistance sur
  disque comme pour les autres bots NOVA.

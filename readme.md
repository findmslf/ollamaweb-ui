🧠 OLLAMA + OPEN WEBUI (Docker Compose)

Déploiement local d’Ollama (serveur de modèles LLM) et d’Open WebUI (interface web).
Configuration testée sur Debian avec Docker / Docker Compose.

======================================================================
🚀 DÉMARRAGE RAPIDE
======================================================================
1. Depuis le dossier du projet :
   docker compose up -d

   - Open WebUI : http://127.0.0.1:3000
   - API Ollama (conteneur) : http://127.0.0.1:11435

   Le premier compte créé devient administrateur.
   (Tu peux changer le rôle par défaut via DEFAULT_USER_ROLE dans docker-compose.yml)

======================================================================
📦 TÉLÉCHARGER UN MODÈLE
======================================================================
Installe un modèle dans le conteneur Ollama :

   # Léger :
   curl http://127.0.0.1:11435/api/pull -d '{"name":"phi3:mini"}'

   # Plus costaud :
   curl http://127.0.0.1:11435/api/pull -d '{"name":"llama3.1:8b"}'

   # Vérification :
   curl http://127.0.0.1:11435/api/tags

Ensuite, sélectionne le modèle dans l’interface WebUI.

======================================================================
🧰 COMMANDES UTILES
======================================================================
Voir l’état :
   docker compose ps

Logs :
   docker logs -f ollama
   docker logs -f ollama-webui

Mettre à jour les images :
   docker compose pull && docker compose up -d

Arrêt :
   docker compose down

======================================================================
🔧 CONFIGURATION (extrait docker-compose.yml)
======================================================================
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    environment:
      - OLLAMA_HOST=0.0.0.0:11434
    ports:
      - "127.0.0.1:11435:11434"
    volumes:
      - ollama_data:/root/.ollama

  webui:
    image: ghcr.io/open-webui/open-webui:latest
    container_name: ollama-webui
    restart: unless-stopped
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - DEFAULT_USER_ROLE=user
    depends_on:
      - ollama
    volumes:
      - open_webui_data:/app/backend/data

volumes:
  ollama_data:
  open_webui_data:

======================================================================
🛠️ DÉPANNAGE
======================================================================
- Port déjà utilisé :
   sudo ss -ltnp 'sport = :11434' 'sport = :3000'
   docker ps --filter 'publish=11434' --filter 'publish=3000'

- "Model not selected" :
   Aucun modèle n’est installé → fais un pull (voir plus haut).

- "Account Activation Pending" :
   Le premier compte créé devient admin.  
   Si besoin, mets temporairement DEFAULT_USER_ROLE=admin.

- "Connection Issue or Update Needed" :
   Vérifie que OLLAMA_BASE_URL=http://ollama:11434
   et que l’API répond :
   curl http://127.0.0.1:11435/api/tags

======================================================================
🗂️ STRUCTURE DU PROJET
======================================================================
ollamaweb-ui/
├── docker-compose.yml
├── README.txt
├── requirements.txt
└── .gitignore

======================================================================
📜 LICENCE
======================================================================
MIT (ou la licence de ton choix)


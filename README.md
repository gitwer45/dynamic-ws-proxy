# KLYO Dynamic WS-to-WS Proxy

Relais WebSocket-vers-WebSocket léger et optimisé (Node.js 20 + `ws`), prêt pour être déployé automatiquement sur **Google AI Studio / Google Cloud Run** devant le serveur **Xray-core (VLESS + WebSocket)** sur `45.94.66.250:10000`.

> **Note pour Google AI Studio / Agent** : Voir [GEMINI.md](./GEMINI.md) et [cloudbuild.yaml](./cloudbuild.yaml). Ce dépôt doit être déployé tel quel via `Dockerfile` sur Cloud Run (`port 8080`, `timeout 3600`, `allow-unauthenticated`, `DEFAULT_TARGET_WS=ws://45.94.66.250:10000`) sans le modifier en interface frontend.

## 1. Variables d'environnement

- `PORT` : port d'écoute HTTP/WebSocket (défaut `8080`, standard Cloud Run / AI Studio).
- `DEFAULT_TARGET_WS` : URL WebSocket du VPS backend (défaut déjà configuré : `ws://45.94.66.250:10000`).
- `ROUTES_JSON` *(optionnel)* : JSON associant chaque chemin à un serveur cible précis :
  ```json
  {"/revendeur1":"ws://45.94.66.250:10000/revendeur1"}
  ```

## 2. Déploiement rapide sur Cloud Run

```bash
gcloud run deploy dynamic-ws-proxy \
  --source . \
  --region europe-west1 \
  --port 8080 \
  --timeout 3600 \
  --allow-unauthenticated \
  --set-env-vars "DEFAULT_TARGET_WS=ws://45.94.66.250:10000"
```

## 3. Vérification

- `GET https://<votre-url>/revendeur1` renvoie : `Optimized Dynamic WS-to-WS Proxy is running.`
- `GET https://<votre-url>/healthz` renvoie : `{"ok":true,...}`
- Le trafic WebSocket sur `/revendeur1` est relayé directement vers `ws://45.94.66.250:10000/revendeur1`.

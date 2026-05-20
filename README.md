# n8n su Kubernetes locale (Docker Desktop)

Scopo
- Guida rapida per inizializzare e verificare un'istanza di `n8n` in un cluster Kubernetes locale (es. Docker Desktop) usando i manifest presenti in questa cartella.

Prerequisiti
- Docker Desktop con Kubernetes abilitato (Windows/macOS).
- `kubectl` installato e configurato per il cluster locale.
- Controller Ingress `ingress-nginx` installato e funzionante (necessario per hostname custom).
- Privilegi di amministratore per modificare il file `hosts` locale.

Voci da aggiungere al file hosts (richiede permessi amministratore)
```text
127.0.0.1 n8n.kubernetes.local
127.0.0.1 kubernetes.docker.internal
```

Su Windows: apri il file hosts con Notepad come amministratore:
```pwsh
notepad C:\Windows\System32\drivers\etc\hosts
# aggiungi le righe sopra, salva e chiudi
ipconfig /flushdns
```

Su macOS/Linux (esempio):
```bash
sudo -- sh -c 'echo "127.0.0.1 n8n.kubernetes.local" >> /etc/hosts'
sudo -- sh -c 'echo "127.0.0.1 kubernetes.docker.internal" >> /etc/hosts'
sudo dscacheutil -flushcache  # macOS
sudo systemd-resolve --flush-caches  # Linux (se systemd-resolved)
```

Deploy (step-by-step)
1. Creare il namespace (idempotente):
```bash
kubectl create namespace n8n --dry-run=client -o yaml | kubectl apply -f -
```
2. Applicare la PVC:
```bash
kubectl apply -f n8n-pvc.yaml -n n8n
```
3. Applicare il Deployment:
```bash
kubectl apply -f n8n-deployment.yaml -n n8n
```
4. Applicare il Service:
```bash
kubectl apply -f n8n-service.yaml -n n8n
```
5. Applicare l'Ingress (assicurati che l'host usato nel manifest corrisponda a `n8n.kubernetes.local`):
```bash
kubectl apply -f n8n-ingress.yaml -n n8n
```

Verifiche rapide
```bash
kubectl get ingress -n n8n
kubectl get pods -n n8n
kubectl describe pod <pod-name> -n n8n
kubectl logs -f <pod-name> -n n8n
kubectl get events -n n8n
```

Accesso
- Se l'Ingress è configurato per l'host `n8n.kubernetes.local`, apri `http://n8n.kubernetes.local` nel browser dopo aver aggiunto le voci al file hosts.
- In alternativa (se non usi ingress) puoi esporre con port-forward:
```bash
kubectl port-forward svc/n8n 30078:5678 -n n8n
# poi apri http://localhost:30078
```

Ingress controller
- Assicurati che `ingress-nginx` sia installato. Esempio rapido (seguire la documentazione ufficiale per produzione):
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller/main/deploy/static/provider/kind/deploy.yaml
```

Troubleshooting comune
- Pod in `CrashLoopBackOff`: esegui `kubectl describe pod <pod> -n n8n` e `kubectl logs <pod> -n n8n`.
- Forzare il riavvio dei pod:
```bash
kubectl delete pod -n n8n -l app=n8n
```
- Verificare rollout del deployment:
```bash
kubectl rollout status deployment/<deployment-name> -n n8n
```

Rimozione immagine locale (se necessario)
```bash
docker images --filter "reference=n8nio/n8n*"
docker rmi <IMAGE_ID>
```

Note di sicurezza e comportamento
- Non eseguire comandi distruttivi senza conferma (es. rimozione volumi o immagini).
- Modifiche ai manifest: preferire `kubectl apply` e patch idempotenti; mostrare sempre un diff minimo prima di applicare modifiche importanti.

## Istruzioni AI (token-light)

- Fonte canonica per prompt/istruzioni multi-LLM: `AGENTS.md`.
- Per GitHub Copilot e' presente anche `.github/copilot-instructions.md`, allineato a `AGENTS.md`.

## Uso locale con MCP in VS Code

Questa sezione spiega come usare n8n da VS Code tramite MCP usando la funzione **Instance-level MCP** integrata in n8n (approccio attuale, raccomandato). Le sezioni contrassegnate con **[LEGACY]** descrivono il vecchio approccio basato su `npx n8n-mcp` e Cloudflare Tunnel: possono essere ignorate se Instance-level MCP è attivo.

### 1) Attivare Instance-level MCP dal pannello n8n

**Da fare una sola volta nel pannello di controllo n8n:**

1. Apri n8n all'indirizzo `http://n8n.kubernetes.local`.
2. Vai su **Settings → MCP** (o **Settings → API** a seconda della versione).
3. Abilita **MCP Server** e genera una **MCP API Key** dedicata.
4. L'endpoint MCP è immediatamente disponibile a:
   ```
   http://n8n.kubernetes.local/mcp-server/http
   ```

> Con Instance-level MCP attivo, non serve installare package npm aggiuntivi né aprire tunnel: il server MCP è servito direttamente da n8n tramite Ingress.

### 2) Configurare `.vscode/mcp.json`

Configurazione per Instance-level MCP (la chiave viene chiesta in prompt locale, mai salvata nel repo):

```json
{
  "servers": {
    "n8n-mcp": {
      "type": "http",
      "url": "http://n8n.kubernetes.local/mcp-server/http",
      "headers": {
        "Authorization": "Bearer ${input:n8nApiKey}"
      }
    }
  },
  "inputs": [
    {
      "id": "n8nApiKey",
      "type": "promptString",
      "description": "n8n MCP API key (da Settings → MCP nel pannello n8n)",
      "password": true
    }
  ]
}
```

### 3) Attivare/ricaricare MCP in VS Code

1. Apri il Command Palette (`Ctrl+Shift+P`).
2. Esegui `Developer: Reload Window`.
3. Se necessario, disabilita/riabilita i server MCP dalla UI MCP di VS Code.

### 4) Aggiungere i propri tool MCP

Per aggiungere altri server MCP (es. tool interni), definiscili nello stesso file `.vscode/mcp.json` sotto `servers`.

Esempio generico:

```json
{
	"servers": {
		"my-tools": {
			"command": "node",
			"args": ["./tools/my-mcp-server.js"],
			"env": {
				"MY_API_URL": "${input:myApiUrl}",
				"MY_API_TOKEN": "${input:myApiToken}"
			}
		}
	},
	"inputs": [
		{
			"id": "myApiUrl",
			"type": "promptString",
			"description": "Base URL API",
			"password": false
		},
		{
			"id": "myApiToken",
			"type": "promptString",
			"description": "API token",
			"password": true
		}
	]
}
```

---

> **[LEGACY]** Le sezioni seguenti (5–6) descrivono il vecchio approccio tramite `npx n8n-mcp` e Cloudflare Tunnel, necessario quando n8n non aveva il server MCP integrato. Con **Instance-level MCP** attivo (sezioni 1–4) non sono più necessarie.

### 5) [LEGACY] Se compare errore SSRF

- Evita URL che risolvono a `localhost`, `127.0.0.1` o IP privati quando il server MCP applica policy SSRF strict.
- In ambiente locale, se il client MCP blocca loopback/private IP, usa temporaneamente un endpoint HTTPS pubblico (es. tunnel) e aggiornalo in `.vscode/mcp.json`.
- Dopo ogni cambio config MCP, esegui sempre un reload della finestra VS Code.

### 6) [LEGACY] Tunnel HTTPS con cloudflared (Windows)

Se necessario puoi esporre n8n locale con Cloudflare Tunnel e usare l'URL `https://*.trycloudflare.com` in `.vscode/mcp.json`.

Installazione (una tantum):

```powershell
winget install --id Cloudflare.cloudflared -e --accept-package-agreements --accept-source-agreements
```

Path del binario trovato in questa sessione:

```text
C:\Users\tommaso.ciarella\AppData\Local\Microsoft\WinGet\Packages\Cloudflare.cloudflared_Microsoft.Winget.Source_8wekyb3d8bbwe\cloudflared.exe
```

Avvio tunnel (con n8n gia' esposto in locale su `127.0.0.1:5678`):

```powershell
& "C:\Users\tommaso.ciarella\AppData\Local\Microsoft\WinGet\Packages\Cloudflare.cloudflared_Microsoft.Winget.Source_8wekyb3d8bbwe\cloudflared.exe" tunnel --url http://127.0.0.1:5678 --no-autoupdate
```

Come capire quale URL usare:

1. Dopo l'avvio, cerca nella console la riga con il messaggio `Your quick Tunnel has been created!`.
2. Nella riga successiva trovi l'URL pubblico, ad esempio:

```text
https://rachel-twin-prediction-heights.trycloudflare.com
```

3. Copia quell'URL e incollalo in `.vscode/mcp.json` nel campo `N8N_API_URL` del server `n8n-local`.
4. Ricarica VS Code (`Developer: Reload Window`) per far rileggere la configurazione MCP.

Nota importante:

- L'URL `trycloudflare.com` cambia a ogni nuovo tunnel (se chiudi e riapri cloudflared devi aggiornare di nuovo `N8N_API_URL`).
- Il terminale dove gira cloudflared deve restare aperto.

Verifica rapida:

```powershell
Invoke-WebRequest -Uri "https://<tuo-url>.trycloudflare.com/healthz" -TimeoutSec 10
```

Se risponde, puoi usare i tool MCP (`n8n_list_workflows`, `n8n_get_workflow`, ecc.).

### 7) Sicurezza consigliata

- Non committare token o API key nel repository.
- Usa sempre input con `password: true` per secret in `mcp.json`.
- Se un secret e' stato esposto in passato, ruotalo.

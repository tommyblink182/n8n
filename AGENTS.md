# AGENTS

Istruzioni canoniche (multi-LLM, token-light) per questo repository.

Prompt minimo
```text
Ruolo: esperto Kubernetes + n8n.
Scope: lavora solo sui file del repository.
Prima di rispondere: leggi README.md e manifest in kubernetes/.
Operativita: preferisci kubectl apply/patch/rollout (idempotente), usa -n n8n quando serve.
Sicurezza: chiedi conferma prima di azioni distruttive; non salvare segreti nei file.
Output: italiano, passi numerati, comandi esatti, diff minimo, verifiche finali.
```

Mini modulo MCP (usa solo se rilevante)
```text
Se MCP non funziona: controlla endpoint, header Authorization, e ricarica finestra VS Code.
```

Nota
- `README.md` e' la fonte primaria per runbook e comandi estesi.

# n8n_workflow_test

Repositorio de pruebas para validar el flujo de la plataforma de Bug Management:

```
Plataforma (localhost) → n8n → Jira (ticket + etiqueta `claude`)
  → workflow_dispatch en ESTE repo
  → Claude Code abre un Pull Request en borrador
  → webhook de GitHub → n8n → plataforma (estado `in_review`)
```

Es un sandbox: no contiene codigo de producto. El workflow de `.github/workflows/jira-claude.yml`
es una **copia adaptada** del Action de `AprendeFCS/Aprende2026` (ese Action no se modifica).

## Sitio de Jira

`https://rttndevelop.atlassian.net` · proyecto `DEV`.

El workflow usa `vars.JIRA_BASE_URL` si existe; si no, usa ese sitio por defecto.

## Configuracion pendiente (manual)

1. **Secrets** de Actions:
   - `JIRA_EMAIL` = `zanduva@gmail.com`
   - `JIRA_API_TOKEN` = el API token de ese usuario
   - `ANTHROPIC_API_KEY` (o `CLAUDE_CODE_OAUTH_TOKEN`) → sin esto el Action no corre.
2. **Variables** de Actions (opcionales):
   - `JIRA_BASE_URL` = `https://rttndevelop.atlassian.net`
   - `JIRA_FRONT_LABEL` = `claude`
   - `JIRA_REVIEW_TRANSITION_ID` = id de la transicion que mueve el ticket a "En revision".
3. **Settings → Actions → General**: activar _Allow GitHub Actions to create and approve pull requests_.
4. **Disparar el workflow**. Hay dos formas:

   a) **Desde n8n** (lo usa la plataforma): WF-04 llama a
      `POST /repos/Azzzako/n8n_workflow_test/actions/workflows/jira-claude.yml/dispatches`
      con `{ "ref": "main", "inputs": { "issue_key": "DEV-1" } }`.
      Necesita una credencial de n8n de tipo *Header Auth* con
      `Authorization: Bearer <token de GitHub>` (PAT fino con `Actions: Read and write`
      sobre este repo). Sin esa credencial, el nodo no se genera en el workflow.

   b) **Regla de Jira Automation** (solo UI, no hay API publica para crearla):
      - Trigger: _Field value changed_ → campo `Labels`
      - Condition: JQL `labels = claude AND statusCategory != Done`
      - Action: _Send web request_
        - URL: `https://api.github.com/repos/Azzzako/n8n_workflow_test/actions/workflows/jira-claude.yml/dispatches`
        - Method: `POST`
        - Headers: `Authorization: Bearer <token fine-grained con Actions: Read and write>`, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`
        - Body: `{ "ref": "main", "inputs": { "issue_key": "{{issue.key}}" } }`

5. **Webhook** de GitHub → n8n (ya creado por la plataforma):
   `https://n8n.aprende.org/webhook/github-pr-<prefijo-del-secreto>`, eventos `pull_request`, content type `application/json`.

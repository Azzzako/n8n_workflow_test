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

Diferencias con el original:

- Runner de GitHub (`ubuntu-latest`), sin pasos de bun/lint/test/build, rama base `main`.
- Si `claude` falla, su salida se imprime en el log (el original muere sin mensaje).
- Los tokens de Claude se limpian de espacios y saltos de linea (al copiarlos de la terminal se
  cuela un salto de linea y Claude Code rechaza la cabecera).
- Inputs opcionales `author_name` / `author_email`: el commit lo firma quien envio el bug desde la
  plataforma, con `Co-Authored-By: Claude`. Sin ellos, lo firma `github-actions[bot]`.
- Si existe la GitHub App de la plataforma, el push y el PR los hace la App (con su nombre y
  disparando el CI); si no, `github.token`.

## Sitio de Jira

`https://rttndevelop.atlassian.net` · proyecto `DEV`.

El workflow usa `vars.JIRA_BASE_URL` si existe; si no, usa ese sitio por defecto.

## Configuracion (ya hecha el 2026-12-06)

1. **Secrets** de Actions:
   - `JIRA_EMAIL` / `JIRA_API_TOKEN`: cuenta de `rttndevelop` que comenta en los tickets.
   - `CLAUDE_CODE_OAUTH_TOKEN`: generado con `claude setup-token` (o `ANTHROPIC_API_KEY`).
   - `BUG_APP_PRIVATE_KEY`: clave privada (`.pem`) de la GitHub App de la plataforma.
2. **Variables** de Actions:
   - `JIRA_BASE_URL` = `https://rttndevelop.atlassian.net`
   - `BUG_APP_CLIENT_ID` = App ID (o Client ID) de la GitHub App. Los dos sirven.
   - `JIRA_FRONT_LABEL` (opcional, por defecto `claude`).
   - `JIRA_REVIEW_TRANSITION_ID` (opcional, **sin definir**): id de la transicion que mueve el
     ticket al abrirse el PR. Se ve con la sesion de Jira abierta en
     `https://rttndevelop.atlassian.net/rest/api/2/issue/<KEY>/transitions`.
3. **GitHub App** (`buf-platform-bot`): permisos *Contents* y *Pull requests* en lectura y
   escritura, sin webhook, instalada solo en este repo.
4. **Settings → Actions → General**: _Allow GitHub Actions to create and approve pull requests_.
5. **Disparar el workflow**. Conviven dos formas:

   a) **Desde n8n** (bugs de la plataforma): WF-04 llama a
      `POST /repos/Azzzako/n8n_workflow_test/actions/workflows/jira-claude.yml/dispatches`
      con `{ "ref": "main", "inputs": { "issue_key": "DEV-1", "author_name": "...", "author_email": "..." } }`.
      Usa la credencial de n8n `github-dispatch` (*Header Auth*, `Authorization: Bearer <PAT fino
      con Actions: Read and write sobre este repo>`).

   b) **Regla de Jira Automation** (tickets etiquetados a mano en Jira; solo UI):
      - Trigger: _Field value changed_ → campo `Labels`, *For*: solo **Edit issue** (los tickets de
        la plataforma nacen con la etiqueta y ya los dispara n8n; asi no hay doble ejecucion).
      - Condition: JQL `labels = claude AND statusCategory != Done`
      - Action: _Send web request_ (no pulsar *Validate*: envia la peticion de verdad)
        - URL: `https://api.github.com/repos/Azzzako/n8n_workflow_test/actions/workflows/jira-claude.yml/dispatches`
        - Method: `POST`
        - Headers: `Authorization: Bearer <PAT>` (oculto), `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`
        - Body (custom data): `{ "ref": "main", "inputs": { "issue_key": "{{issue.key}}" } }`

      Si se rota el PAT, hay que cambiarlo en la regla **y** en la credencial de n8n.

6. **Webhook** de GitHub → n8n (ya creado por la plataforma):
   `https://n8n.aprende.org/webhook/github-pr-<prefijo-del-secreto>`, eventos `pull_request`, content type `application/json`.

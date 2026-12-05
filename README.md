# n8n_workflow_test

Repositorio de pruebas para validar el flujo de la plataforma de Bug Management:

```
Plataforma (localhost) → n8n → Jira (ticket + etiqueta `claude`)
  → Jira Automation → workflow_dispatch en ESTE repo
  → Claude Code abre un Pull Request en borrador
  → webhook de GitHub → n8n → plataforma (estado `in_review`)
```

Es un sandbox: no contiene codigo de producto. El workflow de `.github/workflows/jira-claude.yml`
es una **copia adaptada** del Action de `AprendeFCS/Aprende2026` (ese Action no se modifica).

## Configuracion pendiente (manual)

1. **Secrets** de Actions: `ANTHROPIC_API_KEY` (o `CLAUDE_CODE_OAUTH_TOKEN`), `JIRA_EMAIL`, `JIRA_API_TOKEN`.
2. **Variable** de Actions: `JIRA_BASE_URL` = `https://capacitateparaelempleo.atlassian.net`.
3. **Settings → Actions → General**: activar _Allow GitHub Actions to create and approve pull requests_.
4. **Regla de Jira Automation** que dispare este repo:

   - Trigger: _Field value changed_ → campo `Labels`
   - Condition: JQL `labels = claude AND statusCategory != Done`
   - Action: _Send web request_
     - URL: `https://api.github.com/repos/Azzzako/n8n_workflow_test/actions/workflows/jira-claude.yml/dispatches`
     - Method: `POST`
     - Headers: `Authorization: Bearer <token fine-grained con Actions: Read and write>`, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`
     - Body: `{ "ref": "main", "inputs": { "issue_key": "{{issue.key}}" } }`

5. **Webhook** de GitHub → n8n (ya creado por la plataforma):
   `https://n8n.aprende.org/webhook/github-pr-<prefijo-del-secreto>`, eventos `pull_request`, content type `application/json`.

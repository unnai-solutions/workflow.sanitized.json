# n8n-remote-job-digest

Flujo de trabajo en n8n (anonimizado) para recolectar ofertas de empleo remoto, normalizar campos, aplicar un filtro anti-estafa, puntuar encaje técnico, deduplicar contra Google Sheets, resumir con OpenAI y enviar un digest por correo.

## Arquitectura
```text
Schedule Trigger / Gmail (Get many messages)
  → normalizador (Code)
  → Filter (remote) & Cortafuegos anti-estafa (If)
  → Code in JavaScript1 (scoring)
  → Tabla (Google Sheets) & If (dedup)
  → If1 (tier/score) → AI Agent (OpenAI Chat Model)
  → Code in JavaScript (digest) → If2 → Send a message (Gmail) & Append row in sheet (Google Sheets)

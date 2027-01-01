# n8n-remote-job-digest

Pipeline automatizado en n8n (versión anonimizada para portfolio) que ingiere ofertas de empleo remoto vía RSS, aplica un cortafuegos determinista, deduplica contra Google Sheets, evalúa encaje con un agente de OpenAI y envía un digest HTML junto con el registro estructurado.

## Arquitectura

Schedule Trigger -> RSS Read -> normalizador -> Scoring & Keywords
  -> Cortafuegos anti-estafa -> Deduplicación (Set / Google Sheets)
  -> AI Agent (OpenAI) -> Parse & Build Digest
     ├── If (true) -> Gmail (HTML digest)
     └── Split Out (offers) -> Google Sheets (Append row)

## Decisiones clave
- **Ahorro de cuota y ruido:** filtrado por keywords/señales y deduplicación por `dedupe_key` antes de invocar al agente.
- **Trazabilidad sin pérdida:** `Split Out` sobre `offers` para insertar 1 fila por oferta en Sheets, evitando el desfase frente al correo único.
- **Salida estructurada:** parseo de `Score_ia`, `Tier` y resumen en código para ordenar el digest y alimentar el histórico.

## Importación y configuración
1. Importa el JSON en n8n.
2. Reasigna credenciales de **OpenAI**, **Gmail** y **Google Sheets**.
3. Configura el destinatario (`sendTo`), el `documentId`/pestaña de Sheets y la frecuencia del `Schedule Trigger`.

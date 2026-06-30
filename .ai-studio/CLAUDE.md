# AI Studio — datos del estudio

Las instrucciones del Director viven en `/CLAUDE.md` (raíz del proyecto), que Claude Code carga automáticamente.

Esta carpeta contiene la capa de datos que el Director y los subagentes (`.claude/agents/`) leen y actualizan:

- `agents/` — definición humana de rol y responsabilidades de cada agente (fuente de verdad; los subagentes reales en `.claude/agents/` están sincronizados con esto)
- `workflows/` — secuencias de agentes por tipo de trabajo
- `memory/` — vision, roadmap, backlog, decisions, glossary

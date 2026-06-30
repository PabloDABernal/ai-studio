# AI Studio — datos del estudio

Las instrucciones del Director viven en `/CLAUDE.md` (raíz del proyecto), que Claude Code carga automáticamente.

Esta carpeta contiene la capa de datos que el Director y los subagentes (`.claude/agents/`) leen y actualizan:

- `workflows/` — secuencias de agentes por tipo de trabajo
- `memory/` — vision, roadmap, backlog, decisions, glossary

Los roles de cada agente (responsabilidades, prohibiciones, tools) viven solo en `.claude/agents/*.md` — única fuente de verdad, sin duplicado.

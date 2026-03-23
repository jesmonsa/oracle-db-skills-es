---
name: oracle-db-skills-es
description: 100+ guías de Oracle Database en español listas para agentes de IA. Cubre SQL, PL/SQL, performance, seguridad, ORDS, SQLcl, migraciones, DevOps y más. Compatible con Claude, Copilot y Cursor.
version: 1.0.0
repository: https://github.com/jesmonsa/oracle-db-skills-es
original: https://github.com/krisrice/oracle-db-skills
---

# Oracle DB Skills — Español

Colección de 100+ guías de referencia para Oracle Database en español. Cada archivo cubre un tema con explicaciones, ejemplos prácticos, mejores prácticas y notas de compatibilidad por versión.

## Cómo usar

1. **Identifica la categoría** relevante en la tabla de abajo.
2. **Lee solo el archivo** que corresponde a la pregunta — no cargues todo a la vez.
3. **Aplica la guía** para responder, generar código o revisar trabajo existente.

## Tabla de rutas por categoría

| El usuario pregunta sobre… | Leer desde |
|---------------------------|------------|
| Backup, recovery, RMAN, Data Guard, redo/undo, usuarios | `skills/admin/` |
| JDBC, connection pooling, JSON, XML, spatial, transacciones | `skills/appdev/` |
| RAC, CDB/PDB, Exadata, In-Memory, OCI, ATP/ADW | `skills/architecture/` |
| ERD, modelado de datos, particionamiento, tablespaces | `skills/design/` |
| Liquibase, Flyway, operaciones online, EBR, utPLSQL, git para SQL | `skills/devops/` |
| Advanced Queuing, DBMS_SCHEDULER, vistas materializadas, DBLinks, APEX | `skills/features/` |
| Migrar desde PostgreSQL, MySQL, SQL Server, MongoDB, etc. | `skills/migrations/` |
| Alert log, ADR, adrci, espacio, top SQL, health checks | `skills/monitoring/` |
| ORDS, REST APIs, OAuth2, AutoREST, PL/SQL gateway | `skills/ords/` |
| AWR, ASH, explain plan, índices, optimizer stats, wait events, memoria | `skills/performance/` |
| Packages, cursores, colecciones, manejo de errores, unit testing | `skills/plsql/` |
| Privilegios, VPD, TDE, cifrado, auditoría, seguridad de red | `skills/security/` |
| SQL patterns, window functions, CTEs, SQL dinámico, inyección | `skills/sql-dev/` |
| Comandos SQLcl, scripting, Liquibase CLI, MCP Server, CI/CD | `skills/sqlcl/` |

## Puntos de entrada recomendados

- **`skills/sqlcl/sqlcl-mcp-server.md`** — conectar agentes de IA a Oracle vía SQLcl MCP Server
- **`skills/migrations/migration-assessment.md`** — punto de partida para cualquier proyecto de migración
- **`skills/performance/explain-plan.md`** — base para todo trabajo de performance SQL
- **`skills/plsql/plsql-package-design.md`** — base para arquitectura PL/SQL
- **`skills/devops/schema-migrations.md`** — Liquibase/Flyway con Oracle en CI/CD

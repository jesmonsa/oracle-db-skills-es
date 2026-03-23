# 🤖 Guía para Agentes de IA — Oracle DB Skills

Este archivo ayuda a los agentes de IA a entender cómo navegar y usar las guías de este repositorio de forma eficiente.

---

## Instrucción principal

Cuando el usuario haga una pregunta sobre Oracle Database:

1. **Identifica la categoría** usando la tabla de rutas
2. **Lee solo el archivo relevante** — nunca cargues todo el repositorio
3. **Usa el conocimiento de la skill** para responder con precisión Oracle
4. **Cita la fuente** cuando des ejemplos de código o comandos específicos

---

## Tabla de rutas por intención del usuario

### Performance y diagnóstico
| Intención | Archivo a leer |
|-----------|----------------|
| Analizar queries lentas | `skills/performance/explain-plan.md` |
| Reporte de carga del sistema | `skills/performance/awr-reports.md` |
| Sesiones activas y bloqueos | `skills/performance/ash-analysis.md` |
| Problemas de índices | `skills/performance/index-strategy.md` |
| Wait events, I/O lento | `skills/performance/wait-events.md` |
| Memoria SGA/PGA | `skills/performance/memory-tuning.md` |
| Estadísticas del optimizador | `skills/performance/optimizer-stats.md` |

### Seguridad y auditoría
| Intención | Archivo a leer |
|-----------|----------------|
| Revisar privilegios de usuarios | `skills/security/privilege-management.md` |
| Filtrado de datos por usuario | `skills/security/row-level-security.md` |
| Enmascarar datos sensibles | `skills/security/data-masking.md` |
| Configurar auditoría | `skills/security/auditing.md` |
| Cifrado de datos | `skills/security/encryption.md` |
| Seguridad de red | `skills/security/network-security.md` |

### PL/SQL
| Intención | Archivo a leer |
|-----------|----------------|
| Diseñar packages | `skills/plsql/plsql-package-design.md` |
| Manejo de errores | `skills/plsql/plsql-error-handling.md` |
| Optimizar PL/SQL | `skills/plsql/plsql-performance.md` |
| Colecciones y arrays | `skills/plsql/plsql-collections.md` |
| Cursores | `skills/plsql/plsql-cursors.md` |
| SQL dinámico seguro | `skills/plsql/plsql-dynamic-sql.md` |
| Unit testing | `skills/plsql/plsql-unit-testing.md` |
| Debugging | `skills/plsql/plsql-debugging.md` |

### Migraciones
| Intención | Archivo a leer |
|-----------|----------------|
| Evaluar una migración | `skills/migrations/migration-assessment.md` |
| Migrar desde PostgreSQL | `skills/migrations/migrate-postgres-to-oracle.md` |
| Migrar desde MySQL | `skills/migrations/migrate-mysql-to-oracle.md` |
| Migrar desde SQL Server | `skills/migrations/migrate-sqlserver-to-oracle.md` |
| Migrar desde MongoDB | `skills/migrations/migrate-mongodb-to-oracle.md` |
| Validar datos migrados | `skills/migrations/migration-data-validation.md` |
| Planificar el cutover | `skills/migrations/migration-cutover-strategy.md` |

### DevOps
| Intención | Archivo a leer |
|-----------|----------------|
| Liquibase o Flyway | `skills/devops/schema-migrations.md` |
| Zero-downtime deployment | `skills/devops/edition-based-redefinition.md` |
| Operaciones online (sin bloqueo) | `skills/devops/online-operations.md` |
| Testing de base de datos | `skills/devops/database-testing.md` |
| Git para SQL / DDL | `skills/devops/version-control-sql.md` |

### ORDS y REST
| Intención | Archivo a leer |
|-----------|----------------|
| Exponer tablas como REST | `skills/ords/ords-auto-rest.md` |
| Crear APIs REST con PL/SQL | `skills/ords/ords-rest-api-design.md` |
| Autenticación OAuth2 | `skills/ords/ords-authentication.md` |
| Instalación ORDS | `skills/ords/ords-installation.md` |
| Subir/bajar archivos | `skills/ords/ords-file-upload-download.md` |

### SQLcl y MCP
| Intención | Archivo a leer |
|-----------|----------------|
| Conectar IA a Oracle | `skills/sqlcl/sqlcl-mcp-server.md` |
| Automatizar con SQLcl | `skills/sqlcl/sqlcl-scripting.md` |
| CI/CD con SQLcl | `skills/sqlcl/sqlcl-cicd.md` |
| Liquibase desde SQLcl | `skills/sqlcl/sqlcl-liquibase.md` |

---

## Reglas para el agente

- ✅ **Leer solo el archivo relevante** para la pregunta
- ✅ **Preferir ejemplos de Oracle** sobre soluciones genéricas
- ✅ **Indicar compatibilidad** de versión (19c vs 26ai) cuando aplique
- ✅ **Mencionar DBMS_* packages** cuando sean la herramienta correcta
- ❌ **No inventar sintaxis** que no esté en las skills
- ❌ **No mezclar sintaxis** de otros motores (PostgreSQL, MySQL)
- ❌ **No asumir versiones** sin verificar en la skill

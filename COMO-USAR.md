# 📖 Cómo usar Oracle DB Skills — Guía práctica para equipos LATAM

> Esta guía explica paso a paso cómo sacarle el máximo provecho a las Oracle DB Skills con los agentes de IA más usados en la región.

---

## ¿Qué son las Oracle DB Skills?

Son **guías de referencia en formato Markdown** que se instalan en tu agente de IA (Claude, Copilot, Cursor, etc.) para que tenga conocimiento experto en Oracle Database **sin necesidad de buscarlo en internet ni inventarlo**.

Cada skill cubre un tema específico con:
- Explicación del concepto
- Ejemplos de código Oracle validados
- Mejores prácticas
- Errores comunes y cómo evitarlos
- Diferencias entre Oracle 19c y 26ai
- Links a documentación oficial

---

## Instalación

### Requisitos previos
- Node.js 18 o superior
- Acceso a internet

### Instalar las skills

```bash
npx skills install krisrice/oracle-db-skills
```

Este comando descarga todas las guías y las deja disponibles para que tu agente de IA las use automáticamente cuando detecta preguntas sobre Oracle.

### Verificar la instalación

```bash
npx skills list
```

Deberías ver las categorías disponibles: `performance`, `security`, `plsql`, `migrations`, etc.

---

## Uso con Claude Desktop (recomendado)

### Opción A — Solo con skills (sin conexión a BD)

Ideal para: generación de código, revisión de PL/SQL, consultas sobre sintaxis Oracle, diseño de arquitectura.

1. Instala las skills con el comando anterior
2. Abre Claude Desktop
3. Pregunta directamente en lenguaje natural:

```
¿Cómo genero un reporte AWR para las últimas 4 horas?
```

Claude usará la skill de `performance/awr-reports.md` para responderte con la sintaxis exacta de Oracle.

### Opción B — Skills + MCP Server (conexión en vivo a Oracle)

Ideal para: análisis de queries reales, diagnóstico de problemas en producción, reportes en vivo.

1. Instala las skills
2. Configura el MCP Server de Oracle → [oracle-ai-mcp-server](https://github.com/jesmonsa/oracle-ai-mcp-server)
3. Pregunta con contexto de tu base de datos real:

```
¿Cuáles son las 5 queries más costosas de las últimas 24 horas en mi base de datos?
```

Claude conecta a tu Oracle, ejecuta el análisis, y entrega el resultado usando el conocimiento de la skill.

---

## Uso con GitHub Copilot

1. Instala las skills: `npx skills install krisrice/oracle-db-skills`
2. En VS Code, abre el chat de Copilot (Ctrl+Shift+I)
3. Usa `@workspace` para que acceda a las skills instaladas:

```
@workspace Tengo esta query PL/SQL, ¿qué problemas de rendimiento tiene?
```

---

## Uso con Cursor

1. Instala las skills
2. En Cursor, abre el chat (Ctrl+L)
3. Haz referencia a los archivos de skill directamente:

```
Básandote en las mejores prácticas de Oracle, revisa este procedure y optimízalo
```

---

## Casos de uso por perfil

### 👨‍💼 Para el DBA

```
# Diagnóstico de performance
¿Cuáles son los wait events más frecuentes en las últimas 2 horas?
Muéstrame las queries con más full table scans de hoy

# Espacio y salud
¿Cuándo se va a quedar sin espacio el tablespace USERS?
¿Hay fragmentación en los tablespaces de datos?

# Seguridad
Genera un reporte de usuarios con privilegios excesivos
¿Qué objetos pueden ver los usuarios de la aplicación X?
```

### 👨‍💻 Para el desarrollador

```
# PL/SQL
Crea un package para manejar el proceso de facturación con manejo de errores
Revisar este procedure: ¿tiene problemas de cursor leak?

# SQL
Tengo esta query que tarda 30 segundos, analiza el plan de ejecución
¿Cuál es la forma más eficiente de hacer esta consulta con window functions?

# Migraciones
Convierte este código MySQL a Oracle 19c
¿Cuál es el equivalente de RETURNING en PostgreSQL para Oracle?
```

### 🏗️ Para el arquitecto

```
# Diseño
¿Qué estrategia de particionamiento recomiendas para esta tabla de 500M de registros?
¿Cuándo usar CDB/PDB vs instancias separadas?

# Migraciones
Haz una evaluación de riesgo para migrar de SQL Server a Oracle 19c
¿Qué herramientas de Oracle recomiendan para migración de MySQL?

# DevOps
¿Cómo implemento zero-downtime deployment para un cambio de schema?
Configura Liquibase para un pipeline de CI/CD con Oracle
```

---

## Catálogo rápido de skills disponibles

### 🚀 Performance & Tuning
- `awr-reports.md` — Generar y leer reportes AWR
- `ash-analysis.md` — Active Session History, análisis en tiempo real
- `explain-plan.md` — Leer planes de ejecución, DBMS_XPLAN
- `index-strategy.md` — B-tree, bitmap, function-based, composite
- `optimizer-stats.md` — DBMS_STATS, histogramas, estadísticas pendientes
- `wait-events.md` — Diagnóstico de wait events comunes
- `memory-tuning.md` — SGA, PGA, AMM vs ASMM

### 🔐 Seguridad
- `privilege-management.md` — Menor privilegio, DBMS_PRIVILEGE_CAPTURE
- `row-level-security.md` — VPD/FGAC, DBMS_RLS, contextos de aplicación
- `data-masking.md` — Oracle Data Redaction, DBMS_REDACT
- `auditing.md` — Unified Auditing, políticas de auditoría
- `encryption.md` — TDE, Oracle Wallet, rotación de claves
- `network-security.md` — SSL/TLS, sqlnet.ora, hardening del listener

### 🔄 Migraciones (14 guías)
- PostgreSQL → Oracle
- MySQL → Oracle
- SQL Server → Oracle
- MongoDB → Oracle
- Snowflake → Oracle
- Teradata → Oracle
- Y más...

### 📦 PL/SQL (12 guías)
- Diseño de packages
- Manejo de errores
- Colecciones y cursores
- Unit testing con utPLSQL
- Debugging y performance

### 🌐 ORDS / REST (10 guías)
- Arquitectura ORDS
- AutoREST, módulos REST
- OAuth2, JWT
- Seguridad y monitoreo

### ⚙️ DevOps
- Liquibase y Flyway con Oracle
- Edition-Based Redefinition (zero-downtime)
- Database testing con utPLSQL
- Version control para SQL

### 🛠️ SQLcl (clave para MCP)
- `sqlcl-mcp-server.md` — **Conectar agentes de IA a Oracle vía MCP**
- Scripting con JavaScript/GraalVM
- Liquibase desde SQLcl
- CI/CD headless

---

## Preguntas frecuentes

**¿Funciona con Oracle 19c?**
Sí. Todas las guías tienen Oracle 19c como versión base. Cuando hay diferencias con 26ai, están marcadas explícitamente.

**¿Necesito conexión a internet para usar las skills?**
Solo para la instalación inicial. Una vez instaladas, las guías son locales.

**¿Se actualiza automáticamente?**
No. Para actualizar, vuelve a ejecutar: `npx skills install krisrice/oracle-db-skills`

**¿Funciona con Oracle Autonomous Database (ADB)?**
Sí. La guía `architecture/oracle-cloud-oci.md` cubre ATP, ADW y conexión con wallet.

**¿Puedo agregar mis propias guías?**
Sí. Crea archivos `.md` siguiendo el formato de las skills existentes y agrégalos a tu instalación local.

---

## Contribuciones

Este repo es la versión en español de [krisrice/oracle-db-skills](https://github.com/krisrice/oracle-db-skills).

Si encuentras un error de traducción o quieres agregar un ejemplo LATAM, abre un Issue o Pull Request.

---

*Guía elaborada por el equipo de Oracle Cloud Architecture — Colombia & LATAM*

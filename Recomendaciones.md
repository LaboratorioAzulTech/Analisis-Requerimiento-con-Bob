# Recomendaciones — API Consulta de Saldo en IBM App Connect Enterprise

> **Rol:** Arquitecto senior de integraciones IBM ACE  
> **Documento base:** `Requerimiento-API-AppConnect-SOAP.md`  
> **Plataforma objetivo:** IBM App Connect Enterprise 12/13 — Servidor de integración independiente  
> **Fecha:** 2026-11-30

---

## Tabla de contenido

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Respuestas a las preguntas abiertas (sección 12)](#2-respuestas-a-las-preguntas-abiertas)
3. [Comparativa técnica detallada de las alternativas](#3-comparativa-técnica-detallada-de-las-alternativas)
4. [Cálculos de capacidad y dimensionamiento](#4-cálculos-de-capacidad-y-dimensionamiento)
5. [Recomendación de alternativa y justificación](#5-recomendación-de-alternativa-y-justificación)
6. [Recomendaciones de implementación](#6-recomendaciones-de-implementación)
7. [Recomendaciones de seguridad (RNF-10 a RNF-13)](#7-recomendaciones-de-seguridad)
8. [Recomendaciones de observabilidad (RNF-14 a RNF-17)](#8-recomendaciones-de-observabilidad)
9. [Escenarios de solución adicionales](#9-escenarios-de-solución-adicionales)
10. [Riesgos y mitigaciones](#10-riesgos-y-mitigaciones)
11. [Checklist de implementación](#11-checklist-de-implementación)

---

## 1. Resumen ejecutivo

Después de analizar los requerimientos funcionales, no funcionales, restricciones y las dos alternativas propuestas, se recomienda **la Alternativa 1 (nodos HTTP)** como implementación principal, con las configuraciones y salvaguardas descritas en este documento.

La Alternativa 1 ofrece el modelo de threading más predecible a las cargas exigidas (2 000–3 000 TPS), un manejo de errores más explícito y controlable, y menor complejidad operativa. La Alternativa 2 aporta valor en un escenario específico descrito en la sección 9.

---

## 2. Respuestas a las preguntas abiertas

### Pregunta 1 — Configuración del servidor de integración para cumplir RNF-01 a RNF-05

La respuesta depende del **modelo de threading** de cada alternativa. Véase la sección 4 para los cálculos completos. Resumen:

| Parámetro | Alternativa 1 (`HTTPRequest`) | Alternativa 2 (`SOAPAsyncRequest/Response`) |
|-----------|-------------------------------|---------------------------------------------|
| Modelo de hilo | Un hilo ocupa un hilo OS durante toda la solicitud (request-per-thread) | Puede liberar el hilo entre el envío y la recepción, dependiendo de la configuración interna del motor |
| Hilos necesarios (carga sostenida 2 000 TPS, p95 = 150 ms) | ≈ **300 hilos activos** (ver cálculo §4.1) | Teóricamente menor, pero en práctica similar porque el motor ACE mantiene el contexto en hilo durante la espera HTTPS en la misma JVM |
| `additionalInstances` recomendado (por servidor) | 300–400 | 300–400 |
| Réplicas mínimas recomendadas | 2 (HA) + 1 de reserva para pico | 2 (HA) + 1 de reserva para pico |
| Conexiones salientes (HTTP connection pool) | ≥ 400 conexiones al core | ≥ 400 conexiones al core |
| Memoria heap JVM (por servidor) | ≥ 2 GB heap; 4 GB recomendado | ≥ 2 GB heap; 4 GB recomendado |

**Configuración `server.conf.yaml` recomendada (por instancia):**

```yaml
HTTPSConnector:
  ListenerPort: 7843
  Backlog: 1000

HTTPConnector:
  ListenerPort: 7800
  Backlog: 1000

Defaults:
  defaultMaximumSharedMemory: 268435456   # 256 MB
  maximumNumberOfThreads: 512
```

La propiedad `additionalInstances` en el nodo `HTTPInput` del flujo (o en el descriptor de la REST API) debe establecerse a **300** para la carga sostenida, con margen de **400** para el pico de 3 000 TPS.

---

### Pregunta 2 — Comportamiento ante variación de latencia (25–100 ms) y degradaciones del backend

#### Alternativa 1 — `HTTPRequest`

- El nodo `HTTPRequest` bloquea el hilo OS durante toda la espera al core.  
- Con latencia de 25 ms (caso optimista) y 2 000 TPS: 50 hilos activos simultáneamente.  
- Con latencia de 100 ms (caso pesimista) y 2 000 TPS: 200 hilos activos simultáneamente.  
- Si el core se degrada y un 1 % de las peticiones supera 5 s (escenario de prueba §11): 20 hilos bloqueados por ese 1 %, lo cual es manejable con un pool de 400 hilos siempre que el timeout esté configurado correctamente.  
- **Riesgo de agotamiento de hilos:** si el timeout no está configurado, las peticiones lentas acumulan hilos hasta colapsar el servidor. **Mitigación:** configurar `requestTimeout` en el nodo `HTTPRequest` = 5 000 ms (5 s, según RNF-08). El timeout produce una excepción propagada al terminal `failure`, que debe conectarse al `Compute` de error (→ 504).

#### Alternativa 2 — `SOAPAsyncRequest` / `SOAPAsyncResponse`

- El par de nodos Async internamente sigue usando HTTPS sincrónico en ACE 12/13 (servidor de integración independiente). La denominación "Async" se refiere al patrón de flujo (dos tramos), no a I/O no bloqueante a nivel OS.  
- El comportamiento ante latencia variable es equivalente al de la Alternativa 1.  
- La degradación del backend produce la misma acumulación de hilos. También requiere timeout configurado en el nodo.  
- **Diferencia clave:** el SOAP Fault es reconocido automáticamente por el nodo `SOAPAsyncResponse` sin necesidad de inspeccionar el body XML en ESQL. Esto simplifica el manejo de errores del core pero no mejora el comportamiento bajo carga.

#### Conclusión para P2

Ambas alternativas se comportan de forma similar ante variaciones de latencia bajo la carga requerida, siempre que el timeout esté configurado. La Alternativa 1 requiere detección manual del SOAP Fault en ESQL, lo cual da **más control** (se puede distinguir cualquier código de fault), pero también más esfuerzo de desarrollo.

---

### Pregunta 3 — Riesgos operativos, de mantenimiento y de manejo de errores

| Dimensión | Alternativa 1 | Alternativa 2 |
|-----------|---------------|---------------|
| **Manejo de SOAP Fault** | Manual en ESQL (`XMLNSC.Envelope.Body.Fault`). Requiere prueba explícita de cada fault code. Mayor control, mayor esfuerzo. | El nodo `SOAPAsyncResponse` reconoce el Fault automáticamente y lo enruta por el terminal de excepción. Menor código, pero la lógica de mapeo de fault→HTTP sigue siendo necesaria. |
| **Evolución del WSDL** | Cambios en el WSDL del core requieren actualizar el ESQL que construye el envelope. El impacto es localizado al Compute node. | El WSDL está acoplado al par de nodos Async. Un cambio en la operación SOAP puede requerir redeploy del flujo y validación del binding. El impacto puede ser mayor. |
| **Visibilidad del mensaje SOAP** | Total: el envelope se construye explícitamente en ESQL, es fácil de inspeccionar, trazar y depurar. | Parcial: el envelope lo gestiona el nodo, lo que dificulta la inspección manual durante troubleshooting. |
| **Reutilización** | El Compute de construcción SOAP puede extraerse como subflow y reutilizarse en otras operaciones del mismo core. | Más difícil de reutilizar porque la construcción está atada al par de nodos. |
| **Curva de aprendizaje** | ESQL + nodos HTTP: conocido por equipos ACE de cualquier nivel. | Par Async: requiere conocer el mecanismo de correlación interna, lo que puede generar confusión en equipos con menor experiencia. |
| **Riesgo de doble hilo** | No aplica (flujo lineal). | Si se configura incorrectamente la correlación del par Async, puede producirse un bloqueo o pérdida de respuesta. |

---

### Pregunta 4 — ¿Qué alternativa cumple mejor los RNF y bajo qué condiciones cambiaría esa elección?

**La Alternativa 1 cumple mejor el conjunto de RNF** en el contexto de un servidor de integración independiente bajo la carga descrita, por las siguientes razones:

1. Modelo de threading equivalente, pero diseño más simple y auditable.  
2. Control explícito del timeout mediante la propiedad del nodo → garantía directa de RNF-08.  
3. Menor riesgo de comportamiento inesperado durante degradaciones del core (RNF-07).  
4. Mejor mantenibilidad (RNF-18) y evolución del contrato WSDL (RNF-19).  
5. Mayor facilidad para registrar el correlation ID en cada nodo del flujo (RNF-15).

**La elección cambiaría a Alternativa 2 en los siguientes escenarios:**

- Si se requiere invocar **múltiples operaciones SOAP** en el mismo flujo y se necesita aprovechar la gestión automática del binding WSDL.  
- Si el core expone varias operaciones complejas con tipos XML derivados (herencia de esquemas) que son costosas de construir manualmente en ESQL.  
- Si el equipo tiene experiencia consolidada con el par Async y cuenta con plantillas de flujo que ya resuelven el manejo del correlation del par.

---

## 3. Comparativa técnica detallada de las alternativas

```mermaid
flowchart LR
    subgraph Alt1["Alternativa 1 — HTTPRequest (recomendada)"]
        direction LR
        A1[HTTPInput] --> B1[Compute\nValidar + SOAP]
        B1 --> C1[HTTPRequest\nPOST SOAP/HTTPS]
        C1 --> D1[Compute\nSOAP→JSON + Faults]
        D1 --> E1[HTTPReply]
        B1 -- 400 --> F1[Compute Error]
        C1 -- failure/timeout --> F1
        F1 --> E1
    end

    subgraph Alt2["Alternativa 2 — SOAPAsync"]
        direction LR
        A2[HTTPInput] --> B2[Compute\nValidar]
        B2 --> C2[SOAPAsyncRequest]
        C2 -. correlación .-> G2[SOAPAsyncResponse]
        G2 --> D2[Compute\nSOAP→JSON]
        D2 --> E2[HTTPReply]
        B2 -- 400 --> F2[Compute Error]
        G2 -- fault/timeout --> F2
        F2 --> E2
    end
```

| Criterio | Alt 1 | Alt 2 | Ventaja |
|----------|-------|-------|---------|
| Complejidad de flujo | Lineal, 1 tramo | 2 tramos + correlación interna | Alt 1 |
| Detección de SOAP Fault | Manual ESQL (control total) | Automática por nodo (menos código) | Empate (según prioridad) |
| Timeout configurable | Propiedad `requestTimeout` del nodo | Propiedad del par Async | Empate |
| Visibilidad envelope SOAP | Total (ESQL construye y lee) | Parcial (nodo gestiona) | Alt 1 |
| Uso del WSDL | No requerido (construcción manual) | Requerido y acoplado | Alt 1 (menos dependencia de artefacto externo en runtime) |
| Reutilización del Compute SOAP | Fácil (subflow) | Difícil | Alt 1 |
| Riesgo de error de correlación | No aplica | Existe si mal configurado | Alt 1 |
| Familiaridad del equipo ACE | Alta | Media-baja | Alt 1 |
| Soporte de múltiples operaciones SOAP | Requiere duplicar Compute | Nodo gestiona binding automáticamente | Alt 2 |

---

## 4. Cálculos de capacidad y dimensionamiento

### 4.1 Cálculo de hilos necesarios (Ley de Little)

La Ley de Little establece:

```
N = λ × W
```

Donde:
- **N** = número de peticiones en el sistema (≈ hilos activos)
- **λ** = tasa de llegada (TPS)
- **W** = tiempo de respuesta promedio (segundos)

**Distribución de latencia del core (sección 8.2):**

| Rango | Probabilidad | Punto medio | Contribución |
|-------|-------------|-------------|--------------|
| 25–50 ms | 70 % | 37,5 ms | 26,25 ms |
| 50–80 ms | 25 % | 65,0 ms | 16,25 ms |
| 80–100 ms | 5 % | 90,0 ms | 4,50 ms |
| **Latencia media del core** | | | **≈ 47 ms** |

Tiempo total de procesamiento de ACE por petición:
- Latencia propia de ACE: 2–4 ms (RNF-04) → usamos 3 ms
- TLS handshake (conexión establecida, reutilización de sesión): 0–1 ms adicional en steady state
- **W total (promedio):** 47 ms (core) + 3 ms (ACE) ≈ **50 ms = 0,050 s**

**Carga sostenida (RNF-01): 2 000 TPS**

```
N = 2 000 TPS × 0,050 s = 100 hilos activos (promedio)
```

**Factor de seguridad para p95 (picos de latencia hasta 100 ms):**

```
N_p95 = 2 000 TPS × 0,100 s = 200 hilos activos (p95 de latencia)
```

**Pico (RNF-02): 3 000 TPS**

```
N_pico = 3 000 TPS × 0,100 s = 300 hilos activos (p95 en pico)
```

**Recomendación:** configurar `additionalInstances = 400` (margen de 33 % sobre 300) para absorber variaciones y el 1 % de peticiones lentas del escenario de degradación.

### 4.2 Verificación del SLA de latencia (RNF-03: p95 ≤ 150 ms)

Latencia total p95 esperada:

| Componente | Valor |
|------------|-------|
| Latencia core p95 | ≤ 100 ms (dato RNF §8.2) |
| Procesamiento ACE (Compute × 2, Regex, JSON build) | 3–5 ms |
| Overhead TLS (sesión reutilizada) | 0–2 ms |
| Overhead red interna ACE↔Core | 1–3 ms |
| **Total p95 estimado** | **≤ 110 ms** |

Margen disponible sobre SLA (150 ms): **≈ 40 ms**. El SLA es cumplible con holgura bajo condiciones normales.

**Escenario de degradación (5 % de peticiones core entre 80 y 100 ms + jitter de red):**

```
p95_degradado ≤ 100 ms (core) + 5 ms (ACE) + 5 ms (red/jitter) = 110 ms < 150 ms ✓
```

### 4.3 Tasa de error (RNF-05: < 1 % de HTTP 5xx)

Los únicos caminos de error 5xx son:
- 502: SOAP Fault no controlado o respuesta inválida del core.
- 504: timeout del core (5 s).

El escenario de prueba contempla un 1 % de peticiones con respuesta mayor a 5 s. Estas producirán 504 (5xx), lo que equivale exactamente al límite del RNF-05. Para cumplir holgadamente:
- Revisar con el negocio si el tiempo máximo puede reducirse a 3–4 s para rechazar antes las peticiones lentas.
- Monitorear la tasa de 504 en producción y ajustar el timeout con el equipo del core.

### 4.4 Disponibilidad (RNF-06: 99,9 %)

```
Tiempo máximo de caída mensual = 30 días × 24 h × 60 min × (1 - 0,999) = 43,2 minutos/mes
```

Para cumplir este SLA con servidor de integración independiente se requieren **mínimo 2 réplicas (HA activo-activo)** con un balanceador de carga. Un redeploy de BAR en un servidor mientras el otro mantiene el tráfico garantiza continuidad sin superar el ventana de caída mensual permitida.

### 4.5 Dimensionamiento de infraestructura recomendado

| Parámetro | Valor mínimo | Valor recomendado |
|-----------|-------------|-------------------|
| Instancias ACE | 2 | 3 (2 activas + 1 standby para pico) |
| CPU por instancia | 4 vCPU | 8 vCPU |
| Memoria por instancia | 4 GB RAM | 8 GB RAM (incluye heap JVM 4 GB + overhead OS) |
| `additionalInstances` (flujo) | 300 | 400 |
| Connection pool HTTP al core | 300 conexiones | 400 conexiones |
| Timeout HTTP al core | 5 000 ms | 5 000 ms (alinear con RNF-08) |

---

## 5. Recomendación de alternativa y justificación

### ✅ Alternativa recomendada: **Alternativa 1 — Nodos HTTP con ESQL**

**Justificación basada en RNF:**

| RNF | Cómo la cumple la Alternativa 1 |
|-----|---------------------------------|
| RNF-03 (p95 ≤ 150 ms) | El Compute ESQL tiene latencia propia de 2–4 ms. Con core en p95 de 100 ms, el total se mantiene en ≤ 110 ms. |
| RNF-04 (latencia ACE mínima) | ESQL es compilado y ejecutado de forma muy eficiente. No hay overhead de deserialización WSDL adicional. |
| RNF-07 (degradación no provoca caída) | El timeout en `HTTPRequest` es explícito y confiable. Las peticiones expiradas se enrutan al terminal `failure` sin bloquear el motor. |
| RNF-08 (504 controlado) | Terminal `failure` → Compute Error → HTTPReply con 504 y JSON de error (RF-09). |
| RNF-13 (no loguear datos sensibles) | El envelope SOAP se construye en ESQL; es fácil enmascarar `numeroCuenta` antes de cualquier traza. |
| RNF-15 (correlation ID) | Se propaga o genera en el primer Compute y se inyecta en `LocalEnvironment` para ser accesible en todos los nodos. |
| RNF-18 (mantenible por equipo general ACE) | ESQL + nodos HTTP son la combinación más conocida en ACE. |
| RNF-19 (WSDL como librería versionada) | El WSDL se usa solo como referencia de diseño; no es un artefacto runtime de la Alternativa 1, lo que reduce el acoplamiento en runtime. |

---

## 6. Recomendaciones de implementación

### 6.1 Estructura de proyectos ACE recomendada

```
ConsultaSaldoAPI/              ← REST API Project (openapi descriptor + subflows)
├── gen/
│   └── ConsultaSaldoAPI.msgflow
├── getSaldo.subflow           ← subflow del recurso GET /saldo
└── restapi.descriptor

ConsultaSaldoLib/              ← Shared Library (WSDL + ESQL reutilizable)
├── CuentaService.wsdl
├── SoapBuilder.esql           ← construye el envelope SOAP
└── library.descriptor

ConsultaSaldoPolicies/         ← Policy Project
├── CoreHTTPS.policyxml        ← HTTPS + TLS config (truststore, timeout)
└── policy.descriptor
```

> **Por qué REST API Project:** el requerimiento expone `GET /v1/cuentas/{numeroCuenta}/saldo`. ACE gestiona el routing REST, la validación del path parameter y el Content-Type de forma nativa cuando se usa el tipo de proyecto REST API, reduciendo código ESQL de bootstrapping.

### 6.2 Diseño del flujo principal (`getSaldo.subflow`)

```mermaid
flowchart LR
    IN[Subflow Input] --> V[Compute\nValidar numeroCuenta\nGenerar correlationId]
    V -- válido --> S[Compute\nArmar SOAP envelope]
    V -- inválido --> ER[Compute\nError 400]
    S --> R[HTTPRequest\nPOST HTTPS core\ntimeout=5000ms]
    R -- respuesta --> P[Compute\nSOAP→JSON\nfechaConsulta UTC]
    R -- failure/timeout --> ET[Compute\nError 504/502]
    P -- CuentaNoExiste fault --> E4[Compute\nError 404]
    P -- ok --> OUT[Subflow Output]
    ER --> OUT
    ET --> OUT
    E4 --> OUT
```

### 6.3 Lógica ESQL clave — Validación RF-02

```esql
-- Validar formato ^\d{3}-\d{6}-\d$
DECLARE numeroCuenta CHAR InputLocalEnvironment.REST.Input.Parameters.numeroCuenta;
IF NOT (numeroCuenta MATCHING '\d{3}-\d{6}-\d') THEN
    -- enrutar a rama de error 400
END IF;
```

### 6.4 Lógica ESQL clave — Construcción SOAP envelope (RF-03)

```esql
CREATE LASTCHILD OF OutputRoot DOMAIN 'XMLNSC';
SET OutputRoot.XMLNSC.(XMLNSC.XmlDeclaration)*.(XMLNSC.Attribute)version = '1.0';
SET OutputRoot.XMLNSC.(XMLNSC.XmlDeclaration)*.(XMLNSC.Attribute)encoding = 'UTF-8';

DECLARE env REFERENCE TO OutputRoot.XMLNSC;
CREATE LASTCHILD OF env TYPE XMLNSC.Element 
    NAMESPACE 'http://schemas.xmlsoap.org/soap/envelope/' NAME 'Envelope';

-- ... construcción del Body y ConsultarSaldoRequest con el numeroCuenta
```

### 6.5 Lógica ESQL clave — Detección SOAP Fault y transformación a JSON (RF-04 a RF-09)

```esql
-- Verificar si es SOAP Fault
DECLARE faultRef REFERENCE TO InputRoot.XMLNSC.(XMLNS)'Envelope'.(XMLNS)'Body'.(XMLNS)'Fault';
IF LASTMOVE(faultRef) THEN
    DECLARE faultCode CHAR FIELDVALUE(faultRef.faultcode);
    IF faultCode = 'CuentaNoExiste' THEN
        -- → 404
    ELSE
        -- → 502
    END IF;
ELSE
    -- Respuesta exitosa: transformar a JSON
    CREATE LASTCHILD OF OutputRoot DOMAIN 'JSON';
    CREATE FIELD OutputRoot.JSON.Data;
    DECLARE respRef REFERENCE TO InputRoot.XMLNSC.(XMLNS)'Envelope'.(XMLNS)'Body'
                                              .(cue)'ConsultarSaldoResponse';
    SET OutputRoot.JSON.Data.numeroCuenta    = FIELDVALUE(respRef.(cue)'numeroCuenta');
    SET OutputRoot.JSON.Data.moneda          = FIELDVALUE(respRef.(cue)'moneda');
    SET OutputRoot.JSON.Data.saldoDisponible = CAST(FIELDVALUE(respRef.(cue)'saldoDisponible') AS DECIMAL);
    SET OutputRoot.JSON.Data.saldoContable   = CAST(FIELDVALUE(respRef.(cue)'saldoContable')   AS DECIMAL);
    SET OutputRoot.JSON.Data.fechaConsulta   = CAST(CURRENT_GMTIMESTAMP AS CHARACTER FORMAT 'IU'); -- ISO 8601 UTC (RF-05)
END IF;
```

> **Nota ESQL crítica:** usar siempre `FIELDVALUE()` al leer escalares del árbol XMLNSC. No usar asignación directa entre dominios diferentes (ver `esql-guidelines.md`).

### 6.6 Propagación del Correlation ID (RF-10, RNF-15)

```esql
-- En el primer Compute (Validar):
DECLARE corrId CHAR;
IF InputRoot.HTTPInputHeader."X-Correlation-Id" IS NULL THEN
    SET corrId = UUIDASCHAR; -- genera UUID
ELSE
    SET corrId = InputRoot.HTTPInputHeader."X-Correlation-Id";
END IF;
SET OutputLocalEnvironment.Variables.correlationId = corrId;

-- En el Compute de salida, incluir en el header de respuesta:
SET OutputRoot.HTTPResponseHeader."X-Correlation-Id" = InputLocalEnvironment.Variables.correlationId;
```

### 6.7 Configuración del nodo `HTTPRequest`

| Propiedad | Valor recomendado | Justificación |
|-----------|-------------------|---------------|
| `URLSpecifier` | `https://core.bancoandino.example:8443/CoreBanking/CuentaService` | Endpoint del core (RF-03, RNF-10) |
| `requestTimeout` | `5000` (ms) | Alineado con el tiempo máximo definido por el negocio (§8.2, RNF-08) |
| `httpVersion` | `HTTP/1.1` | Compatible con SOAP 1.1 |
| `SSLProtocol` (política HTTPS) | `TLSv1.2` o `TLSv1.3` | RNF-10 |
| `copyMessageHeaders` | Desactivado | No propagar cabeceras HTTP del consumidor al core |
| Política de seguridad HTTPS | Referencia a `CoreHTTPS.policyxml` | RNF-11, RNF-12 |

---

## 7. Recomendaciones de seguridad

### RNF-10 y RNF-11 — TLS y validación del certificado del core

Crear una **política HTTPS** (`CoreHTTPS.policyxml`) en el Policy Project con:

```xml
<policy>
  <name>CoreHTTPS</name>
  <template>HTTPS</template>
  <parameters>
    <truststoreFile>{truststoreFile}</truststoreFile>
    <truststorePassword>{truststorePassword}</truststorePassword>
    <truststoreType>JKS</truststoreType>
    <SSLProtocol>TLSv1.2</SSLProtocol>
    <verifyServerHostname>true</verifyServerHostname>
  </parameters>
</policy>
```

Importar el certificado de la CA interna del core en el truststore JKS (`cacerts_interno.jks`). El truststore debe desplegarse fuera del BAR, en el sistema de archivos del servidor de integración con permisos restringidos (solo el usuario del servicio ACE).

### RNF-12 — Secretos fuera del código

**No almacenar** contraseñas de keystores en:
- Archivos de propiedades en texto plano.
- Variables de entorno sin cifrar.
- El BAR mismo.

Opciones recomendadas en ACE 12/13:

| Opción | Descripción |
|--------|-------------|
| **ACE credentials vault** (`mqsisetdbparms`) | Almacena secretos encriptados en el servidor; referenciados por alias en la política. Recomendado para entornos on-premise. |
| **Variables de entorno cifradas** (Kubernetes Secret) | Si ACE corre en contenedor, montar el truststore y contraseña como Secret de Kubernetes. |
| **HashiCorp Vault / IBM Secrets Manager** | Para entornos con gestión centralizada de secretos; requiere integración adicional. |

Uso de `mqsisetdbparms` (ejemplo):

```bash
mqsisetdbparms -w /var/mqsi -n truststore::CoreTruststore -u dummy -p <password>
```

Referencia en la política: `{truststorePassword}` → ACE resuelve en runtime desde el vault.

### RNF-13 — Enmascaramiento en trazas

En el Compute de inicio (Validar), antes de cualquier traza o log:

```esql
-- Enmascarar numeroCuenta: mostrar solo últimos 2 dígitos del tercer segmento
-- Ej: "001-123456-7" → "***-******-7"
DECLARE masked CHAR '***-******-' || SUBSTRING(numeroCuenta FROM 12 FOR 1);
SET OutputLocalEnvironment.Variables.maskedCuenta = masked;
```

Usar `maskedCuenta` en todos los nodos de log/traza, nunca el número de cuenta real.

---

## 8. Recomendaciones de observabilidad

### RNF-14 — Métricas de TPS, latencia y errores

Habilitar las métricas de ACE y exportarlas a un sistema de monitoreo (Prometheus + Grafana o IBM Instana):

```bash
# Habilitar métricas estadísticas en el servidor
mqsichangeproperties <servidor> -b statistics -o AccountingAndStatistics -n outputFormat -v json
mqsichangeproperties <servidor> -b statistics -o AccountingAndStatistics -n nodeDataLevel -v advanced
```

Métricas mínimas a monitorear:

| Métrica | Alerta sugerida |
|---------|-----------------|
| TPS del flujo `getSaldo` | < 1 800 TPS → warning; < 1 500 TPS → crítico |
| Latencia p95 | > 120 ms → warning; > 145 ms → crítico |
| Tasa de error 5xx | > 0,5 % → warning; > 1 % → crítico |
| Hilos activos en el servidor | > 350 → warning; > 450 → crítico |
| Uso de CPU por instancia | > 70 % → warning |
| Uso de heap JVM | > 80 % → warning |

### RNF-15 — Rastreo de extremo a extremo

El correlation ID debe aparecer en:
1. Header HTTP de entrada (`X-Correlation-Id` recibido del Gateway).
2. `LocalEnvironment.Variables.correlationId` durante todo el flujo.
3. Header SOAP de salida al core (opcional, pero recomendado para correlación en logs del core).
4. Header HTTP de respuesta al Gateway (`X-Correlation-Id`).
5. Cada entrada de log generada por el nodo `Trace` del flujo.

### RNF-16 — Monitoreo de recursos del servidor de integración

```bash
# Dashboard de administración ACE (puerto 7600 por defecto)
# Exponer métricas JMX vía Prometheus JMX Exporter
# Bean MBeans relevantes:
# - com.ibm.broker:type=ExecutionGroup,name=<servidor>
# - java.lang:type=Threading
# - java.lang:type=Memory
```

### RNF-17 — Despliegue con BAR y propiedades por ambiente

Usar **Override properties** en el BAR o en el `server.conf.yaml`:

```
# En el BAR build, sobrescribir:
ConsultaSaldoAPI#getSaldo.subflow/HTTPRequest.requestTimeout=5000
ConsultaSaldoAPI#getSaldo.subflow/HTTPRequest.URLSpecifier=https://core.bancoandino.example:8443/...

# Por ambiente, usar:
# DEV:  URLSpecifier=https://core-dev.bancoandino.example:8443/...
# UAT:  URLSpecifier=https://core-uat.bancoandino.example:8443/...
# PROD: URLSpecifier=https://core.bancoandino.example:8443/...
```

Automatizar el override con un pipeline CI/CD (Jenkins, GitLab CI, Tekton) que inyecte las propiedades al hacer el `mqsiapplybaroverride`.

---

## 9. Escenarios de solución adicionales

### Escenario A — REST API Project (recomendado sobre Application Project)

En lugar de un Application Project con `HTTPInput`, usar un **REST API Project** con OpenAPI descriptor. ACE gestiona natively:
- Routing del recurso `GET /v1/cuentas/{numeroCuenta}/saldo`.
- Extracción del path parameter `numeroCuenta` en `LocalEnvironment.REST.Input.Parameters`.
- Generación automática del `Content-Type: application/json` en la respuesta.
- Documentación OpenAPI integrada y consumible por el API Gateway.

Esto reduce el ESQL de bootstrapping del flujo y simplifica las pruebas del contrato REST.

### Escenario B — Caché de respuestas (reducción de carga al core)

Si el negocio lo permite (saldo con tolerancia de stale de N segundos):

```mermaid
flowchart LR
    IN[HTTPInput] --> V[Compute\nValidar]
    V --> C[Redis Cache\nRequest Node]
    C -- hit --> R[Compute\nJSON desde caché]
    C -- miss --> S[Compute\nArmar SOAP]
    S --> H[HTTPRequest\ncore HTTPS]
    H --> P[Compute\nSOAP→JSON]
    P --> W[Redis Cache\nWrite Node]
    W --> OUT[HTTPReply]
    R --> OUT
```

- Usar el conector **Redis Cache** de ACE con clave `saldo:{numeroCuenta}` y TTL de 30–60 segundos.
- Reduce la carga efectiva al core en un orden de magnitud para cuentas frecuentemente consultadas.
- **Precaución:** requiere aprobación del negocio para el margen de stale del saldo.

### Escenario C — Circuit Breaker ante degradación del core

Si el core experimenta degradaciones prolongadas, un circuit breaker protege al servidor ACE de acumular hilos bloqueados:

```mermaid
stateDiagram-v2
    [*] --> Cerrado
    Cerrado --> Abierto : > X errores en ventana de tiempo
    Abierto --> SemiAbierto : después de N segundos
    SemiAbierto --> Cerrado : petición de prueba exitosa
    SemiAbierto --> Abierto : petición de prueba falla
```

ACE no tiene un nodo de circuit breaker nativo en versiones 12/13. Las opciones son:
1. **Implementarlo en el API Gateway** (capa previa): es el lugar natural si el Gateway tiene esa capacidad (IBM API Connect, Kong, etc.).
2. **Implementarlo en ESQL** con un contador compartido en `GlobalEnvironment` y una bandera de estado (solución simple pero no distribuida entre réplicas).
3. **Usar IBM MQ como buffer asincrónico** (Escenario D).

### Escenario D — Patrón asincrónico con MQ (para casos de alta tolerancia de latencia)

Si en el futuro el core bancario se degrada frecuentemente o si surgen requerimientos de operaciones de escritura, considerar un patrón asincrónico:

```mermaid
flowchart LR
    APP[App móvil] -->|REST POST| ACE[ACE\nFlujo entrada]
    ACE -->|MQ Put| Q[(MQ Queue)]
    Q -->|MQ Get| ACE2[ACE\nFlujo SOAP]
    ACE2 -->|HTTPS SOAP| CORE[Core bancario]
    ACE2 -->|MQ Put respuesta| Q2[(MQ Reply Queue)]
    Q2 -->|polling/callback| APP
```

Este patrón no aplica al requerimiento actual (consulta síncrona en la app móvil), pero puede ser relevante si el roadmap incluye operaciones de escritura con mejor resiliencia.

### Escenario E — Contenedorización en ACE Certified Container (OpenShift)

Si la organización migra a Kubernetes/OpenShift:
- El servidor de integración corre como `IntegrationRuntime` o `IntegrationServer` CRD.
- El escalado horizontal (RNF-09) se gestiona con HPA (Horizontal Pod Autoscaler) basado en CPU o métricas custom de ACE exportadas a Prometheus.
- Los secretos (keystores, contraseñas) se gestionan con Kubernetes Secrets o IBM Secrets Manager, eliminando la necesidad de `mqsisetdbparms`.
- El BAR se empaqueta en una imagen Docker y se despliega mediante un pipeline GitOps.

---

## 10. Riesgos y mitigaciones

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|-------------|---------|------------|
| R-01 | Timeout no configurado en `HTTPRequest` → acumulación de hilos ante degradación del core | Alta (omisión frecuente) | Alto | Incluir `requestTimeout=5000` como requisito obligatorio en el checklist de revisión. |
| R-02 | SOAP Fault con `faultcode` desconocido no mapeado → 502 genérico silencioso | Media | Medio | Registrar el `faultcode` completo en el log de errores (con correlationId) para facilitar el diagnóstico. |
| R-03 | Rotación del certificado de la CA interna del core sin actualizar el truststore de ACE → 502 masivo | Media | Alto | Implementar alerta de expiración del certificado (30 días de antelación) y procedimiento de actualización del truststore documentado. |
| R-04 | Número de hilos (`additionalInstances`) insuficiente durante pico → HTTP 503 del servidor ACE | Media | Alto | Prueba de carga previa al go-live (§11). Ajustar `additionalInstances` según resultados reales. |
| R-05 | Datos sensibles en trazas de debug activadas en producción | Media | Alto (compliance) | Política de log level: `INFO` en producción; `DEBUG` solo en entornos no-prod. Revisión en el pipeline de despliegue. |
| R-06 | WSDL del core cambia sin comunicación → error silencioso en construcción del envelope | Baja | Medio | RNF-19: versionar el WSDL como artefacto de la librería compartida y tener proceso de change management con el equipo del core. |
| R-07 | La tasa de 504 llega exactamente al 1 % en producción (límite del RNF-05) | Media | Medio | Negociar con el negocio el timeout del core: si el core puede reducir sus casos lentos (> 5 s), la tasa de 504 cae naturalmente. |

---

## 11. Checklist de implementación

```
DISEÑO
[ ] Proyecto REST API creado con OpenAPI descriptor v3 (GET /v1/cuentas/{numeroCuenta}/saldo)
[ ] Shared Library creada para CuentaService.wsdl
[ ] Policy Project creado con CoreHTTPS.policyxml (TLS 1.2+, truststore, verifyHostname=true)

DESARROLLO — FLUJO
[ ] Subflow getSaldo.subflow implementado con la topología de la sección 6.2
[ ] RF-02: validación de numeroCuenta con regex ^\d{3}-\d{6}-\d$ en ESQL
[ ] RF-03: construcción del envelope SOAP 1.1 con SOAPAction: urn:ConsultarSaldo
[ ] RF-04/RF-05: transformación SOAP→JSON con fechaConsulta en ISO 8601 UTC (CURRENT_GMTIMESTAMP)
[ ] RF-06: detección de SOAP Fault CuentaNoExiste → 404
[ ] RF-07: otros SOAP Faults → 502
[ ] RF-08: terminal failure del HTTPRequest → Compute Error → 504 (timeout=5000ms)
[ ] RF-09: cuerpo de error JSON con {codigo, mensaje, idCorrelacion}
[ ] RF-10: propagación/generación de X-Correlation-Id con UUIDASCHAR si no viene en el header

ESQL
[ ] FIELDVALUE() usado en todos los reads escalares del árbol XMLNSC
[ ] NO asignaciones directas entre dominios XMLNSC→JSON
[ ] Enmascaramiento de numeroCuenta en variables de log

SEGURIDAD
[ ] Truststore JKS con CA interna del core importado
[ ] Contraseña del truststore en ACE credentials vault (mqsisetdbparms), no en texto plano
[ ] verifyServerHostname=true en la política HTTPS
[ ] Nivel de log INFO en producción

PERFORMANCE
[ ] additionalInstances configurado (≥ 300, recomendado 400)
[ ] requestTimeout=5000 ms en HTTPRequest
[ ] Connection pool HTTP al core ≥ 400

OBSERVABILIDAD
[ ] Métricas estadísticas habilitadas en formato JSON
[ ] Alertas configuradas (TPS, p95, 5xx rate, hilos activos, CPU, heap)
[ ] Correlation ID visible en cada entrada de log del flujo

DESPLIEGUE
[ ] BAR construido sin secretos en texto plano
[ ] Override properties configuradas por ambiente (DEV/UAT/PROD)
[ ] Pipeline CI/CD con mqsiapplybaroverride
[ ] Prueba de carga ejecutada (escenario §11 del requerimiento)
[ ] Prueba de degradación (1% de peticiones > 5s) validando respuesta 504
```

---

*Documento elaborado por IBM Bob — ACE FlowPilot — Rol: Arquitecto senior de integraciones*

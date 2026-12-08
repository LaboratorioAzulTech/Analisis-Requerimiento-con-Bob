# Requerimiento: API de consulta de saldo sobre IBM App Connect Enterprise con backend SOAP/HTTPS

> **Propósito de este documento:** describir el requerimiento, el contexto, los requerimientos no funcionales y dos alternativas de implementación propuestas por el equipo. El documento no contiene conclusiones, métricas esperadas ni recomendaciones.

---

## 1. Contexto del negocio

**Organización:** Banco Andino (ficticio).

La aplicación móvil del banco debe permitir al cliente consultar el saldo de sus cuentas. El sistema core bancario es un sistema existente que solo expone servicios **SOAP 1.1 sobre HTTPS**. No se puede modificar el core ni exponerlo directamente a los canales digitales.

Se requiere publicar un **API REST/JSON** en **IBM App Connect Enterprise (ACE)** que oculte el SOAP al consumidor y que sea el único punto de acceso al core para este caso de uso.

## 2. Objetivo

Exponer la operación "consultar saldo" como API REST/JSON, implementada en ACE, que traduzca cada petición a una invocación SOAP/HTTPS al core y devuelva la respuesta en JSON.

## 3. Alcance

**Incluye:**

- Un API REST de consulta de saldo (solo lectura).
- Validación de la entrada.
- Transformación REST/JSON a SOAP y SOAP a REST/JSON.
- Manejo de errores y de SOAP Fault.
- Comunicación segura con el backend (HTTPS).

**No incluye:**

- Autenticación y autorización del consumidor (las resuelve un API Gateway previo).
- Operaciones de escritura (transferencias, pagos).
- Cambios en el core bancario.
- Almacenamiento de datos en ACE.

## 4. Actores y sistemas

| Actor / Sistema | Descripción |
|-----------------|-------------|
| App móvil | Consumidor del API REST. |
| API Gateway | Recibe el tráfico externo, autentica y reenvía a ACE. |
| IBM App Connect Enterprise | Plataforma donde se implementa el API. |
| Core bancario | Backend existente. Servicio SOAP 1.1 sobre HTTPS. |

## 5. Escenario general

1. El cliente abre la app móvil y solicita ver el saldo de una cuenta.
2. La app invoca el API REST a través del API Gateway.
3. ACE valida el número de cuenta.
4. ACE construye la petición SOAP e invoca al core por HTTPS.
5. El core responde con el saldo o con un SOAP Fault.
6. ACE transforma la respuesta a JSON y la devuelve a la app.

### 5.1 Diagrama de contexto

```mermaid
flowchart LR
    APP[App móvil] -->|HTTPS REST/JSON| GW[API Gateway]
    GW -->|HTTP REST/JSON| ACE[IBM App Connect Enterprise]
    ACE -->|HTTPS SOAP 1.1| CORE[Core bancario]
```

### 5.2 Diagrama de secuencia del escenario general (independiente de la implementación)

```mermaid
sequenceDiagram
    autonumber
    participant APP as App móvil
    participant GW as API Gateway
    participant ACE as App Connect Enterprise
    participant CORE as Core bancario (SOAP/HTTPS)

    APP->>GW: GET /v1/cuentas/{numeroCuenta}/saldo
    GW->>ACE: GET /v1/cuentas/{numeroCuenta}/saldo
    ACE->>ACE: Validar numeroCuenta
    alt Número de cuenta inválido
        ACE-->>GW: 400 Bad Request
    else Número de cuenta válido
        ACE->>CORE: POST SOAP ConsultarSaldoRequest (HTTPS)
        alt Respuesta exitosa
            CORE-->>ACE: SOAP ConsultarSaldoResponse
            ACE-->>GW: 200 OK + JSON
        else SOAP Fault CuentaNoExiste
            CORE-->>ACE: SOAP Fault
            ACE-->>GW: 404 Not Found
        else Otro SOAP Fault o respuesta inválida
            CORE-->>ACE: SOAP Fault / respuesta inválida
            ACE-->>GW: 502 Bad Gateway
        else Sin respuesta en el tiempo máximo
            ACE-->>GW: 504 Gateway Timeout
        end
    end
    GW-->>APP: Respuesta
```

## 6. Requerimientos funcionales

| ID | Requerimiento |
|----|---------------|
| RF-01 | El API debe exponer `GET /v1/cuentas/{numeroCuenta}/saldo` y responder en `application/json`. |
| RF-02 | El API debe validar que `numeroCuenta` cumpla el formato `^\d{3}-\d{6}-\d$`. Si no cumple, debe responder 400. |
| RF-03 | El API debe invocar la operación SOAP `ConsultarSaldo` del core con el número de cuenta recibido. |
| RF-04 | El API debe transformar la respuesta SOAP a JSON con los campos `numeroCuenta`, `moneda`, `saldoDisponible`, `saldoContable` y `fechaConsulta`. |
| RF-05 | El campo `fechaConsulta` debe ser generado por ACE en formato ISO 8601 UTC. |
| RF-06 | Si el core responde SOAP Fault `CuentaNoExiste`, el API debe responder 404. |
| RF-07 | Si el core responde otro SOAP Fault o una respuesta que no cumple el contrato, el API debe responder 502. |
| RF-08 | Si el core no responde dentro del tiempo máximo definido, el API debe responder 504. |
| RF-09 | Las respuestas de error deben usar un cuerpo JSON uniforme con `codigo`, `mensaje` y `idCorrelacion`. |
| RF-10 | El API debe propagar o generar un identificador de correlación y registrarlo en cada traza. |

## 7. Contratos

### 7.1 API REST (frontend)

```
GET /v1/cuentas/{numeroCuenta}/saldo
Accept: application/json
X-Correlation-Id: <opcional>
```

Respuesta 200:

```json
{
  "numeroCuenta": "001-123456-7",
  "moneda": "USD",
  "saldoDisponible": 1520.75,
  "saldoContable": 1600.00,
  "fechaConsulta": "2025-01-15T10:32:11Z"
}
```

Respuesta de error:

```json
{
  "codigo": "CUENTA_NO_EXISTE",
  "mensaje": "La cuenta indicada no existe",
  "idCorrelacion": "b1c2d3e4-0000-1111-2222-333344445555"
}
```

| HTTP | Causa |
|------|-------|
| 400 | Formato de `numeroCuenta` inválido |
| 404 | SOAP Fault `CuentaNoExiste` |
| 502 | SOAP Fault no controlado o respuesta inválida del backend |
| 504 | Sin respuesta del backend en el tiempo máximo |

### 7.2 Servicio SOAP (backend)

- **Endpoint:** `https://core.bancoandino.example:8443/CoreBanking/CuentaService`
- **Protocolo:** SOAP 1.1 sobre HTTPS (TLS 1.2 o superior).
- **SOAPAction:** `urn:ConsultarSaldo`
- **WSDL:** `CuentaService.wsdl` (disponible).
- **Certificado del servidor:** firmado por una CA interna, que debe confiarse en ACE.

Request:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:cue="http://bancoandino.example/cuentas">
  <soapenv:Header/>
  <soapenv:Body>
    <cue:ConsultarSaldoRequest>
      <cue:numeroCuenta>001-123456-7</cue:numeroCuenta>
    </cue:ConsultarSaldoRequest>
  </soapenv:Body>
</soapenv:Envelope>
```

Response:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:cue="http://bancoandino.example/cuentas">
  <soapenv:Body>
    <cue:ConsultarSaldoResponse>
      <cue:numeroCuenta>001-123456-7</cue:numeroCuenta>
      <cue:moneda>USD</cue:moneda>
      <cue:saldoDisponible>1520.75</cue:saldoDisponible>
      <cue:saldoContable>1600.00</cue:saldoContable>
    </cue:ConsultarSaldoResponse>
  </soapenv:Body>
</soapenv:Envelope>
```

## 8. Requerimientos no funcionales

### 8.1 Rendimiento y capacidad

| ID | Requerimiento |
|----|---------------|
| RNF-01 | El API debe sostener **2 000 transacciones por segundo (TPS)** durante al menos 15 minutos. |
| RNF-02 | El API debe soportar picos de **3 000 TPS** durante 5 minutos. |
| RNF-03 | El tiempo de respuesta del API, medido en el percentil 95, no debe superar **150 ms** bajo la carga de RNF-01. |
| RNF-04 | El tiempo propio de procesamiento de ACE (sin contar el backend) debe ser el menor posible. Referencia observada: 2 a 4 ms por petición. |
| RNF-05 | La tasa de error (HTTP 5xx) debe ser menor al **1 %** bajo la carga de RNF-01. |

### 8.2 Comportamiento del backend (dato de entrada)

| Característica | Valor |
|----------------|-------|
| Tiempo de respuesta del core | Variable, entre **25 ms y 100 ms** |
| Distribución observada | 70 % entre 25 y 50 ms, 25 % entre 50 y 80 ms, 5 % entre 80 y 100 ms |
| Tiempo máximo de espera definido por el negocio | 5 segundos |
| Capacidad del core | Soporta la carga de RNF-01 y RNF-02 |
| Degradaciones esporádicas | Posibles (respuestas cercanas al límite de 100 ms o por encima) |

### 8.3 Disponibilidad y resiliencia

| ID | Requerimiento |
|----|---------------|
| RNF-06 | Disponibilidad objetivo del API: 99,9 %. |
| RNF-07 | Una degradación de la latencia del backend no debe provocar la caída del servidor de integración. |
| RNF-08 | Los timeouts del backend deben producir una respuesta 504 controlada, sin dejar recursos retenidos. |
| RNF-09 | El servicio debe poder escalar horizontalmente (varias réplicas o servidores de integración). |

### 8.4 Seguridad

| ID | Requerimiento |
|----|---------------|
| RNF-10 | La comunicación con el core debe usar HTTPS con TLS 1.2 o superior. |
| RNF-11 | ACE debe validar el certificado del servidor del core contra un truststore con la CA interna. |
| RNF-12 | Los secretos (contraseñas de keystore/truststore) no deben estar en el código ni en archivos de propiedades en texto plano. |
| RNF-13 | No se deben registrar en trazas datos sensibles del cliente más allá del número de cuenta enmascarado. |

### 8.5 Observabilidad y operación

| ID | Requerimiento |
|----|---------------|
| RNF-14 | Debe haber métricas de TPS, latencia y errores por flujo y por nodo. |
| RNF-15 | Cada petición debe poder rastrearse de extremo a extremo con el identificador de correlación. |
| RNF-16 | El uso de recursos del servidor de integración (hilos, memoria, CPU) debe poder monitorearse. |
| RNF-17 | El despliegue debe ser mediante un archivo BAR, con propiedades sobrescribibles por ambiente. |

### 8.6 Mantenibilidad

| ID | Requerimiento |
|----|---------------|
| RNF-18 | La solución debe ser comprensible y mantenible por un equipo con conocimiento general de ACE. |
| RNF-19 | El WSDL del core debe gestionarse como una librería compartida versionada. |

## 9. Restricciones y supuestos

- **Plataforma:** IBM App Connect Enterprise 12 o 13 (servidor de integración independiente).
- **Protocolo del backend:** SOAP 1.1 sobre HTTPS, sin posibilidad de cambio.
- **Lenguaje de transformación permitido:** ESQL, mapas de ACE o Java.
- **Entorno de pruebas:** el core se reemplaza por un simulador que responde con retardo variable entre 25 y 100 ms.
- **Infraestructura:** los recursos de CPU y memoria del servidor de integración son finitos y compartidos con otras aplicaciones del mismo servidor.
- **Supuesto:** el API Gateway ya resuelve la autenticación y limita la tasa de peticiones por consumidor.

## 10. Alternativas de implementación propuestas

El equipo plantea dos alternativas para el tramo ACE a Core. Ambas deben cumplir los mismos requerimientos funcionales y no funcionales. Se describen sus componentes sin valoración.

### 10.1 Alternativa 1: nodos HTTP

**Nodos:** `HTTPInput`, `Compute`, `HTTPRequest`, `Compute`, `HTTPReply`.

- La petición SOAP se construye manualmente (XML en ESQL o mapa).
- `HTTPRequest` invoca el endpoint del core mediante POST con las cabeceras `Content-Type` y `SOAPAction`.
- La respuesta se interpreta en un `Compute` posterior, que detecta el SOAP Fault de forma manual.
- Todo el procesamiento ocurre en un único flujo lineal.

```mermaid
flowchart LR
    A[HTTPInput] --> B[Compute<br/>Validar y armar SOAP]
    B --> C[HTTPRequest<br/>POST al core]
    C --> D[Compute<br/>SOAP a JSON]
    D --> E[HTTPReply]
    B -- error de validación --> F[Compute<br/>Error]
    C -- failure / timeout --> F
    F --> E
```

```mermaid
sequenceDiagram
    autonumber
    participant APP as Consumidor
    participant IN as HTTPInput
    participant CMP as Compute (SOAP)
    participant REQ as HTTPRequest
    participant CORE as Core SOAP (HTTPS)
    participant CMP2 as Compute (JSON)
    participant OUT as HTTPReply

    APP->>IN: GET /v1/cuentas/{numeroCuenta}/saldo
    IN->>CMP: Mensaje + parámetros URL
    CMP->>CMP: Validar y construir envelope SOAP
    CMP->>REQ: Envelope SOAP
    REQ->>CORE: POST (TLS) SOAPAction ConsultarSaldo
    CORE-->>REQ: SOAP Response o SOAP Fault
    REQ->>CMP2: Respuesta
    CMP2->>CMP2: SOAP a JSON / SOAP Fault a código HTTP
    CMP2->>OUT: JSON
    OUT-->>APP: Respuesta HTTP
```

### 10.2 Alternativa 2: nodos SOAPAsync

**Nodos:** `HTTPInput`, `Compute`, `SOAPAsyncRequest`, `SOAPAsyncResponse`, `Compute`, `HTTPReply`.

- `SOAPAsyncRequest` y `SOAPAsyncResponse` se vinculan mediante un identificador único dentro del mismo flujo.
- La petición se arma en el dominio SOAP a partir del WSDL (`CuentaService.wsdl`).
- La respuesta o el SOAP Fault se recibe en `SOAPAsyncResponse`, que continúa el flujo hacia la respuesta HTTP.
- El flujo se divide en dos tramos: antes del `SOAPAsyncRequest` y desde el `SOAPAsyncResponse`.

```mermaid
flowchart LR
    A[HTTPInput] --> B[Compute<br/>Validar y armar SOAP]
    B --> C[SOAPAsyncRequest]
    C -. identificador único .-> G
    G[SOAPAsyncResponse] --> D[Compute<br/>SOAP a JSON]
    D --> E[HTTPReply]
    B -- error de validación --> F[Compute<br/>Error]
    G -- fault / timeout --> F
    F --> E
```

```mermaid
sequenceDiagram
    autonumber
    participant APP as Consumidor
    participant IN as HTTPInput
    participant CMP as Compute (Validar)
    participant AREQ as SOAPAsyncRequest
    participant CORE as Core SOAP (HTTPS)
    participant ARES as SOAPAsyncResponse
    participant CMP2 as Compute (JSON)
    participant OUT as HTTPReply

    APP->>IN: GET /v1/cuentas/{numeroCuenta}/saldo
    IN->>CMP: Mensaje + parámetros URL
    CMP->>AREQ: Cuerpo SOAP (dominio SOAP)
    AREQ->>CORE: POST (TLS) SOAPAction ConsultarSaldo
    CORE-->>ARES: SOAP Response o SOAP Fault
    ARES->>CMP2: Respuesta SOAP
    CMP2->>CMP2: SOAP a JSON / SOAP Fault a código HTTP
    CMP2->>OUT: JSON
    OUT-->>APP: Respuesta HTTP
```

### 10.3 Resumen descriptivo de las alternativas

| Aspecto | Alternativa 1 | Alternativa 2 |
|---------|---------------|---------------|
| Nodos de invocación | `HTTPRequest` | `SOAPAsyncRequest` + `SOAPAsyncResponse` |
| Construcción de la petición | Manual (XML) | Dominio SOAP basado en WSDL |
| Detección de SOAP Fault | En `Compute` | En el nodo de respuesta |
| Cantidad de tramos del flujo | 1 | 2 |
| Timeout configurable | Sí (propiedad del nodo) | Sí (propiedad del nodo) |

## 11. Escenario de prueba de carga

| Parámetro | Valor |
|-----------|-------|
| Herramienta de carga | k6 (o equivalente) |
| Backend | Simulador HTTPS con retardo variable entre 25 y 100 ms |
| Rampa de subida | 10 min hasta 2 000 TPS |
| Carga sostenida | 15 min a 2 000 TPS |
| Pico | 5 min a 3 000 TPS |
| Bajada | 2 min hasta 0 TPS |
| Variante de degradación | Un 1 % de las peticiones con respuesta mayor a 5 s (para ejercitar el 504) |
| Métricas a capturar | TPS, latencia p50/p95/p99, tasa de error, hilos, CPU y memoria del servidor de integración |

## 12. Preguntas abiertas

1. ¿Qué configuración del servidor de integración (hilos, instancias, conexiones salientes) se requiere en cada alternativa para cumplir RNF-01 a RNF-05?
2. ¿Cómo se comporta cada alternativa ante la variación de latencia de 25 a 100 ms y ante degradaciones del backend?
3. ¿Qué riesgos operativos, de mantenimiento y de manejo de errores tiene cada alternativa?
4. ¿Qué alternativa cumple mejor el conjunto de requerimientos no funcionales y bajo qué condiciones cambiaría esa elección?

## 13. Glosario

| Término | Significado |
|---------|-------------|
| ACE | IBM App Connect Enterprise |
| TPS | Transacciones por segundo |
| SOAP Fault | Mensaje de error estándar de SOAP |
| BAR | Archivo de despliegue de ACE |
| p95 | Percentil 95 del tiempo de respuesta |

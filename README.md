# Multi-Agent E-commerce RAG
 
Sistema multi-agente de **atención al cliente para e-commerce** (tienda ficticia *NovaMart*), construido con el **Strands Agents SDK** y desplegado sobre **Amazon Bedrock AgentCore**. Combina un orquestador que enruta solicitudes, agentes especializados con acceso a datos transaccionales (DynamoDB), un **RAG multi-agente** sobre Bedrock Knowledge Bases, *guardrails* de seguridad, memoria de sesión y observabilidad de extremo a extremo (X-Ray + CloudWatch).
 
> Proyecto basado en el ejercicio *AgentCore Project* del curso de Udacity sobre AWS agentic AI.
 
---
 
## Tabla de contenidos
 
- [Características principales](#características-principales)
- [Arquitectura](#arquitectura)
- [Agentes y responsabilidades](#agentes-y-responsabilidades)
- [RAG con Bedrock Knowledge Bases](#rag-con-bedrock-knowledge-bases)
- [Estado compartido del flujo (WorkflowState)](#estado-compartido-del-flujo-workflowstate)
- [Guardrails de seguridad](#guardrails-de-seguridad)
- [Memoria, Gateway y Runtime](#memoria-gateway-y-runtime)
- [Observabilidad](#observabilidad)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Instalación y configuración](#instalación-y-configuración)
- [Uso](#uso)
- [Pruebas](#pruebas)
- [Evidencias](#evidencias)
- [Notas sobre el contenido del repositorio](#notas-sobre-el-contenido-del-repositorio)
- [Licencia](#licencia)
 
---
 
## Características principales
 
- **Orquestación multi-agente**: un agente orquestador (Claude Haiku 4.5) enruta cada solicitud a cuatro agentes especializados (Claude Sonnet 4.5).
- **RAG multi-agente en paralelo**: el `PolicyAgent` consulta tres Knowledge Bases (devoluciones, envíos y garantías) de forma concurrente con `ThreadPoolExecutor`.
- **Estado compartido en DynamoDB** con *optimistic locking* (campo `version`) y expiración automática (TTL de 24 h).
- **Guardrails de Bedrock** aplicados a todos los agentes: filtros de contenido, PII, temas denegados y lista de palabras ofensivas.
- **Despliegue en AgentCore Runtime** mediante el AgentCore CLI (`agentcore`), con **Memory** (resumen de sesión) y **Gateway** (herramientas vía Lambda/MCP, opcional).
- **Observabilidad completa**: trazas en X-Ray con un *Service Map* por agente y por Knowledge Base, logs INFO en CloudWatch y *Transaction Search*.
- **Trazas legibles en terminal** (colores por agente, llamadas a herramientas y resumen del flujo).
 
---
 
## Arquitectura
 
```mermaid
flowchart TD
    C([Cliente]) --> O["OrchestratorAgent<br/>Claude Haiku 4.5"]
    O -->|1. orden / devolución| INV["InventoryAgent<br/>DynamoDB: pedidos y clientes"]
    O -->|2. política| POL["PolicyAgent<br/>RAG multi-agente"]
    O -->|3. reembolso| REF["RefundAgent<br/>decide elegibilidad y registra devolución"]
    O -->|4. siempre al final| COM["CommunicationAgent<br/>redacta la respuesta final"]
 
    POL --> R["ReturnsPolicyRetriever"]
    POL --> S["ShippingPolicyRetriever"]
    POL --> W["WarrantyPolicyRetriever"]
    R --> KR[("KB: returns")]
    S --> KS[("KB: shipping")]
    W --> KW[("KB: warranty")]
 
    O -.lee / escribe.-> WS[("DynamoDB<br/>WorkflowState")]
    INV -.-> WS
    REF -.-> WS
    COM -.-> WS
```
 
**Reglas de enrutamiento del orquestador**
 
1. Siempre inicia con `initialize_session(session_id, customer_id)`.
2. Pedidos, historial o devoluciones → `InventoryAgent` primero; si hay devolución/reembolso → después `RefundAgent`.
3. Preguntas sobre devoluciones, envíos o garantías → `PolicyAgent`.
4. Aritmética simple (p. ej., total con descuento) → se calcula directamente, sin invocar otros agentes.
5. Siempre termina con `CommunicationAgent`, cuya salida es la respuesta al cliente.
 
---
 
## Agentes y responsabilidades
 
| Agente | Modelo | Fuente de datos | Responsabilidad |
|---|---|---|---|
| **OrchestratorAgent** | Claude Haiku 4.5 | DynamoDB `WorkflowState` | Enruta, crea y actualiza el estado de la sesión. 5 herramientas: `initialize_session` y `route_to_*` (inventario, política, reembolso, comunicación). |
| **InventoryAgent** | Claude Sonnet 4.5 | DynamoDB (`Orders`, `Customers`) | Solo recupera hechos, sin decidir. Herramientas: `check_order_status`, `get_customer_tier`, `list_customer_orders`. |
| **PolicyAgent** | Claude Sonnet 4.5 | Bedrock Knowledge Bases | Coordinador del RAG. Herramienta `search_all_policies`, que lanza tres retrievers en paralelo y sintetiza el resultado. |
| **RefundAgent** | Claude Sonnet 4.5 | DynamoDB + `WorkflowState` | Decide elegibilidad y registra la devolución (`RETURN_INITIATED` con referencia `RET-XXXXXXXX`). Herramientas: `get_inventory_context`, `initiate_refund`. |
| **CommunicationAgent** | Claude Sonnet 4.5 | `WorkflowState` | Lee todo el contexto del flujo y redacta el mensaje final para el cliente (`get_full_workflow_context`). |
 
**Reglas de devolución aplicadas por `RefundAgent`**
 
- Clientes **Standard**: elegibles dentro de **30 días**.
- Clientes **Premium**: elegibles dentro de **60 días**.
- Pedidos ya devueltos o cancelados no pueden reembolsarse de nuevo.
 
---
 
## RAG con Bedrock Knowledge Bases
 
El módulo `bedrock_kb_retrieval.py` es un envoltorio ligero de la API `bedrock-agent-runtime.retrieve()`:
 
- `retrieve_from_knowledge_base(kb_id, query, top_k=3)` devuelve pasajes con `text`, `source` (URI de S3) y `score`, ordenados por relevancia. Si el `kb_id` está vacío, devuelve una lista vacía (degradación elegante); si la consulta falla, devuelve el error como texto estructurado.
- `format_kb_results(results)` formatea los pasajes para incluirlos en el contexto del agente.
 
Se usan **tres Knowledge Bases administradas** (embeddings `amazon.titan-embed-text-v2:0`, sin chunking ni indexado manual):
 
| Retriever | Variable de entorno |
|---|---|
| `ReturnsPolicyRetrieverAgent` | `RETURNS_KB_ID` |
| `ShippingPolicyRetrieverAgent` | `SHIPPING_KB_ID` |
| `WarrantyPolicyRetrieverAgent` | `WARRANTY_KB_ID` |
 
Cada recuperación queda registrada como un nodo `KnowledgeBase:<dominio>` en el mapa de servicios de X-Ray.
 
---
 
## Estado compartido del flujo (WorkflowState)
 
Cada sesión de cliente tiene un registro en DynamoDB que acumula el contexto de los agentes (`inventory_agent`, `policy_agent`, `refund_agent`, `communication_agent`).
 
- **Clave de partición**: `session_id`.
- **Optimistic locking**: cada escritura es una actualización condicional sobre `version`; ante un conflicto se reintenta (hasta 3 veces) con una lectura nueva.
- **TTL**: los registros expiran a las 24 horas.
 
---
 
## Guardrails de seguridad
 
`create_guardrail()` crea (o reutiliza) un Guardrail de Bedrock y lo aplica a todos los agentes mediante variables de entorno (`GUARDRAIL_ID`, `GUARDRAIL_VERSION`):
 
| Política | Configuración |
|---|---|
| **Filtros de contenido** | `SEXUAL`, `VIOLENCE`, `HATE` en HIGH; `INSULTS`, `MISCONDUCT` en MEDIUM |
| **Información sensible (PII)** | Bloquea tarjetas de crédito/débito y SSN; anonimiza correo y teléfono |
| **Temas denegados** | Productos de la competencia, negociación de precios, amenazas legales |
| **Palabras** | Lista administrada de groserías (`PROFANITY`) |
| **Mensajes de bloqueo** | Respuestas personalizadas de entrada y salida |
 
---
 
## Memoria, Gateway y Runtime
 
- **AgentCore Runtime**: el orquestador se expone como servidor HTTP (`BedrockAgentCoreApp`, endpoints `POST /invocations` y `GET /ping`). Payload esperado: `{"prompt": "...", "customer_id": "CUST-001", "session_id": "abc12345"}`. El grafo de 5 agentes se construye una sola vez y se reutiliza.
- **AgentCore Memory**: estrategia de resumen de sesión (`summaryMemoryStrategy`) con retención de eventos de 7 días.
- **AgentCore Gateway** (opcional): registra funciones Lambda (`orders-api`, `policy-api`, `customers-api`) como herramientas MCP gestionadas. Se omite si no hay funciones configuradas.
- **Despliegue con el AgentCore CLI**: `agentcore_cli.py` empaqueta el código (*direct code deployment*, `CodeZip`), sincroniza `agentcore.json` y ejecuta `agentcore deploy`, que sintetiza un stack de CDK.
 
Pipeline de `deploy` (6 pasos): construir el grafo → crear el Guardrail → desplegar en Runtime → configurar Memory → configurar observabilidad → desplegar Gateway.
 
---
 
## Observabilidad
 
El módulo `agent_observability.py` hace visible toda la cadena de llamadas:
 
1. **X-Ray**: cada solicitud al orquestador es una traza. Las herramientas `route_to_*` abren subsegmentos remotos con el nombre del agente, y cada consulta a una KB abre otro con el nombre de la KB. El mapa de servicios resultante:
 
```
NovaMart-Orchestrator ─► InventoryAgent
                      ─► RefundAgent
                      ─► PolicyAgent ─► KnowledgeBase:returns
                                      ─► KnowledgeBase:shipping
                                      ─► KnowledgeBase:warranty
                      ─► CommunicationAgent
```
 
2. **CloudWatch Logs**: `CloudWatchLogHandler` envía logs INFO (llamadas a herramientas, tiempos, `trace_id`) al grupo de logs del proyecto.
3. **`apply_observability_config()`**: habilita *CloudWatch Transaction Search* y define el porcentaje de indexación de trazas, además de configurar el runtime.
 
`agent_utils.py` aporta la interfaz de trazas en terminal (colores por agente, formato `[TOOL CALL]`, resumen del `WorkflowState` y limpieza de etiquetas XML internas del LLM).
 
---
 
## Estructura del repositorio
 
```text
Multi-Agent-E-commerce-RAG/
├── pyproject.toml                  # Metadatos y dependencias (uv)
├── uv.lock
├── .python-version                 # 3.14
├── LICENSE                         # Apache 2.0
├── media/images/                   # Capturas de AWS (despliegue, KBs, trazas, pruebas)
├── src/multi_agent_e_commerce_rag/
│   ├── agent_orchestrator.py       # Agentes, guardrail, deploy, memoria, gateway y comandos (test/chat/serve/invoke)
│   ├── agent_observability.py      # X-Ray, CloudWatch, Transaction Search
│   ├── agent_utils.py              # Trazas y utilidades de terminal
│   ├── agentcore_cli.py            # Helper del AgentCore CLI para el despliegue
│   ├── bedrock_kb_retrieval.py     # Recuperación desde Bedrock Knowledge Bases
│   ├── demo.py                     # Demo de un flujo completo de devolución
│   └── __init__.py
└── test/
    └── test_agent.py               # Suite de validación (tareas 2 a 6, contra AWS real)
```
 
---
 
## Requisitos
 
- **Python** ≥ 3.14 (según `pyproject.toml`). El runtime desplegado en AgentCore usa Python 3.12 (arm64).
- [**uv**](https://docs.astral.sh/uv/) para gestionar el entorno y las dependencias.
- **Node.js 20+** y el AgentCore CLI: `npm install -g @aws/agentcore@0.30.0` (solo para desplegar).
- Una **cuenta de AWS** con credenciales configuradas y acceso a Amazon Bedrock (modelos Claude Haiku 4.5 y Sonnet 4.5, Titan Embeddings v2), DynamoDB, AgentCore, X-Ray y CloudWatch.
 
**Dependencias principales**: `strands-agents`, `bedrock-agentcore`, `boto3`, `botocore`, `python-dotenv`.
 
---
 
## Instalación y configuración
 
```bash
git clone https://github.com/CarlosYazid/Multi-Agent-E-commerce-RAG.git
cd Multi-Agent-E-commerce-RAG
uv sync
```
 
El proyecto lee su configuración desde un módulo `config` y un archivo `.env`. Las variables que utiliza el código son:
 
| Grupo | Variables |
|---|---|
| General | `AWS_REGION`, `ACCOUNT_ID`, `PROJECT_NAME` |
| Modelos | `ORCHESTRATOR_MODEL_ID`, `WORKER_MODEL_ID` |
| DynamoDB | `WORKFLOW_STATE_TABLE`, `ORDERS_TABLE`, `CUSTOMERS_TABLE` |
| Knowledge Bases | `RETURNS_KB_ID`, `SHIPPING_KB_ID`, `WARRANTY_KB_ID` |
| Guardrail | `GUARDRAIL_NAME`, `GUARDRAIL_ID`, `GUARDRAIL_VERSION`, `GUARDRAIL_BLOCKED_TOPICS` |
| AgentCore | `AGENTCORE_RUNTIME_ARN`, `AGENTCORE_RUNTIME_NAME`, `AGENTCORE_AGENT_NAME`, `AGENTCORE_PROJECT_NAME`, `AGENTCORE_ROLE_ARN`, `MEMORY_NAME` |
| Observabilidad | `AGENT_LOG_GROUP` |
| Gateway (opcional) | `ORDERS_FUNCTION`, `POLICY_FUNCTION`, `CUSTOMERS_FUNCTION` |
 
---
 
## Uso
 
Todos los comandos se ejecutan sobre `agent_orchestrator.py`:
 
```bash
# 3 escenarios de prueba en local, con trazas a X-Ray
python src/multi_agent_e_commerce_rag/agent_orchestrator.py test
 
# Chat interactivo en la terminal
python src/multi_agent_e_commerce_rag/agent_orchestrator.py chat
 
# Despliegue completo (Guardrail, Runtime, Memory, Observabilidad, Gateway)
python src/multi_agent_e_commerce_rag/agent_orchestrator.py deploy
 
# Invocar el runtime desplegado
python src/multi_agent_e_commerce_rag/agent_orchestrator.py invoke "¿Cuál es la política de devoluciones para clientes premium?" CUST-001
 
# Servidor HTTP (lo que ejecuta AgentCore Runtime)
python src/multi_agent_e_commerce_rag/agent_orchestrator.py serve
```
 
**Demo de un flujo completo** (Orquestador → Inventario → Reembolso → Comunicación):
 
```bash
python src/multi_agent_e_commerce_rag/demo.py
```
 
**Escenarios de prueba incluidos**
 
| Cliente | Consulta |
|---|---|
| `CUST-001` (Alice, Premium) | "I want to return my wireless headphones from order ORD-27176" |
| `CUST-002` (Bob, Standard) | "What is the return policy for premium customers?" |
| `CUST-003` (Carol, Premium) | "How much would 5 items at $29.99 be with a 10% discount?" |
 
---
 
## Pruebas
 
`test/test_agent.py` valida cada etapa leyendo el estado **real** desde AWS (sin mocks):
 
```bash
python test/test_agent.py task2   # Orquestación multi-agente
python test/test_agent.py task3   # Despliegue en AgentCore + guardrails
python test/test_agent.py task4   # Memoria
python test/test_agent.py task5   # Knowledge Bases (configuración y recuperación)
python test/test_agent.py task6   # Observabilidad
python test/test_agent.py all     # Todas las anteriores
```
 
---
 
## Evidencias
 
Las capturas de `media/images/` documentan el despliegue y la ejecución en AWS.
 
**Despliegue (CloudFormation y AgentCore Runtime)**
 
![Stack de CloudFormation](media/images/Agent-Stack.png)
![AgentCore Runtime](media/images/Runtime.png)
 
**Knowledge Bases**
 
![Knowledge Bases](media/images/KB%27s.png)
![KB de devoluciones](media/images/KB-Returns.png)
![KB de garantías](media/images/KB-Warranty.png)
 
**Observabilidad (X-Ray, CloudWatch y spans)**
 
![Traza en X-Ray](media/images/X-Ray-Trace-1.png)
![Traza en X-Ray](media/images/X-Ray-Trace-2.png)
![Traza en X-Ray](media/images/X-Ray-Trace-3.png)
![Spans](media/images/Traces-Span-1.png)
![CloudWatch Agent](media/images/CloudWatch-Agent.png)
![Observabilidad del runtime](media/images/Runtime-Observabillity.png)
 
**Resultados de la suite de pruebas**
 
![Checks de las pruebas](media/images/Checks-1.png)
 
---
 
## Notas sobre el contenido del repositorio
 
El código hace referencia a algunos archivos que **no están incluidos** en el repositorio y que deben proveerse para ejecutar el proyecto completo:
 
- `config.py` (se importa como `import config` desde `src/`).
- `infrastructure/seed_data.py` (datos de ejemplo de clientes y pedidos en DynamoDB).
- `agentcore/agentcore.json` (configuración declarativa del AgentCore CLI).
- Los documentos de política que alimentan las Knowledge Bases en S3.
 
Además, la estructura de rutas del paquete (`src/multi_agent_e_commerce_rag/`) difiere de la que mencionan algunos *docstrings* (`src/agent_orchestrator.py`), por lo que puede ser necesario ajustar imports o rutas según el entorno.
 
---
 
## Licencia
 
Distribuido bajo la licencia **Apache 2.0**. Consulta el archivo [LICENSE](LICENSE) para más información.
 

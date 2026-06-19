# 2. Arvore de decisoes agentic

## Principio

A arvore de decisoes nao sera apresentada ao cliente como formulario. Ela funciona como politica interna do agente LLM: orienta quais riscos verificar, quando perguntar mais, quando chamar ferramentas e quando fazer handoff para humano.

## Fluxo macro

```mermaid
flowchart TD
  A["Cliente relata problema"] --> B["LLM entende contexto"]
  B --> C{"Faltam dados essenciais?"}
  C -->|Sim| D["Perguntar campos existentes nos datasets"]
  C -->|Nao| E{"Existe risco de seguranca?"}
  D --> E
  E -->|Sim| F["urgency = do-not-drive"]
  E -->|Nao| G["Classificar categoria provavel"]
  F --> H["Buscar casos similares em /resolutions"]
  G --> H
  H --> I["Buscar garagens em /garages"]
  I --> J{"Confianca suficiente?"}
  J -->|Sim| K["Responder cliente e gerar resumo tecnico"]
  J -->|Nao| L["Handoff para atendente humano"]
```

## Estados da conversa

| Estado | Objetivo |
| --- | --- |
| `collecting_context` | Coletar `customer_description`, `vehicle_data.make`, `vehicle_data.model`, `vehicle_data.year`, `vehicle_data.engine_type`, `vehicle_data.mileage`, `city` e `country` |
| `safety_check` | Verificar se o cliente pode continuar dirigindo |
| `clarifying_symptoms` | Fazer perguntas curtas sobre o sintoma |
| `tool_lookup` | Consultar `GET /resolutions` e `GET /garages` |
| `recommendation_ready` | Entregar recomendacao final |
| `handoff_required` | Encaminhar para humano |

## Politica de urgencia

| Urgencia | Quando usar | Orientacao |
| --- | --- | --- |
| `do-not-drive` | Fumaca, vapor, luz de oleo, superaquecimento, cheiro de combustivel, freio comprometido, pneu estourado, direcao travada | Parar em local seguro e acionar guincho |
| `drive-to-nearest` | Barulho forte, luz de bateria, vazamento moderado, cambio ou motor com sintoma severo mas ainda controlavel | Levar com cautela a oficina mais proxima |
| `book-in` | Luz amarela, revisao, barulho leve, problema intermitente, ar-condicionado, acessorios | Agendar diagnostico |

## Categorias provaveis

O agente deve mapear a conversa para as categorias presentes em `vehicle-repair-data.json`:

- `brakes`
- `electrical`
- `cooling`
- `engine_management`
- `engine`
- `steering_suspension`
- `transmission`
- `hvac`
- `tyres`
- `emissions`
- `fuel_system`
- `bodywork_accessories`

## Quando perguntar mais

A LLM deve perguntar mais quando ainda faltar algum dado util para consultar os datasets:

- `customer_description`: relato livre do sintoma;
- `vehicle_data.make`: marca;
- `vehicle_data.model`: modelo;
- `vehicle_data.year`: ano, quando o cliente souber;
- `vehicle_data.engine_type`: petrol, diesel, electric ou outro valor presente no banco;
- `vehicle_data.mileage`: quilometragem aproximada, quando o cliente souber;
- `city` e `country`: localizacao para buscar garagens;
- sinais de risco suficientes para inferir `urgency`.

## Quando usar ferramentas

O agente deve chamar `search_resolutions` quando tiver pelo menos:

- `customer_description`, usada em `q`;
- `fault_category` inferida ou termos suficientes para busca textual;
- `make`, `model` ou `engine_type`, quando informados.

O agente deve chamar `search_garages` quando tiver pelo menos:

- `city` e/ou `country`;
- `brand`, derivado de `vehicle_data.make`;
- `specialism`, derivado de `fault_category`;
- `part`, derivado de `parts_needed` retornado por `/resolutions`, quando houver.

## Saida operacional do agente

Esta saida nao representa um novo modelo de banco. Ela e apenas o resultado operacional da triagem, composto por campos coletados dos datasets e campos inferidos pelo agente.

```json
{
  "conversationState": "recommendation_ready",
  "urgency": "drive-to-nearest",
  "faultCategory": "brakes",
  "recommendedGarageId": "GAR-0002",
  "similarRepairIds": ["REP-0001", "REP-0179"],
  "customerMessage": "Pelo ruido ao frear, recomendamos avaliar o sistema de freios o quanto antes. Dirija apenas se o freio estiver respondendo normalmente.",
  "technicalSummary": "Cliente relata ruido de metal ao frear em baixa velocidade. Casos similares apontam desgaste severo de pastilhas/discos."
}
```

## Handoff para humano

Encaminhar para atendente humano quando:

- o cliente pedir uma pessoa;
- houver risco alto;
- a informacao estiver contraditoria;
- a confianca for baixa;
- nao houver garagem compativel;
- o caso envolver acidente, seguradora, garantia ou reembolso.

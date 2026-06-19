# Triagem Agentic para Oficinas Mecanicas

## Resumo

Este projeto especifica um atendimento agentic para oficinas mecanicas. A proposta e usar uma LLM para conversar com o cliente em linguagem natural, entender o problema do veiculo, avaliar risco, consultar dados de casos resolvidos e sugerir a garagem mais adequada.

A LLM nao faz diagnostico definitivo. Ela faz uma pre-triagem segura, explica o proximo passo para o cliente e entrega um resumo tecnico para o atendente ou para o sistema da oficina.

Nesta etapa, os dados coletados devem refletir os datasets existentes. Nao vamos inventar um novo modelo de cliente, agenda, placa ou ordem de servico. O agente coleta apenas o necessario para consultar `vehicle-repair-data.json` e `garages-data.json`.

## Estrutura final

A especificacao foi consolidada em 5 documentos Markdown mais um spec OpenAPI e um exemplo end-to-end:

1. [README.md](./README.md)  
   Visao executiva do projeto, fluxo geral e valor entregue.

2. [specs/01-diagnostico-com-cliente.md](./specs/01-diagnostico-com-cliente.md)  
   Como a LLM conduz a conversa, quais dados precisa coletar e como tratar seguranca.

3. [specs/02-arvore-de-decisoes.md](./specs/02-arvore-de-decisoes.md)  
   Politica interna do agente: urgencia, categorias, ferramentas e handoff humano.

4. [specs/03-codigo-integracao-atendimento.md](./specs/03-codigo-integracao-atendimento.md)  
   Arquitetura de integracao, tool calling e exemplo de orquestracao.

5. [specs/04-integracao-apis.md](./specs/04-integracao-apis.md)  
   Contrato dos endpoints read-only `GET /garages` e `GET /resolutions`.

6. [specs/05-exemplo-conversa-completa.md](./specs/05-exemplo-conversa-completa.md)  
   Conversa end-to-end anotada: estados, tool calls e saida operacional final.

7. [openapi.yaml](./openapi.yaml)  
   Especificacao OpenAPI 3.0 completa dos endpoints `/garages` e `/resolutions`.

Os arquivos em [database](./database) sao dados de apoio usados pelas APIs:

- [database/garages-data.json](./database/garages-data.json)
- [database/vehicle-repair-data.json](./database/vehicle-repair-data.json)

A documentacao formatada para leitura esta em:

- [docs/triagem-spec.html](./docs/triagem-spec.html)

## Fluxo do atendimento

1. O cliente liga ou envia mensagem para a oficina.
2. A LLM inicia a conversa e entende o relato em linguagem natural.
3. O agente faz perguntas curtas quando faltam dados sobre veiculo, localizacao ou seguranca.
4. O agente consulta `GET /resolutions` para encontrar casos historicos parecidos.
5. O agente consulta `GET /garages` para encontrar oficinas compativeis com marca, cidade, especialidade e pecas.
6. O agente retorna uma recomendacao com urgencia, orientacao ao cliente, garagem sugerida e resumo tecnico.
7. Se houver risco, baixa confianca ou pedido do cliente, o agente transfere para humano.

## Ferramentas do agente

| Ferramenta | Endpoint | Uso |
| --- | --- | --- |
| `search_resolutions` | `GET /resolutions` | Buscar casos historicos, urgencia, pecas e tempo de resolucao |
| `search_garages` | `GET /garages` | Buscar garagens por cidade, marca, especialidade, peca e avaliacao |

## Dados usados na triagem

| Origem | Campos usados |
| --- | --- |
| `vehicle-repair-data.json` | `customer_description`, `fault_category`, `urgency`, `resolution`, `vehicle_data.make`, `vehicle_data.model`, `vehicle_data.year`, `vehicle_data.engine_type`, `vehicle_data.mileage`, `parts_needed`, `resolution_time_hours` |
| `garages-data.json` | `garage_id`, `country`, `city`, `supported_brands`, `specialisms`, `certified_ev`, `serviceable_parts`, `capacity_per_day`, `num_ramps`, `rating`, `phone` |

## Valor entregue

| Antes | Depois |
| --- | --- |
| Atendimento depende da experiencia individual do atendente | LLM conduz uma triagem consistente em linguagem natural |
| Cliente descreve sintomas vagos e recebe resposta generica | Cliente recebe orientacao clara e segura |
| Oficina perde tempo com encaminhamento errado | Sistema sugere garagem e especialidade adequadas |
| Tecnico comeca sem contexto | Tecnico recebe resumo estruturado da conversa |
| Gestao tem poucos dados sobre demanda | Conversas geram dados para medir problemas, gargalos e conversao |

## Indicadores de sucesso

- Reducao do tempo medio de atendimento.
- Aumento de agendamentos corretos na primeira interacao.
- Reducao de retrabalho tecnico.
- Melhor distribuicao entre garagens e especialidades.
- Mais seguranca em casos de risco.
- Mais triagens resolvidas sem escalonamento imediato.

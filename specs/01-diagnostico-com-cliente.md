# 1. Como faremos o diagnostico do problema com o cliente

## Objetivo do diagnostico

Transformar uma ligacao geralmente subjetiva, como "meu carro esta fazendo um barulho estranho", em uma conversa agentic guiada por LLM que gere um registro tecnico padronizado e permita:

- identificar urgencia;
- classificar a categoria de falha conforme o banco de resolucoes;
- selecionar a garagem compativel conforme o banco de garagens;
- estimar pecas e tempo com base em casos historicos;
- reduzir idas desnecessarias do cliente ate a oficina.

## Dados que podem ser coletados

O agente deve coletar apenas dados que ajudem a consultar os arquivos existentes em `../database/`. Neste momento nao vamos criar um novo modelo de cliente, contato, placa, agenda ou ordem de servico.

### Dados alinhados a `vehicle-repair-data.json`

| Campo | Exemplo | Motivo |
| --- | --- | --- |
| `customer_description` | "Grinding noise when I press the brakes" | Busca textual em `GET /resolutions?q=` |
| `vehicle_data.make` | `Volkswagen` | Filtro `make` em resolucoes e `brand` em garagens |
| `vehicle_data.model` | `Golf` | Filtro `model` em resolucoes |
| `vehicle_data.year` | `2018` | Comparacao com casos historicos |
| `vehicle_data.engine_type` | `petrol` | Filtro `engine_type` em resolucoes |
| `vehicle_data.mileage` | `62400` | Comparacao com casos historicos |

### Dados alinhados a `garages-data.json`

| Campo | Exemplo | Motivo |
| --- | --- | --- |
| `country` | `UK` | Filtro de garagem |
| `city` | `London` | Filtro de garagem |
| `supported_brands` via `brand` | `Volkswagen` | Encontrar garagens que atendem a marca |
| `specialisms` via `specialism` | `brakes` | Encontrar garagens com a especialidade inferida |
| `serviceable_parts` via `part` | `front brake pads` | Encontrar garagens que atendem a peca provavel |
| `certified_ev` | `true` | Filtrar garagens certificadas para eletricos |

### Dados inferidos, nao coletados como modelo novo

Estes campos nao precisam existir como entrada inicial. Eles sao inferidos pelo agente a partir da conversa e dos resultados de `GET /resolutions`:

- `fault_category`
- `urgency`
- `parts_needed`
- `resolution_time_hours`
- `repair_id` de casos similares
- `garage_id` recomendado

## Conversa guiada pela LLM

O agente nao deve soar como formulario. Ele deve fazer perguntas curtas, uma ou duas por vez, adaptadas ao que o cliente ja explicou.

Exemplo:

```text
Cliente: Meu carro faz um barulho horrivel quando eu freio.
Agente: Entendi. Isso pode ser importante para sua seguranca. O pedal do freio continua respondendo normalmente? E esse barulho parece metal raspando?
Cliente: Sim, parece metal raspando.
Agente: Certo. Voce esta em um local seguro agora? Se o pedal estiver baixo, vibrando muito ou o carro demorar para parar, recomendo nao continuar dirigindo.
```

## Perguntas que a LLM deve cobrir

### Etapa 1: seguranca e urgencia

1. O que aconteceu com o veiculo? Esta resposta alimenta `customer_description`.
2. Qual e a marca, modelo, ano, tipo de motor e quilometragem aproximada? Estes dados alimentam `vehicle_data`.
3. Em qual cidade e pais o cliente precisa de atendimento? Estes dados alimentam os filtros de garagem.
4. Existe cheiro forte, fumaca, vazamento intenso, luz de oleo/temperatura, problema de freio ou pneu estourado? Estes sinais ajudam a inferir `urgency`.
5. O sintoma sugere uma categoria presente no banco, como `brakes`, `electrical`, `cooling`, `engine_management`, `steering_suspension`, `transmission`, `hvac`, `tyres`, `emissions`, `fuel_system` ou `bodywork_accessories`?

Se houver risco alto, o agente deve sugerir parada segura e guincho. Essa orientacao deriva de `urgency`, nao de um campo novo no banco.

### Etapa 2: sintoma principal

O agente deve inferir uma categoria inicial usando apenas valores encontrados em `fault_category`:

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

### Etapa 3: detalhamento do sintoma

Para cada sintoma, o agente deve coletar apenas o que ainda estiver faltando:

- descricao livre suficiente para `customer_description`;
- dados disponiveis de `vehicle_data`;
- cidade/pais para buscar garagem;
- sinais de risco para inferir `urgency`;
- termos tecnicos ou pecas provaveis para filtro `part`, quando aparecerem nos casos historicos.

## Classificacao de urgencia

| Urgencia | Criterios | Acao recomendada |
| --- | --- | --- |
| `do-not-drive` | Freio sem resposta, fumaca, vazamento forte, superaquecimento, luz de oleo, cheiro de combustivel | Orientar parada segura e guincho |
| `drive-to-nearest` | Barulho forte em freio/cambio/motor, luz de bateria, vazamento moderado | Levar com cautela a oficina mais proxima |
| `book-in` | Luz amarela, barulho leve, revisao, problema intermitente | Agendar diagnostico |

## Resultado esperado do diagnostico

Ao final da ligacao, o sistema deve gerar:

- resumo do problema em linguagem tecnica;
- `fault_category` sugerida;
- urgencia;
- `garage_id` recomendado;
- `resolution_time_hours` estimado a partir de casos historicos;
- `repair_id` de casos historicos similares;
- orientacao clara para o cliente.

## Exemplo de resumo gerado

```text
Cliente relata perda de forca em subidas, luz de injecao acesa e aumento de consumo ha 3 dias.
Veiculo roda, mas apresenta falhas intermitentes. Urgencia: book-in.
Categoria provavel: engine_management.
Casos similares em /resolutions indicam pecas provaveis como mass airflow sensor, vacuum hose ou spark plug.
Recomendada garagem de /garages com specialisms compatíveis com engine_management ou diagnostics.
```

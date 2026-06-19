# 5. Exemplo de conversa completa com tool calls

Este documento mostra uma triagem end-to-end: os estados percorridos, as chamadas de ferramenta e a saida final gerada pelo agente.

## Cenario

Cliente liga para a oficina. Relata barulho ao frear. Veiculo: Volkswagen Golf 2018, gasolina. Localizacao: Londres, UK.

---

## Turno 1 — estado: `collecting_context`

**Cliente:**  
Ola, meu carro esta fazendo um barulho horrivel quando eu piso no freio.

**Agente (LLM):**  
Ola! Entendi. Isso pode ser um sinal importante. Antes de tudo: o pedal do freio ainda esta respondendo normalmente? O carro para sem demora?

**Cliente:**  
Sim, ainda para, mas o barulho e muito alto. Parece metal raspando.

---

## Turno 2 — estado: `safety_check`

**Agente:**  
Obrigado por descrever. Um barulho de metal ao frear pode indicar pastilhas muito desgastadas. Se o pedal baixar mais do que o normal, o carro demorar para parar ou sentir vibracao intensa ao frear, recomendo nao dirigir e chamar guincho. Por enquanto, parece que pode ir com cuidado ate a oficina. Voce sabe me dizer qual e a marca e modelo do seu carro, e em que cidade esta?

**Cliente:**  
E um Volkswagen Golf 2018, gasolina. Estou em Londres.

---

## Turno 3 — estado: `clarifying_symptoms`

**Agente:**  
Perfeito. Mais uma pergunta rapida: quantos quilometros aproximados o carro tem?

**Cliente:**  
Acho que uns 62 mil quilometros.

**Agente (interno — contexto coletado ate aqui):**  
```json
{
  "customer_description": "Barulho de metal ao frear, especialmente em baixa velocidade. Freio ainda responde.",
  "vehicle_data": {
    "make": "Volkswagen",
    "model": "Golf",
    "year": 2018,
    "engine_type": "petrol",
    "mileage": 62000
  },
  "country": "UK",
  "city": "London"
}
```

---

## Turno 4 — estado: `tool_lookup`

O agente tem dados suficientes para consultar os dois endpoints.

### Chamada 1: `search_resolutions`

```json
{
  "name": "search_resolutions",
  "arguments": {
    "fault_category": "brakes",
    "make": "Volkswagen",
    "model": "Golf",
    "engine_type": "petrol",
    "q": "grinding noise brakes"
  }
}
```

**Resposta da API (`GET /resolutions`):**

```json
{
  "total": 2,
  "items": [
    {
      "repair_id": "REP-0001",
      "customer_description": "There's a grinding noise when I press the brakes, especially at low speed...",
      "fault_category": "brakes",
      "urgency": "drive-to-nearest",
      "resolution": "Front brake pads worn to metal. Replaced front brake pads and resurfaced discs on both sides.",
      "vehicle_data": {
        "make": "Volkswagen",
        "model": "Golf",
        "year": 2018,
        "engine_type": "petrol",
        "mileage": 62400
      },
      "parts_needed": ["front brake pads x2", "brake disc x2"],
      "resolution_time_hours": 2.0
    },
    {
      "repair_id": "REP-0006",
      "customer_description": "I can smell something burning when I stop after a long drive...",
      "fault_category": "brakes",
      "urgency": "drive-to-nearest",
      "resolution": "Rear brake caliper seized. Caliper replaced and brake fluid flushed.",
      "vehicle_data": {
        "make": "BMW",
        "model": "3 Series",
        "year": 2015,
        "engine_type": "diesel",
        "mileage": 103400
      },
      "parts_needed": ["rear brake caliper", "brake fluid DOT4 1L"],
      "resolution_time_hours": 3.0
    }
  ]
}
```

O agente prioriza REP-0001 (mesmo veiculo, mesmo sintoma, quilometragem proxima).  
Pecas provaveis: `front brake pads x2`, `brake disc x2`.  
Urgencia inferida: `drive-to-nearest`.

### Chamada 2: `search_garages`

```json
{
  "name": "search_garages",
  "arguments": {
    "country": "UK",
    "city": "London",
    "brand": "Volkswagen",
    "specialism": "brakes",
    "part": "front brake pads",
    "min_rating": 4.0
  }
}
```

**Resposta da API (`GET /garages`):**

```json
{
  "total": 1,
  "items": [
    {
      "garage_id": "GAR-0002",
      "name": "Southwark Brake & Tyre",
      "country": "UK",
      "city": "London",
      "lat": 51.503,
      "long": -0.0877,
      "supported_brands": ["Ford", "Volkswagen", "Vauxhall", "Nissan", "Hyundai"],
      "specialisms": ["brakes", "tyres", "steering_suspension"],
      "certified_ev": false,
      "capacity_per_day": 10,
      "serviceable_parts": ["front brake pads", "brake disc", "brake caliper", "brake fluid DOT4"],
      "num_ramps": 8,
      "rating": 4.7,
      "phone": "+44 20 7946 0002"
    }
  ]
}
```

---

## Turno 5 — estado: `recommendation_ready`

**Agente (resposta ao cliente):**  
Com base no que voce descreveu, o sintoma e muito parecido com desgaste severo das pastilhas de freio dianteiras. Encontrei uma oficina especializada em freios em Londres que atende Volkswagen Golf com alta avaliacao.

- **Oficina sugerida:** Southwark Brake & Tyre — tel. +44 20 7946 0002
- **Urgencia:** Va com cuidado ate la o quanto antes. Nao dirija em estrada ou rodovia ate resolver.
- **Prazo estimado:** cerca de 2 horas de servico.
- **Pecas provaveis:** pastilhas dianteiras e discos.

Posso transferir para um atendente para agendar, ou voce prefere ligar diretamente?

---

## Saida operacional gerada

```json
{
  "conversationState": "recommendation_ready",
  "urgency": "drive-to-nearest",
  "faultCategory": "brakes",
  "recommendedGarageId": "GAR-0002",
  "similarRepairIds": ["REP-0001"],
  "customerMessage": "Sintoma indica desgaste severo de pastilhas dianteiras. Va com cuidado ate a oficina. Evite estradas ate o reparo.",
  "technicalSummary": "Cliente (VW Golf 2018 petrol, ~62.000km, London UK) relata ruido de metal ao frear em baixa velocidade. Freio ainda responde. Caso REP-0001 identico: pastilhas gastas ate o metal, discos. Urgencia: drive-to-nearest. Garagem GAR-0002 (Southwark Brake & Tyre) tem specialism brakes, atende VW, tem as pecas. Tempo estimado: 2h."
}
```

---

## Resumo dos estados percorridos

| # | Estado | O que aconteceu |
| --- | --- | --- |
| 1 | `collecting_context` | Cliente relatou o sintoma inicial |
| 2 | `safety_check` | Agente verificou risco imediato e coletou marca/modelo/cidade |
| 3 | `clarifying_symptoms` | Agente coletou quilometragem restante |
| 4 | `tool_lookup` | Chamou `search_resolutions` e `search_garages` |
| 5 | `recommendation_ready` | Entregou recomendacao ao cliente e gerou resumo tecnico |

O fluxo foi concluido em 5 turnos sem handoff humano, dentro do limite de 4 chamadas de ferramenta definido no orquestrador.

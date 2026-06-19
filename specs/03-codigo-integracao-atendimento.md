# 3. Codigo e arquitetura de integracao

## Arquitetura

```text
Telefone / WhatsApp / Webchat
  -> transcricao ou mensagem
  -> agente LLM de triagem
  -> tool search_resolutions -> GET /resolutions
  -> tool search_garages -> GET /garages
  -> resposta ao cliente
  -> resumo tecnico para CRM / atendente / agenda
```

## Responsabilidade da camada de integracao

- receber audio transcrito ou mensagem do cliente;
- manter historico da conversa;
- enviar cada turno para a LLM;
- disponibilizar ferramentas read-only para a LLM;
- validar a saida operacional da LLM sem criar novo modelo de dados;
- registrar resumo tecnico no sistema interno da oficina;
- transferir para humano quando necessario.

## Campos permitidos na coleta

A integracao deve pedir e armazenar temporariamente apenas os campos necessarios para consultar os datasets existentes:

```ts
type CollectedContext = {
  customer_description?: string;
  vehicle_data?: {
    make?: string;
    model?: string;
    year?: number;
    engine_type?: string;
    mileage?: number;
  };
  country?: string;
  city?: string;
};
```

Campos como nome, telefone, placa, agenda, bairro, tipo de uso e ordem de servico pertencem ao sistema do cliente, nao ao modelo deste projeto nesta etapa.

## Ferramentas do agente

```ts
type ToolCall =
  | {
      name: "search_resolutions";
      arguments: {
        fault_category?: string;
        urgency?: "do-not-drive" | "drive-to-nearest" | "book-in";
        make?: string;
        model?: string;
        engine_type?: string;
        part?: string;
        q?: string;
      };
    }
  | {
      name: "search_garages";
      arguments: {
        country?: string;
        city?: string;
        brand?: string;
        specialism?: string;
        part?: string;
        certified_ev?: boolean;
        min_rating?: number;
      };
    };
```

## Prompt base do agente

```text
Voce e um agente de triagem automotiva para oficinas mecanicas.
Conduza a conversa em linguagem natural, com perguntas curtas e objetivas.
Sua prioridade e seguranca: se houver risco, oriente o cliente a parar em local seguro e nao dirigir.
Voce nao deve afirmar diagnostico definitivo. Fale em categoria provavel, casos similares e proximo passo recomendado.
Use ferramentas de leitura para buscar resolucoes historicas e garagens compativeis.
Finalize somente quando tiver urgencia, categoria provavel, mensagem ao cliente e resumo tecnico.
Responda sempre em JSON valido no formato definido.
```

## Esqueleto de orquestracao

```ts
async function runTriageTurn({ llm, api, history, customerMessage }) {
  const messages = [
    { role: "system", content: SYSTEM_PROMPT },
    ...history,
    { role: "user", content: customerMessage }
  ];

  for (let step = 0; step < 4; step++) {
    const response = await llm.complete({
      messages,
      tools: [searchResolutionsTool, searchGaragesTool],
      responseFormat: "json"
    });

    if (!response.toolCalls?.length) {
      return JSON.parse(response.content);
    }

    for (const call of response.toolCalls) {
      const result =
        call.name === "search_resolutions"
          ? await api.get("/resolutions", call.arguments)
          : await api.get("/garages", call.arguments);

      messages.push({
        role: "tool",
        name: call.name,
        content: JSON.stringify(result)
      });
    }
  }

  return {
    conversationState: "handoff_required",
    similarRepairIds: [],
    customerMessage: "Vou transferir para um atendente humano para continuar com seguranca.",
    technicalSummary: "Triagem excedeu o limite de chamadas de ferramenta."
  };
}
```

## Saida esperada para o atendimento

Esta saida e operacional, nao um novo schema persistente.

```json
{
  "conversationState": "recommendation_ready",
  "urgency": "drive-to-nearest",
  "faultCategory": "brakes",
  "recommendedGarageId": "GAR-0002",
  "similarRepairIds": ["REP-0001"],
  "customerMessage": "Recomendamos avaliar os freios o quanto antes. Se o pedal estiver baixo ou o carro demorar para parar, nao dirija.",
  "technicalSummary": "Ruido de metal ao frear. Caso similar REP-0001 indica pastilhas/discos gastos."
}
```

## Eventos minimos

| Evento | Acao |
| --- | --- |
| `conversation.started` | Criar sessao interna |
| `message.received` | Enviar turno para a LLM |
| `tool.called` | Consultar `/resolutions` ou `/garages` |
| `recommendation.generated` | Exibir resultado |
| `handoff.required` | Transferir para humano |
| `appointment.created` | Registrar agendamento no sistema do cliente |

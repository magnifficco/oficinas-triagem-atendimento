# 4. Integracao com APIs read-only

## Decisao de arquitetura

A API publica do projeto tera apenas metodos `GET`. O agente LLM pode consultar dados, mas nao cria, altera ou remove registros.

Endpoints:

- `GET /garages`
- `GET /resolutions`

Datasets:

- `../database/garages-data.json`
- `../database/vehicle-repair-data.json`

## `GET /garages`

Retorna oficinas mecanicas filtradas por localizacao, marca, especialidade, peca, certificacao EV e nota.

Parametros:

| Parametro | Exemplo | Descricao |
| --- | --- | --- |
| `country` | `UK` | Pais |
| `city` | `London` | Cidade |
| `brand` | `Volkswagen` | Marca atendida |
| `specialism` | `brakes` | Especialidade tecnica |
| `part` | `spark plug` | Peca ou item reparavel |
| `certified_ev` | `true` | Apenas oficinas certificadas para eletricos |
| `min_rating` | `4.5` | Nota minima |

Exemplo:

```http
GET /garages?city=London&brand=Volkswagen&specialism=brakes
```

Resposta:

```json
{
  "total": 1,
  "items": [
    {
      "garage_id": "GAR-0001",
      "name": "North London Auto Centre",
      "country": "UK",
      "city": "London",
      "lat": 51.5641,
      "long": -0.1018,
      "supported_brands": ["Volkswagen", "Audi", "Skoda", "Seat"],
      "specialisms": ["engine_management", "electrical", "diagnostics"],
      "certified_ev": false,
      "capacity_per_day": 8,
      "serviceable_parts": ["ignition coil", "spark plug"],
      "num_ramps": 6,
      "rating": 4.5,
      "phone": "+44 20 7946 0001"
    }
  ]
}
```

## `GET /resolutions`

Retorna casos historicos de reparo para apoiar a pre-triagem da LLM.

Parametros:

| Parametro | Exemplo | Descricao |
| --- | --- | --- |
| `fault_category` | `brakes` | Categoria da falha |
| `urgency` | `drive-to-nearest` | Urgencia |
| `make` | `Volkswagen` | Marca |
| `model` | `Golf` | Modelo |
| `engine_type` | `petrol` | Tipo de motor |
| `part` | `brake pad` | Peca usada |
| `q` | `grinding noise` | Busca textual no relato e na resolucao |

Exemplo:

```http
GET /resolutions?fault_category=brakes&q=grinding
```

Resposta:

```json
{
  "total": 1,
  "items": [
    {
      "repair_id": "REP-0001",
      "customer_description": "There's a grinding noise when I press the brakes...",
      "fault_category": "brakes",
      "urgency": "drive-to-nearest",
      "resolution": "Front brake pads worn to metal...",
      "vehicle_data": {
        "make": "Volkswagen",
        "model": "Golf",
        "year": 2018,
        "engine_type": "petrol",
        "mileage": 62400,
        "vin": "WVWZZZ1KZAM123401"
      },
      "parts_needed": ["front brake pads x2", "brake disc x2"],
      "resolution_time_hours": 2.0
    }
  ]
}
```

## Contrato resumido

```yaml
paths:
  /garages:
    get:
      parameters: [country, city, brand, specialism, part, certified_ev, min_rating]
      response: { total: number, items: Garage[] }
  /resolutions:
    get:
      parameters: [fault_category, urgency, make, model, engine_type, part, q]
      response: { total: number, items: Resolution[] }
```

## Regras de exposicao

- Nao expor `POST`, `PUT`, `PATCH` ou `DELETE`.
- Nao gravar alteracoes nos JSONs pela API publica.
- Retornar sempre `{ "total": number, "items": [] }`.
- Permitir filtros simples por query string.
- Tratar `urgency = do-not-drive` como sinal de seguranca para o agente.

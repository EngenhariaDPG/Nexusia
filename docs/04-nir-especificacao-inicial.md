# 04 — NIR: especificação inicial

**NIR (Nexus Intermediate Representation)** é a representação estruturada usada para transportar problemas, conhecimento consultado, operações e resultados entre os componentes do NEXUSIA.

Esta é uma especificação conceitual inicial, ainda sujeita a revisão. O exemplo JSON é ilustrativo e não constitui um schema validado.

## 1. Objetivos

- desacoplar o núcleo da linguagem natural;
- tornar premissas e condições explícitas;
- preservar tipos e unidades;
- permitir rastreabilidade;
- suportar diferentes interfaces e motores;
- validar entradas antes da execução.

## 2. Requisitos

1. Ser serializável em formato interoperável, inicialmente JSON.
2. Ter versão explícita.
3. Distinguir consulta, premissa, operação e resultado.
4. Permitir identificadores estáveis para entidades e afirmações.
5. Registrar unidades quando houver grandezas físicas.
6. Registrar proveniência e estado epistêmico.
7. Permitir resultados parciais e declaração de insuficiência.
8. Evitar dependência de uma biblioteca ou LLM específico.

## 3. Objetos conceituais

### 3.1 Task

Descreve o objetivo solicitado: calcular, comparar, provar, consultar, simular ou verificar.

### 3.2 Entity

Representa um objeto, sistema, conceito ou variável. Pode ter tipo, identificador e propriedades.

### 3.3 Assertion

Declara uma proposição com classificação epistêmica, contexto, fonte e condições de validade.

### 3.4 Assumption

Registra uma premissa adotada para resolver a tarefa. Premissas fornecidas pelo usuário devem ser diferenciadas de premissas recuperadas da memória.

### 3.5 Operation

Descreve uma transformação ou operação solicitada, com entradas e saídas tipadas.

### 3.6 Constraint

Registra uma condição que deve ser satisfeita, como igualdade, intervalo, domínio ou compatibilidade dimensional.

### 3.7 Evidence / Provenance

Aponta para fonte, observação, documento, medição ou registro que sustenta uma afirmação.

### 3.8 Result

Representa o resultado, estado da execução, limitações e derivação.

## 4. Exemplo ilustrativo

Problema: para uma massa constante, comparar a energia cinética quando a velocidade dobra.

```json
{
  "nir_version": "0.1",
  "task": {
    "id": "task-001",
    "kind": "compare",
    "target": "kinetic_energy",
    "domain": "classical_mechanics"
  },
  "entities": [
    {
      "id": "mass",
      "type": "physical_quantity",
      "symbol": "m",
      "unit": "kg"
    },
    {
      "id": "initial_velocity",
      "type": "physical_quantity",
      "symbol": "v1",
      "unit": "m/s"
    },
    {
      "id": "final_velocity",
      "type": "physical_quantity",
      "symbol": "v2",
      "unit": "m/s"
    }
  ],
  "assumptions": [
    {
      "id": "a1",
      "statement": "mass_is_constant",
      "source": "user_input"
    },
    {
      "id": "a2",
      "statement": "v2_equals_2_times_v1",
      "source": "user_input"
    }
  ],
  "knowledge_refs": [
    "classical_mechanics.kinetic_energy"
  ],
  "operations": [
    {
      "id": "op-001",
      "kind": "substitute",
      "target": "kinetic_energy",
      "expression": "E = (1/2) * m * v^2"
    },
    {
      "id": "op-002",
      "kind": "derive_ratio",
      "numerator": "E2",
      "denominator": "E1"
    }
  ],
  "expected_output": {
    "kind": "symbolic_ratio",
    "include_derivation": true
  }
}
```

Resultado matemático esperado para as premissas acima: (E_2/E_1=4). A conclusão depende do modelo clássico de energia cinética e da hipótese de massa constante.

## 5. Estados de execução

Estados iniciais sugeridos:

- `accepted`: estrutura válida e tarefa aceita;
- `needs_clarification`: falta informação para interpretar a solicitação;
- `insufficient_information`: a tarefa foi compreendida, mas faltam premissas ou dados;
- `in_progress`: execução em andamento;
- `completed`: resultado produzido;
- `rejected`: representação inválida ou operação não suportada;
- `inconsistent`: premissas ou restrições incompatíveis;
- `unverified`: resultado produzido, mas não verificado no nível requerido.

## 6. Resultado e trilha de derivação

Um resultado deverá carregar, no mínimo:

- identificador da tarefa;
- estado;
- valor ou conclusão;
- unidade, quando aplicável;
- premissas utilizadas;
- referências de conhecimento;
- operações executadas;
- verificações realizadas;
- limitações e avisos.

## 7. Questões em aberto

- JSON Schema ou outro mecanismo formal de validação?
- Como representar lógica de primeira ordem sem limitar extensões futuras?
- Como expressar incerteza probabilística sem confundi-la com confiança textual?
- Como modelar tempo, causalidade e contexto?
- Como representar equações dimensionais e sistemas de unidades?
- Como garantir compatibilidade entre versões da NIR?

Essas decisões deverão ser resolvidas por casos de uso e testes, não por antecipação excessiva.

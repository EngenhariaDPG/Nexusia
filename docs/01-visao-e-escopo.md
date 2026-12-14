# 01 — Visão e escopo

## 1. Problema de pesquisa

Modelos de linguagem são interfaces poderosas para interação humana, mas frequentemente combinam em seus parâmetros capacidades linguísticas, regularidades estatísticas e grandes quantidades de conhecimento factual. Isso torna difícil inspecionar, atualizar e rastrear precisamente a origem de uma resposta.

NEXUSIA investiga uma arquitetura alternativa: separar a comunicação em linguagem natural do processamento cognitivo e do armazenamento do conhecimento utilizado nas inferências.

A proposta não é eliminar redes neurais. É investigar quais responsabilidades precisam de componentes neurais e quais podem ser executadas por estruturas simbólicas, matemáticas, relacionais ou computacionais verificáveis.

## 2. Hipótese central

Um sistema modular pode executar uma parcela útil de tarefas de raciocínio se:

- os problemas forem convertidos para uma representação intermediária explícita;
- o conhecimento relevante for armazenado externamente e acompanhado de contexto e proveniência;
- operações de inferência forem executadas por mecanismos especializados;
- os resultados forem submetidos a verificações apropriadas;
- a interface linguística não seja tratada como autoridade sobre a validade das conclusões.

Essa hipótese precisa ser testada. Não se assume que a arquitetura será superior a LLMs em tarefas gerais.

## 3. Objetivo geral

Projetar, implementar e avaliar uma arquitetura cognitiva experimental capaz de representar conhecimento explicitamente, realizar inferências rastreáveis e comunicar resultados por uma interface desacoplada do núcleo de raciocínio.

## 4. Objetivos específicos

1. Definir uma representação intermediária independente da linguagem natural.
2. Criar uma memória estruturada para fatos, conceitos, regras e modelos.
3. Implementar operações determinísticas de inferência.
4. Integrar ferramentas matemáticas e de resolução de restrições.
5. Registrar premissas, condições de validade e proveniência.
6. Criar mecanismos de detecção de inconsistência e insuficiência de informação.
7. Investigar como novas regras podem ser propostas, testadas e aprovadas.
8. Avaliar posteriormente o uso de um LLM exclusivamente como gateway linguístico.

## 5. Escopo inicial

O primeiro protótipo será deliberadamente restrito a domínios formais pequenos. Mecânica clássica introdutória é um domínio candidato porque permite expressar relações matemáticas, hipóteses e unidades.

Exemplos iniciais:

- segunda lei de Newton, em condições explicitadas;
- energia cinética clássica;
- trabalho de uma força constante em deslocamento retilíneo, com condições explicitadas.

O protótipo deverá responder perguntas que possam ser traduzidas para consultas formais, realizar cálculos e mostrar como chegou ao resultado.

## 6. Fora do escopo inicial

- inteligência artificial geral;
- consciência ou experiência subjetiva;
- compreensão irrestrita do mundo físico;
- descoberta automática de leis científicas verdadeiras;
- aprendizado autônomo sem supervisão ou validação;
- substituição de ferramentas científicas especializadas;
- integração obrigatória com um LLM;
- treinamento de um modelo neural próprio antes de validar o núcleo formal.

## 7. Critérios de sucesso do MVP

O MVP será considerado tecnicamente promissor se demonstrar, em um conjunto de testes documentado:

- inferências corretas a partir de premissas fornecidas;
- distinção entre conclusão derivada e informação não disponível;
- rastreabilidade das premissas utilizadas;
- tratamento coerente de unidades;
- rejeição ou sinalização de condições incompatíveis;
- recombinação de regras em problemas não usados como exemplos diretos;
- resultados reproduzíveis em ambiente local.

A taxa de sucesso deverá ser medida em testes previamente definidos, e não apenas em demonstrações escolhidas depois da implementação.

## 8. Limitações epistemológicas

Um sistema formal pode demonstrar que uma conclusão decorre de determinadas premissas segundo regras especificadas. Isso não demonstra, por si só, que as premissas são verdadeiras no mundo.

Por isso, NEXUSIA deverá distinguir:

- **validade lógica:** a conclusão decorre das premissas?
- **validade matemática:** a transformação ou cálculo está correto?
- **adequação do modelo:** o modelo é apropriado ao problema?
- **validade empírica:** as premissas correspondem às observações disponíveis?
- **aplicabilidade:** as condições de uso foram respeitadas?

Essas dimensões não devem ser reduzidas a um único indicador de confiança.

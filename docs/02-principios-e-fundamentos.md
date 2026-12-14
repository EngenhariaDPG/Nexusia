# 02 — Princípios e fundamentos

Este documento registra as decisões conceituais que devem orientar a arquitetura. São princípios de projeto, não resultados experimentais já comprovados.

## 1. Separação entre raciocínio e conhecimento

O NEXUS CORE deverá conter mecanismos gerais para operar sobre representações: unificação, substituição, composição de relações, aplicação de regras, resolução matemática e planejamento.

O conhecimento específico — por exemplo, propriedades de materiais, equações físicas ou dados de sensores — deverá ser mantido em memória externa sempre que possível.

A separação é funcional, não absoluta. Um algoritmo de raciocínio também contém conhecimento sobre como operar, e componentes neurais treinados podem internalizar regularidades. O objetivo é tornar o conhecimento de domínio explícito, atualizável e rastreável.

## 2. Pesos neurais não equivalem a lógica pura

Não é tecnicamente prudente afirmar que pesos de uma rede neural podem conter somente lógica abstrata. O treinamento estatístico ajusta parâmetros para reproduzir regularidades dos dados e pode codificar linguagem, representações, heurísticas e associações.

A hipótese de NEXUSIA é mais operacional: reduzir a responsabilidade do modelo neural por armazenar fatos e executar inferências críticas. Quando um LLM for usado, ele deverá traduzir solicitações e apresentar resultados, enquanto o núcleo e a memória fornecem as operações e os dados verificáveis.

## 3. Conhecimento tipado e epistemicamente classificado

A memória não deve tratar toda informação como “fato”. Cada registro deverá indicar sua natureza. Categorias iniciais:

- **Definição:** estabelece o significado de um termo ou símbolo.
- **Axioma/postulado:** premissa adotada dentro de um sistema formal.
- **Regra:** autoriza uma transformação ou inferência.
- **Hipótese:** proposição ainda não estabelecida.
- **Observação:** dado obtido por medição ou registro.
- **Modelo:** representação simplificada de um sistema ou fenômeno.
- **Lei empírica:** relação apoiada por evidências dentro de um domínio de validade.
- **Teorema/conclusão:** resultado derivado de premissas por uma cadeia de inferência.

A classificação não garante verdade; ela informa como o sistema deve tratar cada registro.

## 4. Proveniência e rastreabilidade

Toda afirmação relevante deverá, quando aplicável, registrar:

- origem ou fonte;
- autor ou instituição;
- data de criação e de aquisição;
- método de obtenção;
- condições e domínio de validade;
- dependências de outras afirmações;
- versão e estado de revisão.

Uma conclusão deverá apontar para as premissas e regras que a produziram.

## 5. Verificação em camadas

“Verificado” não será um rótulo genérico. O sistema deverá registrar que tipo de verificação foi realizado:

1. validação estrutural da representação;
2. consistência de tipos e dimensões;
3. correção algébrica ou computacional;
4. satisfação de restrições;
5. validade da derivação formal;
6. adequação empírica das premissas, quando houver evidência para avaliá-la.

Uma prova formal não valida automaticamente um modelo físico ou suas premissas empíricas.

## 6. Aprendizado controlado

O sistema poderá propor novas relações ou regras a partir de exemplos, dados ou problemas resolvidos. Inicialmente, essas propostas serão armazenadas como candidatas.

Fluxo proposto:

1. registrar a hipótese;
2. indicar a origem e o contexto;
3. gerar casos de teste;
4. testar consistência e contraexemplos;
5. comparar com conhecimento existente;
6. solicitar revisão quando necessário;
7. promover a regra somente após critérios explícitos de aprovação.

Não haverá promoção automática de uma hipótese para fato confirmado no MVP.

## 7. Abstração independente da linguagem

A linguagem natural é uma forma de interação, não necessariamente a representação interna mais adequada para cálculo ou inferência.

NIR deverá representar entidades, tipos, relações, quantidades, unidades, premissas e operações de maneira estruturada. A mesma representação deverá poder ser produzida por uma interface linguística, uma API, um programa ou entrada manual.

## 8. Modularidade e substituibilidade

Os módulos deverão se comunicar por contratos explícitos. Um mecanismo de álgebra poderá ser substituído sem reescrever a memória; um LLM poderá ser trocado sem alterar as regras de inferência; uma base relacional poderá evoluir para uma estrutura de grafo sem modificar o significado da NIR.

## 9. Princípio de insuficiência

Quando faltarem premissas, dados ou condições de validade, o sistema deverá declarar a insuficiência em vez de completar lacunas silenciosamente.

A saída “não é possível concluir com os dados disponíveis” é um resultado válido e desejável.

# 05 — Roteiro de desenvolvimento

O roteiro prioriza a validação de um núcleo pequeno e reproduzível antes de adicionar redes neurais, interfaces complexas ou mecanismos de aprendizado.

## Fase 0 — Especificação

**Objetivo:** reduzir ambiguidades antes da implementação.

Entregáveis:
- visão e escopo;
- princípios epistemológicos;
- arquitetura lógica;
- especificação inicial da NIR;
- critérios de avaliação;
- decisões de tecnologia justificadas.

Critério de saída: um conjunto pequeno de problemas de teste pode ser descrito sem depender de linguagem natural.

## Fase 1 — Núcleo determinístico mínimo

**Objetivo:** executar operações formais simples sem LLM.

Módulos candidatos:
- parser/validador NIR;
- catálogo de conceitos e afirmações;
- motor de unificação e substituição;
- aplicação de regras;
- trilha de derivação;
- testes automatizados.

Casos iniciais:
1. substituição algébrica simples;
2. aplicação de modus ponens;
3. encadeamento de duas ou mais regras;
4. resposta de insuficiência quando falta uma premissa;
5. identificação de premissas contraditórias em um caso controlado.

## Fase 2 — Matemática e domínio físico restrito

**Objetivo:** integrar cálculo simbólico e unidades.

Conteúdo candidato:
- energia cinética clássica;
- segunda lei de Newton em condições declaradas;
- trabalho de força constante em deslocamento retilíneo.

Ferramentas candidatas:
- SymPy para álgebra simbólica;
- Pint ou unyt para unidades.

Critério de saída: o sistema calcula resultados e preserva hipóteses, dimensões e derivação.

## Fase 3 — Memória persistente

**Objetivo:** armazenar conhecimento e proveniência fora do código.

SQLite é a opção inicial por simplicidade. A estrutura deve permitir:
- entidades;
- afirmações tipadas;
- regras;
- fontes;
- condições de validade;
- versões;
- estado de revisão.

Não introduzir banco vetorial ou grafo dedicado antes de um experimento mostrar necessidade.

## Fase 4 — Verificação e restrições

**Objetivo:** ampliar a capacidade de detectar problemas.

Avaliar:
- verificação dimensional;
- restrições algébricas;
- detecção de inconsistências;
- solver SMT como Z3.

A integração deverá ser justificada por casos que o motor básico não resolva adequadamente.

## Fase 5 — Aprendizado controlado

**Objetivo:** investigar geração de regras candidatas.

O sistema poderá sugerir relações a partir de exemplos, mas deverá:
- registrar a hipótese e sua origem;
- gerar testes independentes;
- procurar contraexemplos;
- comparar com regras existentes;
- manter estado de revisão;
- impedir promoção silenciosa para conhecimento aprovado.

## Fase 6 — Gateway linguístico

**Objetivo:** permitir interação em linguagem natural sem acoplar o LLM ao raciocínio central.

O gateway deverá:
- transformar solicitações em NIR;
- detectar ambiguidades;
- solicitar dados faltantes;
- encaminhar NIR ao núcleo;
- explicar resultados sem alterar a derivação;
- preservar avisos e limitações.

Um modelo compacto local poderá ser avaliado. A escolha dependerá de benchmarks e dos recursos de hardware disponíveis.

## Fase 7 — Avaliação comparativa

Comparar:
- núcleo sem LLM;
- núcleo com gateway LLM;
- LLM sozinho, quando aplicável.

Avaliar tarefas equivalentes, custo computacional, latência, taxa de erros, rastreabilidade e robustez a premissas incompletas.

## Métricas

| Métrica | O que avalia |
|---|---|
| Correção de inferência | Conclusões válidas em relação às premissas |
| Rastreabilidade | Possibilidade de reconstruir a derivação |
| Consistência | Detecção de conflitos nos casos de teste |
| Adequação dimensional | Compatibilidade de unidades |
| Generalização combinatória | Recombinação de regras em casos inéditos |
| Insuficiência bem detectada | Recusa em concluir sem dados necessários |
| Latência | Tempo de execução |
| Uso de recursos | RAM, CPU e eventualmente VRAM |

## Regra de evolução

Uma fase não será considerada concluída apenas porque o código executa. Ela deverá possuir testes reproduzíveis, resultados registrados e limitações documentadas.

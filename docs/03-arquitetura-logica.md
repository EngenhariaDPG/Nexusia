# 03 — Arquitetura lógica

## 1. Visão geral

A arquitetura proposta separa entrada e saída linguística, representação formal, memória, raciocínio e verificação.

```mermaid
flowchart TD
    U[Usuário / Aplicação] --> LG[Gateway de linguagem]
    LG --> NIR[NIR - Representação intermediária]
    NIR --> OR[Orquestrador]
    OR <--> MEM[Memória de conhecimento]
    OR --> RE[Motor de raciocínio]
    OR --> ME[Motor matemático]
    OR --> CE[Motor de restrições e verificação]
    RE <--> MEM
    ME <--> MEM
    CE --> OR
    OR --> RES[Resultado estruturado + derivação]
    RES --> LG
    LG --> U
    OR --> LC[Registro de hipóteses candidatas]
    LC --> VAL[Validação / revisão]
    VAL --> MEM
```

O diagrama descreve responsabilidades lógicas. Não representa componentes já implementados.

## 2. Gateway de linguagem

Responsabilidades:

- interpretar solicitações em linguagem natural;
- produzir uma representação NIR válida;
- pedir esclarecimentos quando a solicitação for ambígua;
- converter resultados estruturados em explicações compreensíveis.

Um LLM poderá ser usado nessa camada. Ele não deverá ser a fonte autoritativa de fatos ou provas. O gateway não poderá alterar silenciosamente as premissas ou omitir incertezas do resultado.

O núcleo deverá continuar utilizável sem gateway, por meio de NIR escrita manualmente, arquivos ou API.

## 3. NIR — Nexus Intermediate Representation

Contrato intermediário entre os módulos. Deverá ser independente de fornecedor de LLM, linguagem de programação e interface.

Responsabilidades:

- identificar entidades e variáveis;
- declarar tipos e unidades;
- expressar premissas e condições;
- descrever consultas e operações;
- carregar referências de conhecimento;
- representar resultados, limitações e derivações.

A especificação inicial está em [04 — NIR](04-nir-especificacao-inicial.md).

## 4. Orquestrador

Coordena a execução de uma tarefa. Deve:

- validar a estrutura NIR;
- identificar quais módulos são necessários;
- recuperar conhecimento relevante;
- construir uma sequência de operações;
- encaminhar resultados para verificação;
- consolidar a resposta e a trilha de derivação.

O orquestrador não deve inventar conhecimento para preencher lacunas.

## 5. Memória de conhecimento

Armazena conteúdo externo aos parâmetros de modelos neurais. Categorias previstas:

- conceitos e definições;
- entidades e propriedades;
- fatos e observações;
- regras de inferência;
- equações e modelos;
- hipóteses;
- fontes e evidências;
- histórico de versões e revisões.

A escolha inicial de armazenamento deverá privilegiar simplicidade e rastreabilidade. SQLite é candidato para o MVP; um banco de grafos ou índice vetorial poderá ser avaliado quando houver necessidade demonstrada.

## 6. Motor de raciocínio

Executa operações simbólicas determinísticas, inicialmente:

- unificação de variáveis e termos;
- substituição;
- aplicação de regras;
- modus ponens;
- encadeamento de regras;
- composição de relações;
- detecção de conflitos simples.

O motor deverá retornar não apenas uma conclusão, mas também as regras e premissas utilizadas.

## 7. Motor matemático e dimensional

Responsável por manipulação algébrica, simplificação e cálculo. Bibliotecas como SymPy podem ser avaliadas para álgebra simbólica. Um pacote de unidades, como Pint, poderá auxiliar na análise dimensional.

A biblioteca executa operações matemáticas; o sistema ainda precisa verificar se a equação, as unidades e as condições físicas escolhidas são apropriadas.

## 8. Verificação e restrições

Camada para validar tipos, unidades, restrições e consistência. Um solver SMT, como Z3, é uma opção a avaliar para problemas de satisfatibilidade e restrições.

Provas formais mais rigorosas, por exemplo com Lean, ficam fora do primeiro MVP e só serão consideradas se os experimentos justificarem sua complexidade.

## 9. Aprendizado e descoberta

Recebe exemplos, observações e resultados e pode propor relações candidatas. As propostas deverão ser isoladas do conhecimento aprovado até passarem por testes e revisão.

## 10. Interfaces e contratos

Os módulos não deverão depender diretamente das estruturas internas uns dos outros. A comunicação deverá ocorrer por contratos versionados, com NIR como formato central para tarefas e resultados.

## 11. Execução sem LLM

A primeira versão deverá funcionar sem modelo linguístico. A entrada poderá ser um documento JSON NIR ou uma chamada programática. Isso permite testar o núcleo sem confundir erros de interpretação linguística com erros de raciocínio.

## 12. Restrições de engenharia

O protótipo inicial deve ser compatível com execução local e recursos modestos. Evitar dependências pesadas sem necessidade medida. A arquitetura deverá permitir testes unitários, logs de derivação e reprodução de experimentos.

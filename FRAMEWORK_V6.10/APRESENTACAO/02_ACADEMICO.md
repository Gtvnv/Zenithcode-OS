---
documento: ZenithCode OS — Versão Acadêmica
publico: orientador, banca, par de pesquisa
foco: rigor, contribuição falseável, posicionamento na literatura
autor: Gustavo Vianna
---

# ZenithCode OS — Visão Acadêmica
### Governança determinística de IA no ciclo de desenvolvimento, fundada no princípio de missão crítica

---

## O problema de pesquisa

Assistentes de IA generativa aceleram a produção de código, mas a literatura empírica recente associa esse uso ao aumento de densidade de defeitos, vulnerabilidades e dívida técnica. A indústria respondeu com *quality gates* isolados. **Falta** um modelo de governança que (a) trate a IA como componente probabilístico não-autoritativo, (b) decida a integração por regra determinística, e (c) **garanta, de forma verificável sob ruptura**, que o caminho crítico opera mesmo com a IA desligada ou corrompida.

## A tese central (falseável)

> A IA generativa atua como **sugestão probabilística não-autoritativa**; o bloqueio de integração é decidido por **regras determinísticas** sobre a AST, contratos e tabelas normativas. A operação do caminho crítico **não depende** do componente probabilístico — propriedade verificável e automatizável em CI.

Esta afirmação é **falseável**: se o *gating* não reduzir a densidade de defeitos, ou o reduzir ao custo de inflar o *lead time* além de uma margem de não-inferioridade pré-registrada, a tese é refutada. Resultado nulo bem medido é resultado válido.

## O delta frente à literatura

A novidade **não** é o *gating* (*policy-as-code* já existe), nem o *chaos engineering* (já existe). É a **operação-sob-ruptura como propriedade arquitetural invariante, falseável e verificável em CI** — um *breakdown* que submete o pipeline a falhas independentes e mede a taxa de interceptação, aplicado a um caminho de **consequência irreversível** (integridade fiscal), com o *trade-off* defeito × velocidade medido. Uma revisão sistemática da literatura (SLR) é entregável da fase inicial para sustentar — ou refutar — essa afirmação de novidade.

**Posicionamento:** SE empírica de código LLM (mede o problema); Clean/Hexagonal/DDD (a regra existe, falta *enforcement* IA-aware medido); DORA/SRE (base de medição); DO-178C / IEC 61508 (**fundamento teórico** — o princípio de determinismo no caminho crítico —, não domínio reivindicado nem alegação de conformidade).

## Justificativa do domínio (isomorfismo estrutural)

A integridade fiscal não é reivindicada como *safety-of-life*, mas opera como **laboratório seguro e estruturalmente isomórfico** aos princípios de missão crítica por combinar três propriedades: (1) **transição de estado irreversível** (após autorização e decurso de prazo, o erro consolida passivo legal); (2) **oráculo normativo externo e rígido** (schemas XML e regras da SEFAZ que rejeitam aproximações probabilísticas); e (3) **custo de falha objetivamente mensurável**.

## Rigor metodológico e desenho experimental

- **Design Science Research:** o framework é um artefato projetado e avaliado empiricamente.
- **Ambiente Sombra (*Shadowing* em Homologação SEFAZ):** os braços experimentais operam sobre uma réplica determinística do caminho fiscal conectada ao ambiente oficial de homologação da SEFAZ, preservando o termo *Gêmeo Digital* exclusivamente para o horizonte ciber-físico (P-11).
- **Unidade experimental e controle de viés (*carryover*):** para evitar viés de aprendizado humano e baixo poder estatístico ($N$), o experimento central executa um *benchmark* controlado de $N$ tarefas fiscais padronizadas (derivadas de Notas Técnicas reais da SEFAZ) nos três braços — **IA irrestrita**, **sem IA** e **gating determinístico** — complementado por um estudo de caso longitudinal no repositório real do Zyntra ERP.
- **Braço probatório não-tautológico (*Breakdown*):** para evitar tautologia (testar regras com defeitos desenhados para elas), o Teste do Apagão utiliza fontes de falha independentes da construção do portão: histórico real de rejeições da SEFAZ, testes de mutação (*mutation testing*) automatizados e saídas reais de LLMs em tarefas cegas. A captura é auto-atribuível pelo *build*, contornando viés de avaliador.
- **Pré-registro e ameaças à validade:** hipóteses e margens são pré-registradas antes da coleta, com margem de não-inferioridade derivada por literatura/sensibilidade. A principal ameaça à validade interna — o autor do framework ser também arquiteto do sistema-alvo (Zyntra ERP / Vertex) — é mitigada pelo pré-registro, pela automação do *breakdown* e pelo uso de um oráculo externo fora do controle do pesquisador (SEFAZ).
- **Honestidade de limite:** a atribuição causal a mecanismos individuais num ecossistema completo exige design fatorial; o mestrado isola e mede **um** mecanismo num caminho crítico; a expansão multidimensional é escopo de doutorado.

## Escopo honesto (o que se reivindica e fronteiras)

- **Medido:** integridade financeiro-fiscal (consequência irreversível, não letal).
- **Fundamento:** o princípio de missão crítica *safety* (determinismo no caminho crítico), transposto.
- **Fronteira do oráculo:** o portão determinístico garante conformidade com a **especificação vigente (P-14)** e invariantes estruturais, não onisciência legal; erros na modelagem da norma tributária pertencem à governança de requisitos, fora do escopo do *gate*.
- **Estudo de caso (ilustra):** a dimensão *security* do artefato real.
- **Horizonte (não medido):** o eixo *safety*/ciber-físico. Reivindicar *safety-of-life* sem validação em hardware seria desonesto.

## Disciplina epistêmica embutida

O framework carrega a própria falseabilidade como princípio (P-13): cada mecanismo tem critério de morte pré-registrado, e o sistema passa por *red team* adversarial em cadência — inclusive contra si mesmo. Esta proposta foi estressada por quatro rodadas de ataque adversarial simulando banca; o registro faz parte do método, não é adorno.

## Contribuições esperadas

1. Um modelo de composição "sugestão probabilística + decisão determinística" com propriedade de operação-sob-ruptura verificável.
2. Evidência empírica do *trade-off* defeito × velocidade num caminho de consequência irreversível, validada contra oráculo normativo externo.
3. Um método de verificação por *breakdown* não-tautológico em CI (reprodutível e determinístico).
4. Uma SLR do estado da arte em governança de IA no SDLC com garantia determinística.

---

*Gustavo Vianna · base de proposta para o Mestrado Profissional em Computação de Missão Crítica (MPCOMP — IEL/ITA)*
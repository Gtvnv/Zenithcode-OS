---
documento: Z2A — Roadmap dos 14 princípios (versão visual complementar)
versao: V6.10
status: vitrine — material de apresentação
autor_voz: Gustavo Vianna (GV)
natureza: dois roadmaps horizontais que se complementam — comportamento (runtime) e adoção (rollout)
publico: misto
---

# 🗺️ Roadmap dos 14 princípios

> **Por que dois roadmaps.** Os 14 princípios podem ser lidos por dois eixos de tempo diferentes, e os dois juntos contam a história inteira:
>
> - **Roadmap A — Comportamento:** a ordem em que os princípios **atuam** quando uma mudança atravessa o sistema (do pedido à evolução). É o *runtime* do framework — o que acontece a cada mudança, todo dia.
> - **Roadmap B — Adoção:** a ordem em que um time **implanta** os princípios ao adotar o Z2A (do Modo Bootstrap no Dia Zero até a missão crítica). É o *rollout* — acontece uma vez, por maturidade.
>
> A ligação entre eles: **o comportamento maduro (A) só existe depois que a adoção (B) completou.** Um time no Dia Zero/Dia 1 roda só o começo do fluxo A; um time maduro roda o fluxo inteiro. Os blocos abaixo são [Mermaid](https://mermaid.js.org/) — renderizam no GitHub, no VS Code com a extensão Mermaid, ou em [mermaid.live](https://mermaid.live). *Frases normativas são Lei; mecanismos citados são Sugestão; codinomes são Cultura.*

---

## Roadmap A · Comportamento — uma mudança atravessando o sistema

Leia da esquerda para a direita: é o caminho de **uma** mudança, do momento em que alguém a pede até a evolução do próprio framework. Cada estação mostra quais princípios estão no comando naquela etapa. A seta de retorno fecha o ciclo — o aprendizado da evolução realimenta a fundação.

```mermaid
flowchart LR
    A1["🏛️ FUNDAÇÃO<br/>──────<br/>P-03 arquitetura soberana<br/>P-02 segurança por mecanismo<br/>P-01 IA sugere, regra decide<br/><i>a constituição já está de pé</i>"]
    A2["🧱 ENTRADA<br/>──────<br/>P-14 base documentada (SPEC/ADR)<br/>P-04 dado por contrato + linhagem<br/><i>o gate tem o que verificar</i>"]
    A3["⚖️ DECISÃO<br/>──────<br/>P-07 auditor humano antes do capital<br/>P-06 mesmo número p/ arq. e finanças<br/><i>vale a pena gastar?</i>"]
    A4["🔌 PROVA<br/>──────<br/>P-01 Teste do Apagão (IA off)<br/>P-05 Error Budget + contenção em escada<br/>P-11 Gêmeo Digital (físico)<br/><i>sobrevive à ruptura?</i>"]
    A5["🚀 OPERAÇÃO<br/>──────<br/>P-10 sucesso = métrica de negócio<br/>P-12 fronteira única com o externo<br/>P-09 mede o artefato, nunca a pessoa<br/>P-08 pessoas são o substrato<br/><i>entrega valor sem ferir gente</i>"]
    A6["🔁 EVOLUÇÃO<br/>──────<br/>P-13 auto-refutação / red team<br/><i>a doutrina se questiona;<br/>o artefato certificado congela</i>"]

    A1 --> A2 --> A3 --> A4 -->
---
documento: Z2A — Versão Visual (diagramas de apresentação)
versao: V6.10
status: vitrine — material de apresentação
autor_voz: Gustavo Vianna (GV)
natureza: três recortes visuais do Z2A para mostrar o framework em uma olhada
publico: misto (abre qualquer conversa — comercial, acadêmica ou técnica)
---

# 🎨 Z2A em diagramas

> **Como usar.** Três diagramas, do mais simples ao mais estrutural. O primeiro conta a tese inteira em um fluxo; o segundo mostra como os 14 princípios se agrupam em 5 capacidades; o terceiro separa as 5 camadas que as pessoas costumam confundir. Os blocos abaixo são [Mermaid](https://mermaid.js.org/) — renderizam direto no GitHub, no VS Code com a extensão Mermaid, ou colados em [mermaid.live](https://mermaid.live). *Os codinomes (como Teste do Apagão) são Cultura; as frases normativas são Lei; os mecanismos citados são Sugestão.*

---

## 1 · A tese em um fluxo — "a IA sugere; a regra decide"

É o coração do Z2A. A IA entra como copiloto que **sugere**; uma **regra determinística** decide o que entra no build; e nada sobe sem passar pelo **Teste do Apagão** (prova que o sistema opera sem IA e sobrevive à ruptura).

```mermaid
flowchart TD
    DEV["👤 Engenheiro / Negócio<br/>pede uma mudança"]
    IA["🤖 IA (Copiloto · C-04)<br/>inteligência preditiva<br/><i>sugere — nunca decide</i>"]
    SUG["📄 Saída da IA<br/><i>'sugestão de risco máximo'</i><br/>assinada: modelo / seed / temperatura"]

    GATE{"⚖️ GATE DETERMINÍSTICO<br/>regra que decide<br/>AST · testes · contratos · arquitetura"}

    REJ["❌ Rejeitado<br/>não entra no build<br/>registrado no log imutável"]

    APAGAO{"🔌 TESTE DO APAGÃO<br/>2 eixos de prova"}
    EIXO1["Eixo 1 — Apagão<br/>IA 100% desligada<br/><i>todo fluxo crítico completa?</i>"]
    EIXO2["
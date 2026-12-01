# PRD — Redesign: Trânsito e gov.br

Diagnóstico de UX, case study, Figma e protótipo clicável em Next.js para o fluxo de recuperar acesso e baixar documento de trânsito.

## Problem Statement
O fluxo de recuperar acesso e baixar o documento de trânsito apresenta pontos de atrito documentados em relatórios de UX do próprio governo.

## Solution
Auditoria heurística com prints numerados, benchmark com 3 referências, mapeamento da jornada, design no Figma com mini design system e protótipo clicável em Next.js sem campos de login reais.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: Next.js, TypeScript, Figma
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Formulário de login ou senha funcionando, marca ou logotipo oficial do órgão, automação de acesso.

## Further Notes
- Pronto quando: pelo menos 15 problemas catalogados e priorizados, escopo aprovado antes de abrir o Figma, diagnóstico, case study, Figma e protótipo do fluxo principal publicado.

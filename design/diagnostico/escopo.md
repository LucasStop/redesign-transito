# Escopo proposto do redesign

**Status: aprovado em 2026-12-01 pelo Lucas.** Decisões registradas na seção "Decisões".

Data: 2026-12-01. Base: [problemas.md](problemas.md), [jornada.md](jornada.md), [benchmark.md](benchmark.md).

## Problema

Quem precisa do CRLV-e ou da CNH digital encontra termos técnicos, uma segunda chave sem explicação e ações destrutivas com o mesmo peso visual das seguras. No canal estadual alternativo, há cookies pré-marcados, banner repetido e pedido de CPF antes de qualquer orientação. O atrito começa antes do documento e se repete no canal alternativo.

## Público

- Quem precisa do CRLV-e do próprio veículo, inclusive quando o veículo foi compartilhado com a pessoa.
- Quem precisa da CNH digital fica para a segunda entrega (decisão 1).
- Idosos e pessoas com baixa fluência digital (relatório, p. 20). O relatório não testou pessoas com deficiência (p. 8).

## O que entra

- Protótipo clicável (Next.js, sem autenticação real) do caminho do documento do veículo: lista de veículos, veículo compartilhado, CRLV-e e ações.
- Tela de orientação para recuperar o acesso (P-01 a P-03), com dados fictícios e sem campos funcionais.
- Explicação do termo "chave de acesso" na tela em que ele aparece (P-10). A segunda chave em si é mantida (decisão 2).
- Ações do documento com distinção visual e confirmação antes de remover compartilhamento (P-25, P-17).
- Orientação antes do canal estadual: o que o serviço exige e onde começa, antes de pedir CPF (P-14, P-28, P-29).
- Mensagens de erro com causa e próximo passo (P-13).
- Um nome para o app em todas as telas (P-21).
- Acessibilidade básica no protótipo: contraste, tamanho de texto, alvo de toque e leitura (P-20).

## O que fica fora

- Login, senha, recuperação funcional, validação facial e validação por CEP. Limite do brief: nenhum formulário de login ou senha funciona.
- Integração com APIs de Detran, Senatran ou gov.br, e emissão real de documento.
- Cookies e busca do canal estadual (P-26, P-27): recomendação ao órgão, não entrega nossa.
- Marca, logotipo ou identidade do órgão. A identidade é própria.
- Bases dos Detrans (P-15).
- CNH digital (P-05 a P-09 e P-22): segunda entrega (decisão 1).
- Remoção da segunda chave (P-24): mantida como está (decisão 2).
- Pagamento de multas, renovação e notificações proativas (relatório, p. 19 e 23).

## Critérios de sucesso

- Em teste de usabilidade com 5 pessoas, sem ajuda, cada uma acha e abre o CRLV-e de um veículo compartilhado.
- Nenhuma ação destrutiva tem o mesmo peso visual de ação segura (P-25).
- Os 18 problemas de severidade 3 e 4 têm destino nesta página: entra, fica fora com motivo, ou vai para decisão.
- Checklist WCAG 2.2 AA aprovado em todas as telas do protótipo.
- Nenhuma tela do protótipo mostra "CDT".

## Top problemas por severidade

| id | sev | problema | destino |
| --- | --- | --- | --- |
| P-01, P-02, P-03 | 4 | Recuperação de acesso gov.br demorada, sem opções e com erro de página | Entra: tela de orientação, sem autenticação real |
| P-06 | 4 | Excesso de tentativas de CEP bloqueia a CNH digital | Segunda entrega: CNH digital (decisão 1) |
| P-08 | 4 | Reconhecimento facial falho | Fora: biometria |
| P-11 | 4 | CRLV-e depende do código do CRV físico | Entra: orientação sobre onde achar o código (decisão de produto) |
| P-12 | 4 | Emissão falha quando a base do Detran não tem os dados | Fora da nossa base; entra a mensagem com causa (P-13) |
| P-24 | 3 | Segunda chave de 4 dígitos ao abrir o documento | Mantida (decisão 2); só o termo é explicado (P-10) |
| P-25 | 3 | Remover compartilhamento com o mesmo peso do Exportar | Entra |
| P-22 | 3 | Condutor sem caminho para CNH já emitida | Segunda entrega (decisão 1) |
| P-14 | 3 | Sem download pelo site do Detran | Entra como orientação de canal (P-28) |
| P-26 | 3 | Cookies pré-marcados no canal estadual | Fora: recomendação ao órgão |

Demais severidade 3: P-05, P-07 e P-09 (CNH digital, segunda entrega); P-15 (bases, fora); P-13 e P-20 (entram).

## Decisões (2026-12-01)

1. CNH digital (P-05 a P-10, P-22): fica para a segunda entrega.
2. Segunda chave (P-24): mantida como está; a primeira entrega só explica o termo "chave de acesso" (P-10).
3. Telas de recuperação (P-01 a P-03): aceitas como orientação, com dados fictícios e sem campos funcionais. Motivo: um login gov.br que funciona seria modelo pronto para phishing, captaria CPF e senha reais sem base legal para guardá-los, e o protótipo não tem integração para validar nada; o redesign está no fluxo, no texto e nas opções, não na digitação.

## Limites do brief

Conceito não oficial. Identidade visual própria, sem marca ou logotipo do órgão. Nenhum formulário de login ou senha funcionando. O fluxo foi executado manualmente, sem automação do acesso.

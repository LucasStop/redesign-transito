# Jornada atual: recuperar acesso e baixar CRLV-e (e CNH-e)

Jornada como está hoje, em ordem. Base: execução de 2026-12-01 ([roteiro.md](roteiro.md)) e relatório oficial ([relatorio-gov.md](relatorio-gov.md)). Os ids apontam para [problemas.md](problemas.md).

- **Origem "executado":** observado nos prints de `design/screenshots/diagnostico/`.
- **Origem "relatório":** documentado no relatório oficial de 2020, não reproduzido nesta execução.

| # | Etapa | O que acontece hoje | Atrito (ids) | Origem |
| --- | --- | --- | --- | --- |
| 1 | Abrir o app | Nome novo "CNH do Brasil" no cabeçalho, mas texto interno ainda diz "aplicativo CDT". | P-21 | executado (07, 08) |
| 2 | Entrar | Com a conta já configurada, o app abre direto em "Inserir chave de acesso". A recuperação pelo gov.br não foi testada. | P-10 (termo sem explicação); P-01 a P-04 | executado (parcial); relatório |
| 3 | Tela inicial | Quatro módulos: Condutor, Veículos, Infrações, Educação. | — | executado (07) |
| 4 | Condutor | Só "Primeira Habilitação" e "Credencial de Estacionamento". Não há como incluir CNH já emitida. | P-22 | executado (08) |
| 5 | Validar a CNH-e | CEP da emissão, QR Code, reconhecimento facial e código de segurança. | P-05 a P-09 | relatório (não executado) |
| 6 | Veículos | Bloco grande com "adicionar CRLV" e mensagem de pré-requisito; o CRLV-e compartilhado aparece abaixo. | P-23 | executado (11) |
| 7 | Adicionar CRLV | Pede RENAVAM e código de segurança do CRV (não o CRLV). Exige o documento físico. | P-11 | executado (12) |
| 8 | Abrir o CRLV-e compartilhado | Antes do documento, o app pede cadastro de uma segunda chave de 4 dígitos, mesmo com o usuário já logado. | P-24 | executado (13a) |
| 9 | Detalhe do veículo | Uma única opção: "Licenciamento". | — | executado (13b) |
| 10 | Ver o CRLV-e | Documento carregou; sem erro de emissão. | P-12 e P-13 não reproduzidos | executado (13) |
| 11 | Ações do documento | Só "Exportar" e "Remover compartilhamento", com o mesmo peso visual. "Compartilhar" não aparece. | P-25; P-17 | executado (14) |
| 12 | Canal alternativo (Detran-PR): banner | Cookies de estatística e propaganda já marcados. | P-26 | executado (17a) |
| 13 | Canal alternativo: portal | O banner reaparece no subdomínio depois de rejeitar. | P-27 | executado (17b) |
| 14 | Achar o serviço | Não há atalho visível; o CRLV-e aparece só na busca. | P-28; P-14 | executado (17c) |
| 15 | Entrar no serviço | Pede CPF logo na entrada, sem mostrar requisitos antes. | P-29 | executado (17d) |
| 16 | Gerar o PDF | Não executado: a jornada da execução parou na tela de CPF. | — | não executado (18) |
| 17 | Compartilhar com terceiro | Mensagem enviada ao destinatário com frase incoerente. | P-18 | relatório (não executado) |

## Leitura

- **Entrada e tipo de documento (etapas 2 a 4):** o usuário não encontra o caminho da CNH existente e precisa entender termos técnicos.
- **Segunda chave (etapa 8):** credencial extra antes de chegar ao documento, sem explicação do motivo.
- **Ações do documento (etapa 11):** a ação destrutiva fica no mesmo nível da ação segura.
- **Canal alternativo (etapas 12 a 15):** cookies pré-marcados, banner repetido, busca obrigatória e pedido de CPF antes de qualquer orientação.

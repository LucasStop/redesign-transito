# Inventário de problemas de usabilidade

Tabela de auditoria heurística do fluxo de recuperar acesso à conta gov.br e baixar CRLV-e e CNH-e.

- **Referência de heurísticas e severidade:** [heuristicas.md](heuristicas.md).
- **Roteiro de passos e prints:** [roteiro.md](roteiro.md).
- **Resumo do relatório oficial:** [relatorio-gov.md](relatorio-gov.md).
- **Como preencher:** as linhas `P-01` a `P-20` já vêm sustentadas pelo relatório oficial (`fonte: relatório`). Ao executar o roteiro, vincule os prints correspondentes (`NN-descricao.png`) e adicione novos problemas a partir de `P-21`.

| id | passo | print | heurística de Nielsen | descrição | severidade (0-4) | evidência |
| --- | --- | --- | --- | --- | --- | --- |
| P-01 | Passos 02–05 (Acesso gov.br) | — (aguardando print) | H7 — Eficiência | Primeiro acesso sem conta ou recuperação de senha pelo gov.br torna a entrada muito demorada ou inviável. | 4 | fonte: relatório (p. 31) — "o que tornou o primeiro acesso ao aplicativo muito demorado ou inviável." |
| P-02 | Passo 04 (Opções de recuperação) | — (aguardando print) | H3 — Controle e liberdade | Opções de recuperação por SMS e e-mail não aparecem para parte dos usuários em "Esqueci minha senha". | 4 | fonte: relatório (p. 32) — "não apareciam opções de envio de sms e e-mail." |
| P-03 | Passo 05 (Validação facial gov.br) | — (aguardando print) | H9 — Recuperação de erros | Recuperação de senha por validação facial redireciona com erro e exibe "Página da Web não disponível". | 4 | fonte: relatório (p. 33) — "apareceu mensagem de “Página da Web não disponível”." |
| P-04 | Passo 02 (Entrada gov.br) | — (aguardando print) | H7 — Eficiência | Falta de alternativas integradas de login além da conta gov.br para quem já tem outra identificação digital. | 2 | fonte: relatório (p. 31) — "questionaram a possibilidade de integração de apis para viabilizar novas formas de acesso" |
| P-05 | Passo 09 (Validação CNH-e) | — (aguardando print) | H6 — Reconhecimento | Validação da CNH digital exige lembrar o CEP antigo usado na emissão do documento. | 3 | fonte: relatório (p. 35) — "alguns usuários não se recordam do CEP informado no momento da emissão" |
| P-06 | Passo 09 (Validação CNH-e) | — (aguardando print) | H9 — Recuperação de erros | Excesso de tentativas de CEP bloqueia a emissão digital e força ida presencial ao Detran para quem não tem certificado digital. | 4 | fonte: relatório (p. 36) — "Nenhuma funcionou e ele excedeu o número máximo de tentativas permitidas." |
| P-07 | Passo 09 (QR Code CNH-e) | — (aguardando print) | H1 — Status do sistema | Leitura do QR Code da CNH física demora demais e exige fechar e reabrir o app para destravar. | 3 | fonte: relatório (p. 37) — "experimentaram muita demora na leitura do QR Code da CNH em papel" |
| P-08 | Passo 09 (Validação facial CNH-e) | — (aguardando print) | H9 — Recuperação de erros | Reconhecimento facial apresenta demora e falha de identificação (com relato de não reconhecimento de pessoa oriental). | 4 | fonte: relatório (p. 38) — "uma pessoa oriental não teve o rosto reconhecido pelo aplicativo." |
| P-09 | Passo 09 (Código de segurança CNH) | — (aguardando print) | H6 — Reconhecimento | Mesmo após ler o QR Code e ver a imagem de apoio, usuários se confundem para localizar o código de segurança da CNH. | 3 | fonte: relatório (p. 39) — "alguns usuários se confundiram e precisaram de ajuda para obter o código" |
| P-10 | Passo 10 (Chave de acesso CNH) | — (aguardando print) | H2 — Mundo real | Jargões "chave de acesso" e "leitor biométrico" (sem explicação) confundem o usuário. | 2 | fonte: relatório (p. 40) — "Alguns usuários não compreenderam o termo “chave de acesso”, bem como “leitor biométrico”." |
| P-11 | Passo 12 (Formulário CRLV-e) | — (aguardando print) | H6 — Reconhecimento | Emissão do CRLV-e depende do código de segurança do CRV/DUT físico, muitas vezes inacessível ou ilegível. | 4 | fonte: relatório (p. 41) — "Muitos usuários não possuíam acesso a esse documento no momento do teste." |
| P-12 | Passo 13 (Download CRLV-e) | — (aguardando print) | H9 — Recuperação de erros | Falha na emissão do CRLV-e por ausência de dados sincronizados na base dos Detrans estaduais. | 4 | fonte: relatório (p. 15) — "dados correspondentes ainda não estarem presentes na base dos DETRANs." |
| P-13 | Passo 13 (Erro no CRLV-e) | — (aguardando print) | H9 — Recuperação de erros | Mensagem vaga "Por favor, tente mais tarde" não informa causa nem prazo quando os dados não carregam. | 3 | fonte: relatório (p. 42) — "não compreenderam a mensagem, especialmente o trecho “Por favor, tente mais tarde”." |
| P-14 | Passo 17–18 (Site do Detran) | — (aguardando print) | H3 — Controle e liberdade | Impossibilidade de baixar o documento diretamente pelo site do Detran quando o usuário busca canal alternativo. | 3 | fonte: relatório (p. 18) — "Impossibilidade de baixa do documento pelo site do DETRAN." |
| P-15 | Passo 11 (Veículos e infrações) | — (aguardando print) | H1 — Status do sistema | Bases desatualizadas mantêm veículos furtados ou transferidos no nome do usuário e multas já pagas como pendentes. | 3 | fonte: relatório (p. 15) — "carros furtados ainda constando como de propriedade do usuário" |
| P-16 | Passo 14 (Compartilhar CRLV-e) | — (aguardando print) | H2 — Mundo real | Rótulo "Apelido" ao compartilhar o CRLV-e gera dúvida em usuários que esperam informar "Nome". | 2 | fonte: relatório (p. 43) — "Ao compartilhar o CRLV, muitos usuários questionaram o que seria “Apelido”." |
| P-17 | Passo 14 (Exportar x Compartilhar) | — (aguardando print) | H4 — Consistência e padrões | Diferença entre as ações "exportar" e "compartilhar" não é clara e gera erro na escolha da função. | 2 | fonte: relatório (p. 27) — "As funções ‘exportar’ e ‘compartilhar’ confundem" |
| P-18 | Passo 14 (Mensagem de compartilhamento) | — (aguardando print) | H2 — Mundo real | Texto enviado a quem recebe o CRLV-e compartilhado termina com frase incoerente que contraria o direito de recusa. | 2 | fonte: relatório (p. 44) — "A última frase da mensagem não faz sentido" |
| P-19 | Passo 07 (Primeiro uso na CDT) | — (aguardando print) | H10 — Ajuda e documentação | No primeiro acesso, falta clareza sobre as funcionalidades do app e não há tutoriais internos de apoio. | 2 | fonte: relatório (p. 34) — "Alguns usuários, a princípio, não têm clareza sobre as funcionalidades disponíveis no aplicativo." |
| P-20 | Geral (Acessibilidade e inclusão) | — (aguardando print) | H7 — Eficiência | Ausência de recursos de acessibilidade (alto contraste, ampliação de fonte, voz, Libras) e barreiras para idosos e baixa fluência digital. | 3 | fonte: relatório (p. 26) — "Verificou-se que faltam recursos de acessibilidade no aplicativo." |
| P-21 | | | | | | |
| P-22 | | | | | | |
| P-23 | | | | | | |
| P-24 | | | | | | |
| P-25 | | | | | | |

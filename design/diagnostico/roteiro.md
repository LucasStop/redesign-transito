# Roteiro de auditoria — Recuperar acesso e baixar CRLV-e e CNH-e

Roteiro prático para o Lucas executar o fluxo com a própria conta e registrar evidências visuais para a auditoria heurística.

> **Nome do app:** o Carteira Digital de Trânsito (CDT) foi renomeado para **CNH do Brasil**. Algumas telas ainda trazem o texto antigo "aplicativo CDT" (ver P-21). O roteiro abaixo mantém o nome antigo, usado no texto original; os passos continuam válidos.

## Regras de execução e privacidade

- **Execução manual:** somente o Lucas executa o fluxo no próprio aparelho e navegador. Nenhuma ferramenta automatiza login, senha ou acesso à conta gov.br.
- **Privacidade obrigatória:** antes de salvar qualquer imagem em `design/screenshots/diagnostico/`, cubra CPF, nome completo, foto, número de registro da CNH, placa, RENAVAM, código de segurança do CRV, QR Code, e-mail, telefone e endereço.
- **Padrão de nomes:** salve cada print como `NN-descricao.png` dentro de `design/screenshots/diagnostico/`.
- **Conceito não oficial:** os prints servem apenas para diagnóstico interno. O redesign posterior usa identidade própria, sem marca ou logotipo do órgão.

## Tarefa principal

**Objetivo:** recuperar o acesso à conta gov.br e baixar o documento do veículo (CRLV digital) e a CNH digital.

### Bloco 1 — Recuperar acesso à conta gov.br (via app CDT)

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 01 | Abrir o app Carteira Digital de Trânsito (CDT) deslogado. | Tela inicial com botão de entrada via gov.br. | `01-inicio-cdt.png` | Nada sensível (checar barra de notificações). |
| 02 | Tocar em entrar com gov.br e informar o CPF. | Tela de identificação por CPF no redirecionamento gov.br. | `02-login-cpf-govbr.png` | CPF digitado. |
| 03 | Na tela de senha, acionar "Esqueci minha senha". | Tela de senha destacando o link de recuperação. | `03-esqueci-minha-senha.png` | CPF exibido no topo. |
| 04 | Observar todas as opções de recuperação oferecidas. | Lista completa de métodos (reconhecimento facial, bancos, e-mail, SMS ou formulário). | `04-opcoes-recuperacao.png` | E-mail/telefone mascarados ou parciais, CPF. |
| 05 | Executar o método escolhido (ex.: validação facial ou código). | Tela de instrução da etapa e qualquer mensagem de erro ou demora. | `05-validacao-recuperacao.png` | Rosto, código OTP, e-mail ou telefone. |
| 06 | Definir nova senha e concluir o retorno ao app CDT. | Tela de regras de senha e confirmação de acesso restaurado. | `06-nova-senha-confirmada.png` | Nunca printar a senha visível; cobrir CPF e nome. |

### Bloco 2 — Baixar a CNH digital (CNH-e) na CDT

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 07 | Chegar à tela inicial do app CDT autenticado. | Tela principal com os módulos (Condutor/Habilitação, Veículos, Infrações, Educação). | `07-home-cdt-logado.png` | Nome do usuário, foto de perfil e CPF. |
| 08 | Entrar em "Condutor" / "Habilitação" e iniciar a inclusão da CNH digital. | Tela de escolha do método de validação (celular, certificado digital ou sem internet). | `08-iniciar-adicao-cnh.png` | Nome ou CPF se exibidos. |
| 09 | Realizar a validação solicitada (QR Code, reconhecimento facial, CEP da emissão ou código de segurança). | Tela de captura/formulário e qualquer aviso de erro ou limite de tentativas. | `09-validacao-dados-cnh.png` | QR Code, rosto, CEP, número de registro e código de segurança. |
| 10 | Cadastrar a chave de acesso (4 dígitos) e abrir a CNH digital baixada. | Tela da chave de acesso e tela final do documento com as ações disponíveis. | `10-cnh-baixada.png` | Foto, nome, CPF, RG, registro CNH, data de nascimento e QR Code. |

### Bloco 3 — Baixar o documento do veículo (CRLV-e) na CDT

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 11 | Voltar à tela inicial e abrir a seção "Veículos". | Tela da lista de veículos (ou estado vazio) com o botão de adicionar CRLV. | `11-secao-veiculos.png` | Placa e nome do proprietário, se já houver veículo. |
| 12 | Tocar em adicionar CRLV e visualizar os campos exigidos. | Formulário pedindo número do RENAVAM e código de segurança do CRV (antigo DUT). | `12-formulario-renavam-crv.png` | RENAVAM e código de segurança do CRV. |
| 13 | Confirmar a emissão e aguardar o download do CRLV-e. | Tela do CRLV-e carregado ou mensagem de erro caso a base não responda. | `13-crlv-baixado.png` | Placa, chassi, RENAVAM, CPF/CNPJ, nome e QR Code. |
| 14 | Abrir as opções de exportar PDF e compartilhar o CRLV-e. | Menu/tela comparando "Exportar" e "Compartilhar" (incluindo o campo "Apelido", se exibido). | `14-exportar-compartilhar-crlv.png` | Dados do veículo e dados do destinatário. |

## Caminhos alternativos

Registre estes caminhos caso o fluxo principal trave ou para comparar atrito entre canais oficiais.

### Alternativa A — Recuperação e consulta pelo site gov.br (navegador)

Útil quando o redirecionamento dentro do app CDT falha ou exibe erro de página indisponível.

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 15 | Acessar a página de acesso gov.br pelo navegador e iniciar "Esqueci minha senha". | Fluxo web de recuperação e diferenças em relação ao app. | `15-site-govbr-recuperacao.png` | CPF, e-mail, telefone e códigos. |
| 16 | Após autenticar, localizar os serviços de trânsito (Portal de Serviços da Senatran). | Tela de navegação entre conta gov.br e serviços de trânsito/documentos. | `16-site-govbr-servicos-transito.png` | Nome, CPF e dados do veículo. |

### Alternativa B — Emissão do CRLV-e pelo Detran estadual do Paraná (Detran-PR)

Pré-requisito oficial do Detran-PR: IPVA, licenciamento anual e eventuais multas precisam estar quitados (a liberação costuma levar de 1 a 3 dias úteis após a baixa do pagamento).

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 17 | Acessar [detran.pr.gov.br](https://www.detran.pr.gov.br) e buscar "Emitir CRLV-e". | Página inicial e caminho de navegação até o serviço de emissão do CRLV-e. | `17-detran-pr-encontrar-crlv.png` | Nada sensível (verificar abas e favoritos). |
| 18 | Autenticar na plataforma estadual (Detran InteliGente / Portal PIÁ) e gerar o PDF do CRLV-e. | Tela de login estadual, formulário do veículo e botão de download do PDF. | `18-detran-pr-emitir-crlv.png` | CPF, nome, placa, RENAVAM e dados do PDF gerado. |

### Alternativa C — Acesso recorrente na CDT (sem recuperação de senha)

Útil como linha de base para medir quanto atrito vem da recuperação de conta versus o uso comum do app.

| Passo | Ação do Lucas | O que printar | Arquivo sugerido | Cobrir antes de salvar |
| --- | --- | --- | --- | --- |
| 19 | Reabrir a CDT já logado usando biometria ou chave de acesso e abrir CNH-e e CRLV-e. | Tela de desbloqueio e tempo/quantidade de toques até visualizar o documento. | `19-cdt-acesso-recorrente.png` | Dados pessoais nos documentos exibidos. |

## Checklist após capturar os prints

1. Conferir se todos os arquivos em `design/screenshots/diagnostico/` estão com dados pessoais cobertos.
2. Conferir a numeração sequencial `NN-descricao.png`.
3. Registrar cada problema encontrado em [problemas.md](problemas.md), preenchendo passo, print, heurística de Nielsen, severidade e evidência.

## Execução 2026-12-01

Execução manual no iPhone pessoal (app CNH do Brasil) e no site do Detran-PR pelo navegador. Prints salvos em `design/screenshots/diagnostico/` com dados pessoais cobertos.

### Rodou

- **Passo 07:** tela inicial autenticada, com os quatro módulos. O app já estava configurado (ver "Não rodou").
- **Passo 08:** tela Condutor. Só há "Primeira Habilitação" e "Credencial de Estacionamento"; não há caminho para incluir CNH já emitida (P-22).
- **Passo 11:** lista de veículos com o CRLV-e compartilhado abaixo do bloco "adicionar CRLV" (P-23).
- **Passo 12:** formulário com RENAVAM e código de segurança do CRV (P-11).
- **Passo 13:** ao abrir o CRLV-e compartilhado, o app exigiu cadastrar uma segunda chave de 4 dígitos (13a, P-24). Depois, detalhe do veículo (13b) e CRLV-e aberto (13). A emissão não falhou.
- **Passo 14:** o menu do CRLV-e tem só "Exportar" e "Remover compartilhamento" (P-25). A ação "Compartilhar" não aparece, então o compartilhamento não foi feito.
- **Passos 17a a 17d (Alternativa B):** banner de cookies com dois campos pré-marcados (P-26); o banner reaparece no subdomínio (P-27); o CRLV-e só aparece na busca (P-28); o serviço pede CPF logo na entrada (P-29).

### Não rodou

- **Bloco 1 (passos 01 a 06):** o app já estava configurado e abriu direto em "Inserir chave de acesso". Não houve recuperação de acesso gov.br. P-01 a P-04 não foram verificados.
- **Passos 09 e 10:** o responsável ainda não tem CNH, então a validação e a chave da CNH-e não se aplicam. P-05 a P-10 não foram verificados nesta execução.
- **Passo 18:** a jornada no Detran-PR parou na tela de CPF (17d). Não houve geração de PDF.
- **Alternativa A (passos 15 e 16) e Alternativa C (passo 19):** não constam nesta execução; pendentes.

### Não reproduzido

- **P-12 e P-13:** a emissão do CRLV-e funcionou e não apareceu mensagem de erro. O resultado não confirma nem descarta o relatório oficial.
- **P-15, P-16, P-17 e P-19:** o passo foi executado (ou em parte), mas o problema não apareceu. Detalhes na coluna `print` de [problemas.md](problemas.md).

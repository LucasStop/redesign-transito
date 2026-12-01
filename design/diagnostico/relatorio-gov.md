# Resumo do relatório oficial de UX (CDT e CRLV-e)

Resumo das dores documentadas no relatório oficial de experiência do usuário da Carteira Digital de Trânsito (CDT) e do CRLV-e.

## Ficha da fonte

- **Documento:** *Pesquisa UX — Carteira Digital de Trânsito: Pesquisa com usuários e teste de usabilidade* (PDF p. 1).
- **Órgão:** Departamento de Experiência do Usuário de Serviços Públicos, Secretaria de Governo Digital, Ministério da Economia (PDF p. 1 e p. 53).
- **Data:** julho de 2020; campo realizado entre 06 e 17/07/2020 (PDF p. 1 e p. 9).
- **Link oficial:** [6-jornada-do-usuario-relatorio_cdt-crlv_final.pdf](https://www.gov.br/transportes/pt-br/assuntos/transformacao-digital/arquivos/experiencia-do-usuario/6-jornada-do-usuario-relatorio_cdt-crlv_final.pdf)
- **Metodologia:** análise heurística do app com foco no CRLV-e, testes remotos de usabilidade e entrevistas remotas (PDF p. 7–8).
- **Amostra:** 21 entrevistados de 9 UFs (incluindo 3 do Paraná); 13 já usavam a CDT e 8 usaram pela primeira vez; 15 de 21 compartilham veículos com familiares (PDF p. 9–10).
- **Limitações declaradas:** sem pesquisa presencial (pandemia), sem teste de uso após a emissão, sem avaliação de sites de Detrans específicos e sem teste de acessibilidade com pessoas com deficiência (PDF p. 8).
- **Nota sobre páginas:** todas as referências abaixo correspondem à numeração de páginas do PDF (1 a 53).

## Dores apontadas no relatório

### 1. Acesso, conta gov.br e recuperação de senha

- **Primeiro acesso lento ou inviável (p. 6, 14, 18, 31):** quem não tinha cadastro no gov.br ou esqueceu a senha enfrentou alto atrito na entrada.
  > "o que tornou o primeiro acesso ao aplicativo muito demorado ou inviável." (p. 31)
- **Falta de SMS e e-mail na recuperação de senha (p. 32):** parte dos usuários não viu as opções de envio de código por SMS ou e-mail ao clicar em "Esqueci minha senha".
  > "não apareciam opções de envio de sms e e-mail." (p. 32)
- **Erro na recuperação por validação facial (p. 33):** redirecionamento incorreto durante a recuperação facial gerou página indisponível.
  > "apareceu mensagem de “Página da Web não disponível”." (p. 33)
- **Ausência de alternativas de login além do gov.br (p. 31):** usuários com outras identificações digitais questionaram a falta de integração para acesso alternativo.
  > "questionaram a possibilidade de integração de apis para viabilizar novas formas de acesso" (p. 31)

### 2. Emissão e validação da CNH digital (CNH-e)

- **Exigência de lembrar o CEP antigo da emissão (p. 35):** quem mudou de endereço não se recorda do CEP cadastrado quando a CNH foi emitida.
  > "alguns usuários não se recordam do CEP informado no momento da emissão" (p. 35)
- **Bloqueio por tentativas de CEP e envio presencial ao Detran (p. 36):** ao testar CEPs e estourar o limite, o usuário sem certificado digital foi encaminhado ao atendimento presencial.
  > "Nenhuma funcionou e ele excedeu o número máximo de tentativas permitidas." (p. 36)
- **Lentidão na leitura do QR Code da CNH física (p. 37):** usuários enfrentaram demora excessiva e precisaram fechar e reabrir o aplicativo.
  > "experimentaram muita demora na leitura do QR Code da CNH em papel" (p. 37)
- **Demora e falha no reconhecimento facial, com relato de viés (p. 38):** todos os 8 usuários de primeira vez escolheram validação facial; houve relatos de demora e falha no reconhecimento de uma pessoa oriental.
  > "uma pessoa oriental não teve o rosto reconhecido pelo aplicativo." (p. 38)
- **Dificuldade para achar o código de segurança da CNH (p. 39):** mesmo com imagem de apoio e após ler o QR Code, usuários se confundiram e pediram ajuda.
  > "alguns usuários se confundiram e precisaram de ajuda para obter o código" (p. 39)
- **Termos técnicos incompreendidos (p. 40):** usuários não entenderam "chave de acesso" nem "leitor biométrico", que não tinha link explicativo.
  > "Alguns usuários não compreenderam o termo “chave de acesso”, bem como “leitor biométrico”." (p. 40)

### 3. Emissão, compartilhamento do CRLV-e e integração com Detrans

- **Dependência do código de segurança do CRV/DUT (p. 41):** muitos usuários não tinham o documento em mãos no teste; em um caso, o código impresso estava ilegível.
  > "Muitos usuários não possuíam acesso a esse documento no momento do teste." (p. 41)
- **Falha de emissão por ausência de dados nos Detrans (p. 15):** a emissão do CRLV-e falhou quando a base estadual ainda não tinha os dados do veículo.
  > "dados correspondentes ainda não estarem presentes na base dos DETRANs." (p. 15)
- **Mensagem de erro vaga ao baixar o CRLV-e (p. 42):** o aviso "Por favor, tente mais tarde" não explica causa nem prazo e gera dúvida.
  > "não compreenderam a mensagem, especialmente o trecho “Por favor, tente mais tarde”." (p. 42)
- **Impossibilidade de baixar o documento no site do Detran (p. 18):** usuários relataram não conseguir obter o documento diretamente pelo portal do Detran.
  > "Impossibilidade de baixa do documento pelo site do DETRAN." (p. 18)
- **Bases desatualizadas e inconsistentes (p. 15, 19, 21):** multas pagas continuam pendentes e veículos transferidos ou furtados ainda aparecem no nome do usuário.
  > "carros furtados ainda constando como de propriedade do usuário" (p. 15)
- **Rótulo "Apelido" confuso ao compartilhar o CRLV-e (p. 43):** usuários questionaram o significado do campo quando esperavam "Nome".
  > "Ao compartilhar o CRLV, muitos usuários questionaram o que seria “Apelido”." (p. 43)
- **Mensagem incoerente para quem recebe o CRLV-e compartilhado (p. 44):** o texto final contraria o direito de recusa do destinatário.
  > "A última frase da mensagem não faz sentido" (p. 44)
- **Confusão entre "exportar" e "compartilhar" (p. 27):** usuários não distinguem claramente a diferença prática entre as duas ações.
  > "As funções ‘exportar’ e ‘compartilhar’ confundem" (p. 27)
- **Dúvida sobre veículos de pessoa jurídica (p. 27):** falta clareza sobre incluir ou não o documento de carro da empresa no perfil pessoal.
  > "Consigo incluir o documento do carro da empresa no meu perfil?" (p. 27)

### 4. Validade, aceitação, interface, acessibilidade e suporte

- **Recusa e insegurança na aceitação dos documentos digitais (p. 6, 12, 16, 18, 45):** relatos de recusa por bancos, comércio, hospitais e até agentes da PRF.
  > "documentos não foram aceitos, inclusive por agentes da Polícia Rodoviária Federal." (p. 6)
- **Link de autenticidade do QR Code pouco direto (p. 45):** não fica claro se é para o titular ou terceiros, e a página do Serpro não informa de forma direta.
  > "o link direciona para um site do Serpro que não traz informações diretas" (p. 45)
- **Falta de clareza inicial e ausência de tutoriais (p. 20, 34):** no primeiro acesso, usuários não percebem de imediato o que o app oferece.
  > "Alguns usuários, a princípio, não têm clareza sobre as funcionalidades disponíveis no aplicativo." (p. 34)
- **Linguagem pouco amigável em partes do fluxo (p. 19):** trechos do aplicativo dificultam o entendimento rápido.
  > "Linguagem, em alguns casos, ainda não parece ser a mais amigável." (p. 19)
- **Barreiras para públicos com menor fluência digital (p. 20):** entrevistados previram dificuldade para idosos, estrangeiros e pessoas menos familiarizadas com tecnologia.
  > "apontaram idosos, estrangeiros e pessoas com menor fluência digital" (p. 20)
- **Ausência de recursos de acessibilidade (p. 6, 26):** faltam alto contraste, ampliação de fonte, comando de voz e VLibras/Libras.
  > "Verificou-se que faltam recursos de acessibilidade no aplicativo." (p. 26)
- **Menu "Configurações" quase vazio (p. 46):** apresenta apenas a biometria, sem gestão de conta ou dados pessoais.
  > "“Configurações” contém apenas uma opção" (p. 46)
- **Tela "Sobre a CDT" apenas técnica (p. 47):** exibe imagem e dados técnicos, sem explicar propósito nem benefícios ao cidadão.
  > "Funcionalidade apresenta apenas imagem e dados técnicos do aplicativo." (p. 47)
- **Sem canal interno para avaliar o aplicativo (p. 48):** não existe opção de avaliação no menu lateral nem ao sair da conta.
  > "O aplicativo não possui seção destinada à sua avaliação pelo usuário." (p. 48)
- **Etapas presenciais ainda exigidas e falta de serviços integrados (p. 6, 19, 21–23):** pagamentos, recursos de multa, renovação e atualização cadastral ainda dependem de outros canais ou presença física.
  > "Etapas presenciais ainda requeridas, que já poderiam estar integradas." (p. 19)
- **Falta de notificações proativas (p. 6, 23, 25):** o app não avisa previamente sobre vencimento de CNH/CRLV nem sobre novas multas.
  > "Notificação de vencimento de CNH/CRLV e de multas." (p. 23)
- **Seção "Educação" subutilizada e infrações restritas (p. 21–22):** faltam conteúdos úteis de legislação e o acesso a pontuação/infrações fica restrito a quem já possui CNH digital.
  > "A seção “Educação” foi considerada subutilizada" (p. 21)

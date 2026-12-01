# Benchmark — Serviços digitais de identidade e documentos

Três referências de identidade digital, recuperação de acesso e emissão ou guarda de documentos, usadas como base comparativa para o redesign conceitual.

## 1. Singpass (Singapura)

- **Tipo:** identidade digital governamental e carteira de documentos (inclui Digital Driving Licence).
- **Link oficial:** [Singpass App](https://www.singpass.gov.sg/home/ui/singpass-app)
- **O que faz melhor:**
  - Reúne identidade e carteira de motorista digital no mesmo aplicativo, na seção "My Cards", sem exigir outro app separado para o documento de trânsito.
  - Protege os dados na tela inicial: exibe visão resumida e exige biometria (digital, rosto ou senha) apenas ao tocar para ver detalhes completos.
  - Mostra informações úteis em tempo real junto ao documento, como situação da habilitação e pontos de infração acumulados.
  - Usa elemento visual animado (brasão holográfico) para impedir fraude por print de tela sem complicar a leitura pelo usuário.

## 2. GOV.UK One Login e GOV.UK Wallet (Reino Unido)

- **Tipo:** acesso unificado a serviços públicos, design system governamental e carteira digital de credenciais.
- **Links oficiais:** [GOV.UK One Login](https://www.gov.uk/using-your-gov-uk-one-login), [GOV.UK Wallet](https://www.gov.uk/wallet) e [GOV.UK Design System — Question pages](https://design-system.service.gov.uk/patterns/question-pages/)
- **O que faz melhor:**
  - Aplica o padrão "uma tarefa por tela" (one thing per page), reduzindo carga cognitiva e facilitando o uso em leitores de tela e celulares.
  - Centraliza e-mail, senha e segundo fator em um único ponto de entrada para múltiplos serviços públicos, com linguagem direta e sem siglas internas.
  - Permite comprovar identidade pelo app comparando o rosto com um documento físico com foto (passaporte ou carteira de motorista) em etapas claras.
  - Armazena credenciais oficiais na carteira digital com atualização automática no app e compartilhamento seletivo de dados, reduzindo etapas manuais de envio e espera.

## 3. Nubank (Brasil)

- **Tipo:** banco digital brasileiro (referência local para recuperação de acesso e linguagem em português).
- **Link oficial:** [Nubank — Central de Ajuda](https://nubank.com.br/perguntas/)
- **O que faz melhor:**
  - Permite iniciar a recuperação de senha logo após informar o CPF, dentro do próprio aplicativo, sem redirecionar o usuário para outro site ou portal.
  - Guia o reconhecimento facial com instruções curtas na tela e oferece "Ajuda por voz" para orientar distância, posição e iluminação.
  - Adota português simples e direto, evitando jargão técnico nas mensagens de orientação e erro.
  - Apresenta saída explícita quando a câmera falha ou o reconhecimento facial é recusado, encaminhando para atendimento humano 24h por telefone sem deixar o usuário sem alternativa.

## Síntese para o redesign

| Ponto de atrito típico | Referência que resolve melhor | Princípio para trazer ao redesign |
| --- | --- | --- |
| Múltiplos portais e apps desconectados | Singpass | Acesso e documentos no mesmo fluxo coeso |
| Telas densas, siglas e decisões empilhadas | GOV.UK One Login / Design System | Uma pergunta ou ação por tela, texto simples |
| Falha no reconhecimento facial e recuperação bloqueada | Nubank | Biometria guiada com feedback imediato e rota de saída clara |

# Como funciona o código da Ponte

Visão geral para quem quer entender o app sem ler o código (que fica num repositório privado). Os nomes entre crases são classes e pastas reais do projeto; as pastas ficam em `app/src/main/java/br/ponte/celular/`.

## A ideia em uma frase

**A IA só planeja; o celular só executa o que a Ponte validou e o dono aprovou.**

Um **plano** é uma lista curta de passos de um catálogo fechado («abrir app», «tocar», «rolar», «digitar», «tirar print»…). A IA nunca recebe controle do aparelho: ela escreve um plano, a Ponte confere cada passo, o dono aprova (quando o nível pede) e o executor local faz.

## O caminho de um pedido

1. **Entrada.** Chega por uma destas portas: o conector MCP (ChatGPT, Claude), a REST, a skill da Alexa, o chat do app ou a voz (conversa e palavra de ativação). Todas viram um plano no mesmo formato (`Plan`).
2. **Validação (`policy/PolicyEngine`).** Cada passo é conferido: a ação existe no catálogo? o alvo é válido? há senha, pagamento, banco, e-mail, configurações do Android? o app está bloqueado? Qualquer violação recusa o **plano inteiro**, com o motivo em texto.
3. **Decisão (`policy/AccessLevel`, `policy/AccessPolicy`, `policy/ApprovalWindow`).** Uma decisão só, a mesma para o chat, a voz e o servidor MCP (`AccessPolicy`). Até o *Automático total*, passo de risco (enviar, apagar, publicar, confirmar, Enter, baixar arquivo, copiar texto) **nunca** roda sozinho. No *Modo Independente* (acima do Automático total, ligado com o desbloqueio do dono e encerrado junto com a sessão) rodam sozinhos os gestos, copiar, confirmações locais, o Enter fora dos apps de mensagens e os downloads dos sites que o dono autorizou; enviar, publicar e apagar continuam com o dono, e na hora do toque o serviço confere o rótulo real do elemento (`RunGuard`). O resto depende do nível: *Perguntar sempre*, *Automático nos apps liberados*, *Automático total* ou *Modo Independente*, e da janela de aprovação que o dono abriu. Pedido que vem de uma voz sem prova de quem falou (palavra de ativação) **sempre** pede o Aprovar.
4. **Aprovação.** O dono aprova por popup, notificação ou dentro da Ponte. O pedido pertence ao **celular**, não à conexão: se o dono demora, a IA recebe «continua aguardando» e volta depois pela ferramenta `resultado` (`mcp/RequestBook`).
5. **Execução (`automation/PlanRunner`).** Roda os passos um a um pelo serviço de acessibilidade, com pausa por tipo de passo, confirmação de que o Android concluiu o gesto e travas (app bloqueado, painel de notificações aberto, app fora da lista liberada). Plano de até 20 passos e 120 s; o dono pode parar a qualquer hora.
6. **Resultado.** Texto, números dos elementos, leituras e avisos («a tela NÃO mudou depois do toque») voltam para a IA para ela planejar o próximo trecho.

## Mapa das pastas

| Pasta | O que tem |
|---|---|
| `policy/` | **Regras de segurança, a parte mais importante.** `PolicyEngine` (valida o plano), `Plan` (o catálogo fechado de ações), `AccessLevel` (níveis e o que roda sozinho), `ApprovalWindow`, `SensitiveApps` (bancos, senhas…), `UserBlocklist` (apps que o dono bloqueou), `AppMatcher` (acha o app pelo nome), `PointTarget` (gestos por coordenada), `ScreenCaptureConsent` (a permissão do print). |
| `accessibility/` | `PonteAccessibilityService`: o único jeito de tocar, rolar, digitar e ler a tela de outros apps. Também tira o print e monta a árvore numerada da tela. |
| `automation/` | `PlanRunner` (o executor), leitura da tela (`ScreenOutline`, `ScreenText`), OCR do print (`OcrEngine`, ML Kit, dentro do celular), mapa de cores, ritmo de cada passo, a voz (`Speaker`, `EdgeVoice`), notificações da sessão e o tile de pausa. |
| `mcp/` | **O conector.** `McpServer` escuta só em `127.0.0.1`; o túnel o expõe. `McpProtocol` (MCP), `McpTools` (as ferramentas), `McpGateway` (transforma a chamada em plano e cuida da aprovação), `OAuth` (login do conector), `RestApi`, `AiGuide` (o guia que a IA lê). |
| `tunnel/` | O túnel da Cloudflare dentro do app (`TunnelService`), com endereço aleatório ou fixo no domínio do dono. O token do túnel fica cifrado no Keystore. |
| `alexa/` | Receptor da skill: confere a **assinatura da Amazon**, o horário e o ID da skill do dono antes de aceitar qualquer pedido; só entram comandos simples. |
| `ai/` | Chat com a IA: `OpenRouterClient`, `KeyVault` (chave da IA no Keystore), `ChatGptPrompt` (as regras que a IA recebe), `ChatReply` (separa o texto do plano) e `AiProvider` (OpenRouter ou app do ChatGPT). |
| `voice/` | A **conversa por voz mãos livres**: `VoiceConversation` (a ordem ouvir → pensar → falar → ouvir), `SpokenText` (limpa o texto para falar), `StopPhrases` («tchau»). Lógica pura, sem Android. |
| `wake/` | A **palavra de ativação**: `WakePhrase` (a frase), `WakeRouter` (qual IA a frase chamou: OpenRouter ou o app do ChatGPT), `ListenService` (a escuta em segundo plano, só dentro do aparelho; abre o ChatGPT pelo serviço de acessibilidade e dita no campo dele até a palavra de finalização), `EndPhrase` (a palavra de finalização, a mesma para as duas IAs), `VoiceBrain` (a conversa sem tela aberta). |
| `files/` | PDF, salvar, baixar com política de endereço, compartilhar e área de transferência. |
| `update/` | Atualização pelo app: lê a Release mais nova, baixa, confere tamanho, SHA-256 e assinatura e abre o instalador. |
| `security/` | Login e senha da Ponte (PBKDF2, com espera entre tentativas). |
| `alert/` | O aviso do pedido (vibração e som que o dono escolhe). |
| `presentation/` | A interface (Jetpack Compose): Início, Chat, Guia, Teste, Histórico, Alexa e Ajustes, mais os tutoriais. `MainActivity` liga tudo. |
| `simulator/` | O simulador de testes (cenário fictício). |

## Por que é seguro (as peças que seguram)

- **Catálogo fechado.** Não existe «executar comando» nem «rodar script»: só as ações de `Plan`. Uma ação nova exige código novo e teste novo.
- **Regras em um lugar só.** O `PolicyEngine` é o único portão; o conector, a Alexa, o chat e a voz passam por ele.
- **O serviço de acessibilidade só obedece ao executor**, que só roda plano validado.
- **A trava dos passos de risco é fixa**: não depende de nível nem de janela.
- **Segredos.** A chave da IA e o token do túnel ficam no Android Keystore; nada secreto vai para o log. O log guarda só números (tamanho, contagem), nunca texto de tela nem fala.
- **Privacidade da voz.** A palavra de ativação usa só o reconhecimento de dentro do aparelho; a fala é conferida e descartada.

## Atualização e publicação

1. O dono cria uma **tag `vX.Y.Z`** no repositório privado.
2. O **GitHub Actions** compila o túnel, roda os testes, gera o APK e **confere que a assinatura é a esperada** (se não for, nada é publicado).
3. Publica a **Release** neste repositório, com as notas da versão, e atualiza este README.
4. O app do celular lê a Release mais nova, confere e instala.

## Testes e build

- Mais de mil testes automáticos (JUnit) cobrem as regras, o conector, a Alexa, a voz e os textos; rodam a cada publicação.
- Android 11 ou mais (API 30), Kotlin e Jetpack Compose. Variantes: `debug` (a de entrega, com a tela protegida) e `inspect` (só emulador, para conferir o visual).

## Onde mexer para…

- **Uma ação nova do celular:** `policy/Plan.kt` (a ação), `policy/PolicyEngine.kt` (a validação), `automation/PlanRunner.kt` (a execução), `mcp/McpTools.kt` e `mcp/AiGuide.kt` (a ferramenta e o texto para a IA) e os testes.
- **Uma regra de segurança:** `policy/`, sempre com um teste que prove a trava.
- **Um tutorial:** `presentation/TutorialCatalog.kt`.

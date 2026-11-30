# Ponte do Celular

Um app Android que deixa uma IA (o ChatGPT, o Claude, a Alexa ou a própria IA do app) **operar o seu celular com a sua aprovação**: abrir apps, ler e tocar na tela, digitar, rolar, tirar print, criar PDF e falar com você. A IA **propõe**, a Ponte **confere cada passo**, **você aprova** e só então o celular age.

> O código-fonte fica num repositório privado. Este repositório publica os **APKs** (em [Releases](https://github.com/UPraggy/PonteDoCelular-versoes/releases)) e a **documentação**.

> **Versão mais nova: v0.26.0** (30/11/2026) · [Baixar o APK](https://github.com/UPraggy/PonteDoCelular-versoes/releases/download/v0.26.0/PonteDoCelular-v0.26.0-debug.apk) · [Notas desta versão](https://github.com/UPraggy/PonteDoCelular-versoes/releases/tag/v0.26.0)
>
> SHA-256 do APK: `93aa9fc94b5534293884f18b11e616446febc0f8c7d6b87284fe819459136884`

## Novidades desta versão

**0.26.0 — Uma palavra de ativação para cada IA**

**Novo**
- **Duas frases de ativação** (Ajustes > Voz): a primeira chama a IA da sua chave (**OpenRouter**), que responde falando; a segunda (por exemplo «ei chat») **abre o app do ChatGPT** com o seu pedido já no campo. Deixe a segunda vazia para usar só a primeira. As duas frases não podem começar iguais.
- **«Mandar só o pedido ao ChatGPT»** (ligado por padrão): o ChatGPT que usa o conector da Ponte recebe só o que você falou e age no celular. Desligado, vai junto o texto de regras de planejamento (para quem copia o plano de volta na Ponte).
- Se a Ponte não puder abrir o app sozinha (o Android só deixa o serviço de acessibilidade abrir telas do segundo plano), ela deixa uma notificação «Abrir o ChatGPT» para você tocar.
- O reconhecedor de voz às vezes escreve «ei ponte» como «Ei Point»: a Ponte agora aceita esse jeito (e só ele; «ponto» e «monte» continuam não acordando nada).
- Guia: o tutorial «Chamar a Ponte pela voz» ganhou o passo «Escolha a IA pela voz».

**Diagnóstico**
- A Ponte passou a registrar no log o **número do erro** do reconhecimento de voz (nunca o que foi dito), para achar por que uma conversa por voz parou depois de duas falas.

**Testado num Galaxy S23:** com a IA do chat em «ChatGPT (app)», a Ponte abriu o app do ChatGPT numa conversa nova com o pedido já no campo, sem enviar nada.
**Ainda não provado:** dizer a frase do ChatGPT em voz alta no S23 (depende do reconhecimento sem internet em português) e a abertura do app vindo da palavra de ativação com a tela de outro app na frente.

O histórico completo está em [CHANGELOG.md](CHANGELOG.md).

## Instalar e atualizar

1. Baixe o APK da versão mais nova em [Releases](https://github.com/UPraggy/PonteDoCelular-versoes/releases) e abra no celular. O Android pede para permitir a instalação de fontes desconhecidas para o navegador ou o gerenciador de arquivos.
2. Depois de instalado, **a atualização é pelo próprio app**: Ajustes > Atualização > Verificar agora > Baixar e instalar. O app lê a versão mais nova deste repositório, baixa o APK, confere o **tamanho, o SHA-256 e a assinatura** e só então abre o instalador do Android (que sempre pede a sua confirmação).
3. Os APKs são de **depuração**, assinados com a chave do dono. O Android só instala uma atualização assinada com a **mesma chave** do app que já está no celular. Impressão digital (SHA-256) do certificado: `14339e12ec1017bcdb6106b1bc8db5f548226625dbb7288da14a716f6cf519be`.

Precisa de Android 11 ou mais (API 30). O APK tem cerca de 90 MB (o reconhecimento de texto da tela e o túnel vão dentro).

## O que existe

### Conectar uma IA

| Jeito | Como funciona |
|---|---|
| **ChatGPT** | A Ponte é um conector MCP: o ChatGPT chama as ferramentas dela (`ver_tela`, `tocar`, `digitar`, `print`…). O celular fica acessível por um túnel da Cloudflare **embutido no app** (sem computador). |
| **Claude** | O mesmo conector serve o Claude (site, apps e Claude Code). |
| **REST** | `/rest/tools` e `/rest/call`, para scripts e outras IAs, com o mesmo login e as mesmas regras. |
| **Alexa** | Uma skill de comandos simples (abrir app, voltar, rolar, volume). Por voz **não** entram ler tela, digitar, enviar nem apagar. |
| **Chat do próprio app** | A aba Chat conversa com a IA da sua chave (**OpenRouter**, inclusive modelos da OpenAI) ou entrega o pedido ao **app do ChatGPT** por Compartilhar. Um seletor no alto troca entre os dois. |

### O que a Ponte faz no celular

- **Ver a tela:** `ver_tela` lista os elementos tocáveis com um **número** cada; `ler_tela` devolve o texto em ordem de leitura; `print` devolve o **texto lido na imagem (OCR dentro do celular)** com a posição de cada trecho, com mapa de cores e recorte para apps sem elementos (editores de vídeo, jogos, mapas).
- **Agir:** abrir app pelo nome, tocar por número ou texto, digitar, Enter, rolar, deslizar, toque longo, gestos por ponto (tocar, arrastar, pinça, traçar, vários toques), teclas do sistema (voltar, início, recentes, notificações), volume e esperar.
- **Arquivos:** criar PDF, salvar texto, baixar um arquivo, listar, compartilhar e copiar texto.
- **Planos:** até 20 passos numa chamada só (uma aprovação), com limite de 120 s.

### Falar com a Ponte

- **Conversar por voz** (botão do fone no chat): a Ponte ouve, entrega à IA, **fala a resposta** (voz Andrew ou a voz do Android) e volta a ouvir. Para por «tchau», pelo botão Parar, por silêncio ou em 30 minutos.
- **Palavra de ativação** (opcional, desligada por padrão): você escolhe a frase («ei ponte») e a Ponte ouve em segundo plano, **só dentro do celular**. Todo pedido que chega assim pede o seu Aprovar. Dá para ter **uma frase para cada IA**: a primeira conversa com a IA da sua chave (OpenRouter), a segunda («ei chat») abre o app do ChatGPT com o seu pedido.
- **Atalhos sem gastar bateria:** botão «Falar com a Ponte» nas Configurações rápidas, atalho do ícone e a Bixby da Samsung.

### Segurança e limites

- **A IA só planeja.** Cada passo passa por um **Policy Engine** local (catálogo fechado de ações) antes de qualquer coisa.
- **Níveis de acesso:** *Perguntar sempre* (padrão), *Automático nos apps liberados* e *Automático total* (que vence sozinho e volta a perguntar). Existe ainda a **janela de aprovação** (5, 15 ou 30 minutos) para os apps que você escolher.
- **Enviar, apagar, publicar, confirmar e a tecla Enter pedem o seu Aprovar SEMPRE**, em qualquer nível. O mesmo vale para baixar arquivo e copiar texto.
- **Bloqueios:** bancos, carteiras, e-mail, autenticadores, gerenciadores de senha e as configurações do Android nunca são tocados. Você ainda pode **bloquear qualquer app**. O painel de notificações e a tela de bloqueio nunca são lidos.
- **Captura de tela é uma permissão sua**, desligada por padrão.
- **Login do conector** (OAuth, com login e senha seus), chave da IA guardada no Keystore do Android, tela da Ponte protegida contra captura e desbloqueio por biometria ou PIN.
- **Pausa e encerrar** a qualquer momento: botão na notificação, atalho do ícone e tile.

### Conforto

- **Túnel embutido** (cloudflared), com endereço aleatório ou **endereço fixo** no seu domínio da Cloudflare.
- **Tutoriais dentro do app** (aba Guia): Cloudflare e ChatGPT com prints, Claude e REST, Alexa em 13 passos, níveis de acesso, atualização, voz e Bixby.
- **Aviso de pedido** com vibração e som que você personaliza.

## Como funciona, em uma figura

```
IA (ChatGPT, Claude, Alexa, chat do app)
        │  plano: «abrir o Spotify», «tocar no número 12»…
        ▼
Conector (servidor local 127.0.0.1, exposto pelo túnel)      ← login OAuth
        ▼
Policy Engine ── recusa o que está fora do catálogo ou dos limites
        ▼
Nível de acesso / janela de aprovação ── pede o SEU «Aprovar» (sempre, nos passos de risco)
        ▼
Executor (PlanRunner) ──► Serviço de acessibilidade do Android ──► toca, rola, digita, lê
        ▼
Resultado (texto, número do pedido) volta para a IA
```

A explicação do código, pacote por pacote, está em **[COMO-FUNCIONA.md](COMO-FUNCIONA.md)**.

## O que a Ponte não faz

- **iPhone:** não existe versão. O iOS não deixa um app tocar na tela de outro app. Uma «Ponte Assistente» (chat e voz) seria possível; está descrita no código privado.
- **Ler ou digitar em apps de banco, senhas e e-mail**, mexer nas configurações do Android, instalar ou desinstalar apps.
- **Rodar sozinha** o que é de risco: enviar, apagar, publicar e confirmar.
- **Garantia de funcionar em todo celular:** foi testada em um Samsung Galaxy S23 e em emulador. Cada nota de versão diz o que ainda não foi provado.

## Versões

Todas as versões e seus APKs: [Releases](https://github.com/UPraggy/PonteDoCelular-versoes/releases).

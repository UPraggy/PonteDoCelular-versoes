# Ponte do Celular

Um app Android que deixa uma IA (o ChatGPT, o Claude, a Alexa ou a própria IA do app) **operar o seu celular com a sua aprovação**: abrir apps, ler e tocar na tela, digitar, rolar, tirar print, criar PDF e falar com você. A IA **propõe**, a Ponte **confere cada passo**, **você aprova** e só então o celular age.

> O código-fonte fica num repositório privado. Este repositório publica os **APKs** (em [Releases](https://github.com/UPraggy/PonteDoCelular-versoes/releases)) e a **documentação**.

> **Versão mais nova: v0.29.0** (30/11/2026) · [Baixar o APK](https://github.com/UPraggy/PonteDoCelular-versoes/releases/download/v0.29.0/PonteDoCelular-v0.29.0-debug.apk) · [Notas desta versão](https://github.com/UPraggy/PonteDoCelular-versoes/releases/tag/v0.29.0)
>
> SHA-256 do APK: `473fb6ec794b411661a0aa24cc0fd7dea12e96a4a90570d6514f37d7c8dc2104`

## Novidades desta versão

**0.29.0 — A IA sabe o modo, a liberdade e o que fazer numa barreira**

**Novo**
- **O `status` do conector diz o modo em palavras** (campo «modo»): o nível de acesso, o prazo (por exemplo «sem prazo»), o que roda sozinho, o que espera o seu Aprovar e o que nunca acontece, a partir do que você escolheu na Ponte (Enter livre, gestos livres, captura de tela, «Sempre perguntar», apps bloqueados). Vale para o ChatGPT, o Claude e qualquer IA pela REST.
- **Quando um pedido fica esperando você, a resposta diz por quê** (por exemplo «passo 3: tecla Enter, o Enter livre está desligado» ou «abre o WhatsApp, que está em Sempre perguntar»), para a IA não repetir o pedido e procurar outro caminho.
- **Campo «se_travar»:** a lista das ferramentas de visão (`ver_tela`, `ler_tela`, `print` com cores e recorte) e de toque (por número, texto e coordenada), para a IA tentar outro caminho antes de desistir. As instruções do conector mandam começar pelo `status`.

**Para a IA ver isso:** no ChatGPT, use «Atualizar» nas ferramentas do conector.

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

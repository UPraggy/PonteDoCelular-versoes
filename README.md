# Ponte do Celular

Um app Android que deixa uma IA (o ChatGPT, o Claude, a Alexa ou a própria IA do app) **operar o seu celular com a sua aprovação**: abrir apps, ler e tocar na tela, digitar, rolar, tirar print, criar PDF e falar com você. A IA **propõe**, a Ponte **confere cada passo**, **você aprova** e só então o celular age.

> O código-fonte fica num repositório privado. Este repositório publica os **APKs** (em [Releases](https://github.com/UPraggy/PonteDoCelular-versoes/releases)) e a **documentação**.

> **Versão mais nova: v0.31.0** (12/12/2026) · [Baixar o APK](https://github.com/UPraggy/PonteDoCelular-versoes/releases/download/v0.31.0/PonteDoCelular-v0.31.0-debug.apk) · [Notas desta versão](https://github.com/UPraggy/PonteDoCelular-versoes/releases/tag/v0.31.0)
>
> SHA-256 do APK: `80c71ec84d71d306bd3d0f5aed864914bdaa37f3d6c5ea86b50940859ab3d9f7`

## Novidades desta versão

**0.31.0 — Modo Independente, gerenciador de apps e digitação que fica no Google Keep**

**Novo**
- **Modo Independente**, um nível acima do Automático total: o agente faz sozinho as operações comuns, sem pedir a cada uma: navegar e mexer nos apps, copiar e colar, criar e salvar notas, documentos e compromissos, os arquivos da Ponte, gestos e sequências de ações, tocar em «Confirmar», «OK» e «Salvar» de operações no próprio celular e baixar arquivos dos sites que você autorizar. Ligar pede o seu desbloqueio uma vez; ele fica ligado até você trocar o nível ou encerrar a sessão (não vence por tempo).
- **Continuam com você no Modo Independente:** enviar, apagar e publicar; a tecla Enter em apps de mensagens (a menos que você ligue o «Enter livre»); baixar de sites fora da sua lista; e tudo nos apps em «Sempre perguntar». Nunca: bancos, carteiras, senhas, e-mail, Configurações, os apps que você bloqueou e a própria Ponte. O agente não troca o nível, não desbloqueia apps e não desliga travas.
- **Fontes autorizadas de download** (Ajustes > Acesso): a lista de sites de onde o Modo Independente baixa sem perguntar. Começa vazia; acrescentar um site pede o seu desbloqueio.
- **Cartão «Nível de acesso» na tela Início:** o modo em vigor sempre à vista, o seletor dos cinco níveis, o estado da sessão, quantos apps estão bloqueados, o atalho «Gerenciar apps» e o botão **«Parar o agente agora»** (para o que roda, cancela os pedidos e pausa a Ponte até você tocar em «Retomar o agente»).
- **Gerenciador de apps:** todos os apps do celular com o ícone e o nome originais, o pacote, o estado e um interruptor para permitir ou bloquear; pesquisa, ordem alfabética, filtros Todos / Permitidos / Bloqueados e toque longo (ou «Selecionar») para bloquear ou permitir vários de uma vez. Os do Modo Banco e a tela inicial aparecem travados. Permitir de novo pede o seu desbloqueio (uma vez por lote).

**Corrigido**
- **Texto que sumia no Google Keep:** a Ponte dizia «digitei», mas ao fechar a nota o texto desaparecia, porque o Keep só grava o que chega pelo teclado. Agora, no Android 13 ou mais novo, a Ponte digita pelo teclado da acessibilidade (o app recebe como digitação), e só diz que deu certo depois de conferir o texto no campo. Se um jeito não pegar, ela tenta a troca direta do texto e, por último, colar.
- **Título apagado no Keep:** antes de digitar, a Ponte esvaziava o campo por um instante para saber se o texto era só a dica; no Keep isso apagava o título de verdade. Pelo teclado da acessibilidade ela lê o texto real e escreve no fim, sem apagar nada.
- **Enter que não criava o próximo item:** no Keep o Enter só quebrava a linha dentro do item (ou do título). Agora ele age como o do teclado: usa a ação do campo («Próximo», «Concluído»…) e, quando o campo não tem ação, aperta a tecla Enter de verdade, que cria o próximo item da lista.
- **«Dentro da própria Ponte» com outro app na frente:** em alguns celulares (MIUI) o aviso de troca de app não chegava depois de iniciar a sessão, e todo pedido era recusado como se a Ponte estivesse na frente. Agora vale a janela ativa de verdade nesse caso.
- **O app e o conector decidem igual:** a decisão «roda sozinho ou espera o Aprovar» agora é uma só para o chat, a voz e o servidor MCP (antes, no chat os «gestos livres» não contavam).

**Para a IA ver isso:** no ChatGPT, use «Atualizar» nas ferramentas do conector. O `status` traz `modo.independente` e `fontes_de_download_autorizadas`.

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
- **Níveis de acesso:** *Perguntar sempre* (padrão), *Automático nos apps liberados*, *Automático total* (que vence sozinho e volta a perguntar) e *Modo Independente* (o agente faz sozinho as operações comuns até você trocar o nível ou encerrar a sessão; enviar, apagar e publicar continuam com você). O seletor fica na tela Início, junto do «Gerenciar apps» e do «Parar o agente agora». Existe ainda a **janela de aprovação** (5, 15 ou 30 minutos) para os apps que você escolher.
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

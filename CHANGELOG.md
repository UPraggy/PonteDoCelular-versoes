# Histórico de versões da Ponte do Celular

Cada versão tem uma seção `## X.Y.Z — data — título`. **A seção da versão mais nova vem primeiro e é a que aparece como «Novidades» no README do repositório de APKs** (o fluxo de publicação lê este arquivo: ver `tools/release/gerar_readme_versoes.py`). Escreva sempre a seção da versão ANTES de criar a tag.

Texto para quem usa a Ponte, sem segredo e sem dado pessoal. O que foi testado e o que ainda não foi fica dito em cada versão.

## 0.35.1 — 15/12/2026 — O conector explica o toque do dono e o conector dormindo

**Para a IA (conector do ChatGPT ou outra)**
- **Toque do dono:** as instruções do conector e o `guia` agora dizem que, enquanto um plano roda, em qualquer nível (inclusive no Modo Independente), um toque do dono na tela para o agente e pausa a Ponte. Quando isso acontece, a IA não trata como falha, não repete o plano, diz o que já fez e o que faltou, e espera você tocar em «Retomar».
- **Conector dormindo:** a IA sabe que, com a economia de bateria, o conector dorme depois de 15 minutos sem pedidos. Se uma chamada não chegar, ela pede para você dizer a palavra de ativação, abrir a Ponte ou tocar na notificação «Conector dormindo».
- **`status` com campos novos:** `como_o_dono_para`, `ultima_parada` (por exemplo «Você tocou na tela: agente parado.») e `economia_do_tunel` (ligada, minutos até dormir e como acorda). A dica do `status` também muda quando a pausa veio do seu toque.

**Para a IA ver isso:** no ChatGPT, use «Atualizar» nas ferramentas do conector.

## 0.35.0 — 15/12/2026 — Tocou na tela, o agente para

**Novo**
- **Um toque seu na tela para o agente:** enquanto ele está mexendo no celular (um plano rodando, em qualquer nível, inclusive o Modo Independente), basta encostar o dedo em qualquer lugar da tela. A Ponte para o plano, cancela os pedidos do conector que esperavam e pausa até você tocar em «Retomar», igual ao botão «Parar o agente agora». Um toque curto de vibração e um aviso confirmam.
  - Os gestos do próprio agente não contam: a Ponte sabe quando ele está tocando e ignora esses toques (e o instante logo depois deles).
  - O seu toque em «Aprovar» no aviso de aprovação não para nada.
  - Fora de um plano rodando, você usa o celular normalmente: o toque só vale enquanto o agente age.
  - Como funciona: uma janela invisível de 1 pixel da própria Ponte, que só existe durante o plano, recebe do Android o aviso de que a tela foi tocada (sem saber onde nem em qual app) e não bloqueia o seu toque.

**Testado:** testes automáticos da regra que separa o toque do dono dos gestos do agente. **Ainda não testado no celular:** nenhum celular estava no cabo; teste no S23 pedindo ao agente uma tarefa longa e tocando na tela no meio.

## 0.34.0 — 14/12/2026 — Chamado mais certeiro, ensinar a palavra de ativação e túnel que dorme para poupar bateria

**Novo**
- **Ensinar o chamado:** quando o reconhecedor do celular escreve o seu chamado errado (visto no S23: «Oi Ponte» virou «applet»), abra Ajustes > Voz, ligue «Mostrar o que a espera ouviu», diga o chamado e toque em «Era o meu chamado» na linha certa. A Ponte aprende que este celular escreve assim. Vale só no começo da fala e palavra por palavra, então «o applet travou» não acorda. «Esquecer o que ensinei» apaga a lista.
- **Economia de bateria do conector** (ligada por padrão, logo abaixo de «Ligar o túnel do celular»): o túnel é o que mais gasta, porque segura o celular acordado. Agora ele dorme depois de 15 minutos sem nenhum pedido pelo conector e acorda quando você diz a palavra de ativação, abre a Ponte ou toca na notificação «Conector dormindo». Só a escuta da palavra de ativação fica ligada. Enquanto dorme, o ChatGPT não alcança o celular. Só vale no domínio fixo: no túnel rápido o endereço mudaria a cada religada. Nunca dorme com um plano rodando.

**Melhorado**
- **Reconhecimento da palavra de ativação mais preciso:** a Ponte pede ao reconhecedor do Android até 5 palpites da mesma fala e acorda se qualquer um deles for o chamado (antes valia só o primeiro, e um «applet» no primeiro lugar escondia um «oi ponte» no segundo). No Android 13 ou mais novo ela também passa ao reconhecedor as frases que espera ouvir («ei ponte», «oi ponte», «ponte»…), o que puxa o resultado para elas.

**Testado:** testes automáticos do chamado ensinado, dos palpites, das frases passadas ao reconhecedor e de quando o túnel dorme. **Ainda não testado no celular:** nenhum celular estava no cabo; o teste no S23 fica com você.

## 0.33.0 — 14/12/2026 — Modelo da IA que saiu do ar e aviso claro do «Ei Ponte»

**Novo**
- **Modelo da IA que não responde mais (erro 404):** o OpenRouter tira modelos da lista com frequência, principalmente os gratuitos. Agora a Ponte confere a lista na hora e diz o que houve: o modelo saiu, está sem servidor ou foi bloqueado pela configuração de privacidade da sua conta.
  - **No chat**, aparece um aviso com um modelo parecido («Usar …») e o botão «Escolher outro modelo». Ao trocar, a Ponte repete a sua última mensagem.
  - **Na voz** («Ei Ponte» ou a conversa mãos livres), ninguém está olhando a tela, então a Ponte troca sozinha pelo modelo parecido, avisa em voz alta («troquei para …») e responde. Quando não dá para trocar sozinha, ela fala isso e deixa uma notificação que abre direto a escolha de modelo.
  - **Seu dinheiro:** um modelo gratuito só é trocado por outro gratuito. Um pago só por outro pago de preço conhecido, até US$ 10 por 1 milhão de tokens de saída, de preferência do mesmo fornecedor. O roteador automático (preço variável) nunca é escolhido sozinho.
- **As mensagens de erro da IA trazem a frase do próprio OpenRouter** (por exemplo, qual modelo não tem servidor), sem a sua chave.

**Corrigido**
- **Aviso fraco do «Ei Ponte»:** eram dois toques de vibração curtos e um bipe no volume de notificação. No modo vibrar ou silencioso o bipe não saía, e em alguns celulares (como o S23) a vibração comum era descartada. Agora são dois toques mais longos, que o Android não corta, e um bipe que sai no volume de mídia quando o celular está no vibrar ou no silencioso.
- **A voz dizia só «não consegui falar com a IA»:** agora ela diz o motivo em uma frase (sem internet, limite de uso, chave recusada…).

**Testado:** testes automáticos da troca de modelo, da regra de dinheiro e do volume do bipe. **Ainda não testado no celular:** nenhum celular estava no cabo nesta versão; o teste no S23 fica com você.

## 0.32.0 — 12/12/2026 — Bloquear e permitir todos de uma vez, e o gerenciador de apps em ordem

**Novo**
- **«Bloquear todos» e «Permitir todos»** no «Gerenciar apps». Valem para os apps que a lista mostra: sem pesquisa e no filtro «Todos», são todos; com pesquisa ou filtro, são «os da lista». Bloquear pede um toque de confirmação; permitir pede o seu desbloqueio uma vez para o lote. A tela inicial e o Modo Banco não mudam.
- **«Marcar todos» / «Desmarcar todos»** ao selecionar vários apps.

**Corrigido**
- **Lista de apps espremida (visto no Galaxy S23):** o botão «Selecionar» dividia a linha com os filtros, ficava estreito demais, quebrava uma letra por linha e empurrava a lista para baixo (só uns 3 apps cabiam na tela). Agora os filtros têm a linha deles, «Selecionar» fica no topo e os botões descem de linha quando não cabem.
- **Contagem de bloqueados:** o topo do gerenciador separa os que você bloqueou dos do Modo Banco (antes somava os dois, e a tela Início mostrava outro número).

## 0.31.0 — 12/12/2026 — Modo Independente, gerenciador de apps e digitação que fica no Google Keep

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

## 0.30.0 — 30/11/2026 — Ditado no ChatGPT pela voz, palavra de finalização e escuta mais firme

**Corrigido**
- **A espera podia parar sem aviso:** visto no S23, com o «Hi Bixby» da Samsung disputando o microfone, uma rodada de escuta ficava sem resposta e a espera parava. Agora cada rodada tem um vigia: sem resposta em 25 s, ela recomeça.
- **Frase dita e não reconhecida:** alguns reconhecedores entendem um pedaço («ei ponte») e no fim dizem «não entendi». A Ponte agora usa o pedaço já entendido.
- **«Ei ponte» chegando como uma palavra só:** no S23 o reconhecedor corta o «ei» do começo ou gruda tudo («Eiponte»). Agora vale o chamado sozinho sem a saudação («Ponte», «Chat») e a saudação grudada («Eiponte, abre o Spotify»). Sem a saudação, só o chamado SOZINHO acorda: «Ponte Preta ganhou» não acorda.
- **Conversa que caía logo depois do chamado:** o reconhecedor novo caía na hora (erro 11) porque o anterior ainda estava fechando, e isso contava como silêncio do dono. Agora a Ponte espera um segundo e tenta a mesma rodada de novo sem contar.
- **«Reconhecedor ocupado» desligava a escuta:** quando outro app usa o microfone (ou o reconhecedor anterior ainda está fechando), a espera agora só aguarda mais um pouco e tenta de novo, sem desistir.

**Melhorado**
- **Parar a Ponte para também o microfone:** «Parar tudo agora», o Parar da notificação da Ponte e o Parar da notificação «A Ponte está ouvindo» desligam a escuta, o ditado e a conversa por voz. Ela NÃO volta sozinha ao abrir o app nem depois de reiniciar: volta quando você iniciar a Ponte de novo ou tocar em «Religar a escuta» (Ajustes > Voz).
- **Só chamou?** A Ponte responde «Pode falar.» em voz antes de abrir o microfone, além da vibração, para você saber que foi ouvido.

**Novo**
- **Ditado no ChatGPT pela voz:** «ei chat» abre o app do ChatGPT e a Ponte vai DIGITANDO no campo dele o que você falar, até você dizer a **palavra de finalização** (padrão «terminei», muda em Ajustes > Voz). Nada é enviado: você confere e toca em enviar. Se ficar uns 30 s em silêncio, ela também para.
- **Palavra de finalização também na conversa com o OpenRouter:** a Ponte junta o que você fala, mesmo com pausas, e manda para a IA quando ouve «terminei» no fim (ou depois de uns segundos de silêncio). Dá para desligar em «Na conversa com a IA, esperar a palavra de finalização».
- **«Mostrar o que a espera ouviu (diagnóstico)»** em Ajustes > Voz: desligado por padrão; ligado, mostra na tela as últimas falas que a escuta entendeu, para você ver como o celular escreve a sua frase e ajustar. Fica só na memória, nunca vai para o log nem para a internet.

## 0.29.1 — 30/11/2026 — Atualização que não trava no limite do GitHub

**Corrigido**
- **«Sem conexão com o GitHub» ao procurar atualização:** a API do GitHub aceita só 60 consultas por hora para cada rede sem login, e o celular dividia esse saldo com o computador da mesma rede. Quando o limite acaba, a Ponte agora usa a página de versões (que não tem esse limite) e confere a assinatura do APK antes de instalar; se nem ela responder, o aviso diz que é o limite do GitHub, não falta de internet.

## 0.29.0 — 30/11/2026 — A IA sabe o modo, a liberdade e o que fazer numa barreira

**Novo**
- **O `status` do conector diz o modo em palavras** (campo «modo»): o nível de acesso, o prazo (por exemplo «sem prazo»), o que roda sozinho, o que espera o seu Aprovar e o que nunca acontece, a partir do que você escolheu na Ponte (Enter livre, gestos livres, captura de tela, «Sempre perguntar», apps bloqueados). Vale para o ChatGPT, o Claude e qualquer IA pela REST.
- **Quando um pedido fica esperando você, a resposta diz por quê** (por exemplo «passo 3: tecla Enter, o Enter livre está desligado» ou «abre o WhatsApp, que está em Sempre perguntar»), para a IA não repetir o pedido e procurar outro caminho.
- **Campo «se_travar»:** a lista das ferramentas de visão (`ver_tela`, `ler_tela`, `print` com cores e recorte) e de toque (por número, texto e coordenada), para a IA tentar outro caminho antes de desistir. As instruções do conector mandam começar pelo `status`.

**Para a IA ver isso:** no ChatGPT, use «Atualizar» nas ferramentas do conector.

## 0.28.0 — 30/11/2026 — Conversa por voz que não cai, aviso por vibração e voz rápida

**Corrigido**
- **A conversa por voz desligava sozinha** («A voz não conseguiu continuar»): no Galaxy S23, cada vez que ninguém falava, o reconhecimento mandava dois avisos seguidos (não ouvi e servidor desconectado) do mesmo pedaço de escuta. A Ponte tratava o segundo como falha e, depois de quatro, desligava. Agora o aviso atrasado é ignorado e o silêncio conta só como silêncio.
- **A palavra de ativação parava depois de atualizar a Ponte** e não voltava. Agora ela religa sozinha quando você abre a Ponte e, depois de uma atualização ou de reiniciar o celular, aparece a notificação «Toque para ligar».

**Novo**
- **Vibração de aviso:** dois toques curtos quando a Ponte ouve a palavra de ativação e um toque quando ela começa a ouvir você (o som do «blip» também saiu do volume de mídia, que costuma estar baixo).
- **Voz rápida na conversa por voz** (Ajustes > Voz, ligada por padrão): a Ponte responde com a voz do Android, que começa na hora. A voz Andrew levava de 8 a 13 segundos para cada resposta.

**Medido no S23 (log, sem o conteúdo das falas):** a voz Andrew entregou o áudio em 8,7 s e 13,1 s; o reconhecimento mandava os avisos 7 e 11 juntos a cada silêncio.

## 0.27.0 — 30/11/2026 — Automático que fica, Enter livre e «Sempre perguntar»

**Novo**
- **Automático total sem prazo:** nova opção em Ajustes > Acesso > Tempo do Automático total. Ele não volta mais sozinho para «Perguntar sempre»: fica ligado até você trocar o nível, **mesmo depois de atualizar a Ponte ou reiniciar o celular**. Escolher pede o seu desbloqueio.
- **Enter livre no automático** (Ajustes > Acesso, desligado por padrão, ligar pede o seu desbloqueio): nos níveis automáticos a tecla Enter roda sozinha (pesquisar, ir, quebrar linha e também enviar num chat). Tocar em Enviar, apagar, publicar e confirmar continua pedindo o seu Aprovar, sempre.
- **«Sempre perguntar (mesmo no automático)»:** marque apps em que a Ponte pode ir, mas nunca sozinha. Um toque em **«Mensagens e redes sociais»** marca de uma vez WhatsApp, Telegram, Instagram, Facebook, Messenger, X, TikTok, mensagens SMS e outros que estiverem instalados; **«Escolher apps»** abre uma lista com busca para marcar vários de uma vez. Um plano que abre um desses apps, ou que agiria com um deles na frente, pede o seu Aprovar; uma execução automática que der com um deles na frente para. Com o Enter livre ligado, é aqui que ele continua pedindo.

**Segurança**
- Os bloqueios fixos continuam (bancos, senhas, e-mail, Configurações do Android, apps bloqueados). A lista «Sempre perguntar» é diferente da de bloqueados: nos bloqueados a Ponte nem entra.

**Ainda não provado num aparelho:** o Enter livre e a lista «Sempre perguntar» só passaram nos testes automáticos.

## 0.26.0 — 30/11/2026 — Uma palavra de ativação para cada IA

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

## 0.25.0 — 30/11/2026 — Palavra de ativação e atalhos de voz sem abrir o app

**Novo**
- **Palavra de ativação** (Ajustes > Voz): você escolhe a frase (padrão «ei ponte») e a Ponte passa a ouvir em segundo plano. Se uma fala **começa** com a frase, a conversa por voz começa; se o pedido vier junto («ei ponte, abre o Spotify»), ele já vai com a frase.
- **Ouve só dentro do celular.** Na espera, a Ponte usa apenas o reconhecimento de voz do próprio aparelho (Android 13 ou mais, com o pacote de português): nada do que se fala sem querer vai para a internet, e cada fala é conferida e descartada. Sem esse reconhecimento a espera nem começa e a tela explica o que falta.
- **Por padrão ouve só com a tela acesa** (gasta pouca bateria); há um interruptor para ouvir também com a tela apagada.
- **Atalhos que não gastam bateria:** botão **«Falar com a Ponte»** nas Configurações rápidas, atalho ao segurar o ícone, e o interruptor **«Ao abrir a Ponte, já conversar por voz»** (para a Bixby ou o botão lateral só precisarem abrir o app).
- **Guia:** novo tutorial «Chamar a Ponte pela voz (Samsung)», com a Bixby (Hi Bixby) e a frase de ativação própria da Samsung nos modelos que a têm.
- Depois de reiniciar o celular a palavra de ativação desliga (o Android só deixa o microfone ligar com um toque seu): a Ponte deixa uma notificação «Toque para ligar».

**Segurança**
- Quem está perto do celular também pode dizer a frase. Por isso **todo pedido que chega por voz de ativação pede o seu Aprovar no celular**, em qualquer nível de acesso e mesmo dentro da janela de aprovação.
- A notificação «A Ponte está ouvindo» fica sempre à vista, com o botão Parar.

**Ainda não provado:** nada disso foi testado num aparelho Samsung de verdade (só nos testes automáticos e no emulador). O ponto mais incerto é o reconhecimento sem internet existir e funcionar em português no seu modelo.

## 0.24.0 — 30/11/2026 — Seletor de IA, tutorial da Alexa com imagens e guia do iPhone

- **Seletor de IA no alto do chat:** «OpenRouter» (a Ponte responde sozinha, com a sua chave, e tem a conversa por voz) ou «ChatGPT (app)» (abre o app do ChatGPT com o pedido pronto; o app não tem API, então o envio e o «Copiar» são seus).
- **Tutorial da Alexa com imagens:** os 13 passos agora têm figura e instruções numeradas que batem com os números verdes. Os passos 1 e 8 usam prints reais da Ponte; os do console da Amazon e da Echo são **ilustrações** (a tela real pode ter pequenas diferenças).
- **Guia do iPhone** (`docs/IPHONE.md` no código): o iOS não deixa um app tocar na tela de outro app, então só uma «Ponte Assistente» (chat, voz e OpenRouter) é possível lá.

## 0.23.0 — 30/11/2026 — Conversa por voz mãos livres e captura de tela com permissão

- **Conversar por voz:** botão do fone no chat. A Ponte ouve, entrega à IA, **fala a resposta** e volta a ouvir, sem você tocar em nada. Para por «tchau», pelo botão Parar, por silêncio ou em 30 minutos. Nada é aprovado por voz.
- **Captura de tela virou uma permissão** (Início ou Ajustes > Permissões): vem **desligada**, liga com o seu desbloqueio e desliga na hora. Desligada, nenhum print acontece, nem aprovado. Depois de atualizar, é preciso ligar uma vez para o `print` voltar.

## 0.22.3 — 29/11/2026 — A IA tem mais iniciativa

- O guia e as instruções do conector ensinam a IA a **não repetir o mesmo toque** quando a tela não muda: ver o que está por cima, rolar, esperar, usar o print.
- O resultado de um toque avisa «a tela NÃO mudou depois do toque».
- A IA aprende a juntar todos os passos numa chamada só (uma aprovação), sem relaxar a trava de enviar, apagar, publicar, confirmar e Enter.
- A mensagem «a Ponte está executando outro plano» passou a dizer que não é recusa.

## 0.22.2 — 28/11/2026 — Tutorial da Alexa reescrito

- Passo a passo da Alexa em 13 passos, modelo da skill com frase fixa por comando e quadro «Pronto para a Alexa?».

## 0.22.1 — 28/11/2026 — Repositório público de versões

- Este repositório de APKs foi criado e vem preenchido no app. O fluxo «tag → APK assinado → Release» roda no GitHub.

## 0.22.0 — 28/11/2026 — Claude, REST e atualização pelo app

- O conector também serve o **Claude** (site, apps e Claude Code) e há uma **API REST** simples para scripts.
- A Ponte **baixa e instala a atualização** (confere tamanho, SHA-256 e assinatura antes de abrir o instalador do Android).
- Aba Guia com vídeo explicativo, vários tutoriais e o guia de controles para a IA.

## 0.21.0 — 27/11/2026 — Alexa

- Receptor da **Alexa** (skill de comandos simples), aba Tutorial com o prompt inicial e ícone do túnel no domínio fixo.

## 0.20.0 — 27/11/2026 — Apps bloqueados e atualização pelo repositório

- **Apps bloqueados pelo dono**, «Automático total» mais livre, atualização pelo repositório de versões e a aba Alexa.

## 0.19.0 — 27/11/2026 — Gestos confirmados e mais rápido

- Confirmação do gesto pelo Android, `espera_depois_ms` e tempo por passo no resultado. Reúne as versões 0.17.0 a 0.18.1.

## 0.18.x — 26 e 27/11/2026 — Apps sem elementos, arquivos e PDF

- Ver e mexer em **editores de vídeo, jogos e mapas** (gestos por ponto, print com mapa de cores e recorte), planos de até 20 passos.
- **Arquivos e PDF:** criar PDF, salvar, baixar, listar, compartilhar e copiar texto. Enviar e baixar sempre pedem o seu Aprovar.
- **Aviso do pedido** com vibração e som que você personaliza.
- **Janela de aprovação** de 5, 15 ou 30 minutos e «gestos livres» opcionais.

## 0.17.0 — 26/11/2026 — Popup de aprovação e login do conector

- Popup de aprovação por cima de qualquer app e **login do conector por OAuth** (login e senha seus, guardados com PBKDF2).

## 0.16.0 — 26/11/2026 — Print lido por OCR

- O `print` devolve o **texto da imagem** (OCR dentro do celular) com a posição de cada trecho: a IA não recebe a imagem, recebe o texto e as coordenadas.

## 0.15.x — 26/11/2026 — Tutoriais com print e endereço fixo

- Tutoriais com print dentro do app (Cloudflare e ChatGPT), ícone novo, login e senha na primeira entrada e **endereço fixo** opcional com domínio próprio.

## 0.13.0 e 0.14.0 — 25 e 26/11/2026 — Ações básicas do celular

- Deslizar, toque longo, digitar, teclas do sistema, esperar, volume, print e **toque por número** (cada elemento da tela ganha um número). Enviar, apagar, publicar e confirmar sempre pedem o Aprovar, em qualquer nível.

## 0.9.0 a 0.12.x — 25/11/2026 — Conector e túnel dentro do app

- Conector **MCP** (o ChatGPT usa a Ponte como ferramenta), **túnel embutido** (sem computador e sem Termux), leitura do texto da tela e sessão sem prazo, com atalhos no ícone.

## 0.4.0 a 0.8.0 — 24/11/2026 — Chat, voz e níveis de acesso

- Chat com a IA (OpenRouter), voz no chat, **níveis de acesso**, ponte com o app do ChatGPT, ação «falar» e o primeiro servidor do conector.

## 0.1.0 a 0.3.x — 23 e 24/11/2026 — Protótipo

- Simulador, design adaptativo e a primeira versão das regras de segurança (Policy Engine).

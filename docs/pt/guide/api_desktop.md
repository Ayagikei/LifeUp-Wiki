<h1 align="center" padding="100">Cliente Desktop de API (rede local) 🖥</h1>

Gerencie as tarefas, o diário e os itens da loja do celular no Windows, Linux ou macOS. O aplicativo se conecta ao LifeUp Cloud pela rede local.

**Não é um app independente.** Ele lê seus dados offline do LifeUp a partir do celular por meio de acesso à API.

## Prévia do LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **A versão 2.0 está em desenvolvimento e ainda não foi lançada.** O temporizador de foco funciona offline no computador. Para sincronizar e ler dados, é preciso se conectar ao celular pareado. Nas versões anteriores, faça alterações como remover a condição de término de uma tarefa recorrente pelo celular.

Em **Configurações → Idioma**, use o idioma do sistema ou escolha entre 14 idiomas. Reinicie o aplicativo para aplicar a alteração.

Deslize para o lado e clique nas imagens para ampliá-las. Os exemplos estão em inglês.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Imagem anterior';--next:'Próxima imagem'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Veja suas listas, tarefas, prazos e recompensas na tela inicial.">
    <figcaption>Veja suas listas, tarefas, prazos e recompensas na tela inicial.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Confira os efeitos antes de usar seu vale para jogar no Steam.">
    <figcaption>Confira os efeitos antes de usar seu vale para jogar no Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Combine o Steam com uma contagem regressiva de 30 minutos.">
    <figcaption>Combine o Steam com uma contagem regressiva de 30 minutos.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Abra os detalhes de uma reflexão para copiá-la ou compartilhá-la como cartão.">
    <figcaption>Abra os detalhes de uma reflexão para copiá-la ou compartilhá-la como cartão.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Se a conexão automática falhar, informe o IP do serviço exibido no LifeUp Cloud.">
    <figcaption>Se a conexão automática falhar, informe o IP do serviço exibido no LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Abrir o Steam com um vale :id=desktop_effects

Na **Loja**, crie ou edite um vale do Steam e abra a aba **Efeitos no computador**. Adicione a ação de abrir um aplicativo, selecione a instalação do Steam neste computador e adicione uma contagem regressiva de `30` minutos. Use as setas para mudar a ordem. **Testar** executa a ação de verdade, então o Steam abre neste computador, mas o vale não é gasto. Depois **salve** o item inteiro e compre um se precisar. Se você só quer abrir o Steam no computador, deixe o efeito de URL no celular sem configurar.

1. No **Inventário**, selecione **Usar** no vale. Isso abre apenas uma janela de confirmação, sem gastar o vale; os efeitos no computador aparecem somente para leitura.
2. Confira a quantidade e os efeitos e clique em **Usar**. Assim que o celular confirmar o uso, o Steam abre no computador e a contagem regressiva começa. Quando o tempo acabar, você ouve um som e vê um lembrete. O jogo continua aberto.

Só comprar não ativa os efeitos. Eles são executados uma vez por uso confirmado neste computador, mesmo que você use vários vales de uma só vez. Usar o vale no celular ou em outro computador não ativa nada aqui. Os efeitos do celular continuam funcionando, então evite abrir a mesma URL duas vezes.

Atualize o LifeUp e o LifeUp Cloud para que `item.profile_guard` vincule as configurações locais ao perfil e ao item corretos. As funções básicas continuam disponíveis nas versões anteriores. A contagem regressiva é independente do Pomodoro do celular. Mantenha o LifeUp Desktop aberto até o fim.

Um vale de estudo pode abrir um aplicativo local, uma página HTTP(S), um arquivo, uma pasta ou uma nota do Obsidian por um link de aplicativo compatível. Você também pode exibir uma mensagem personalizada, executar um atalho do macOS ou enviar uma solicitação HTTP POST a um webhook no endereço de loopback local.

### Depois de concluir uma tarefa :id=desktop_activity

Confira os níveis dos atributos ou explore a loja para comprar itens. Em **Reflexões**, veja as fotos em tamanho original ou exporte os registros em Markdown. Em **Configurações**, conheça as funções do computador, incluindo uma ação explícita que abre o repositório público para personalização assistida por IA conforme a [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE); nenhuma credencial ou dado do usuário é enviado. As estatísticas mostram a taxa de conclusão de tarefas e o tempo de foco no período selecionado, além de gráficos opcionais de atividade quando compatíveis: barras rotuladas de ganho/perda de EXP com o líquido, e um gráfico de rosca das origens de itens com legenda textual para ganhos e quantidades de consumo separadas. Os dias acumulados não mudam com o filtro de datas. Se os dados não carregarem, confira se os dois dispositivos estão na mesma rede Wi-Fi e se o serviço do LifeUp Cloud está ativo.

<br/>

## Download

Todos os pacotes desktop são publicados em [GitHub Releases do LifeUp Desktop](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Antes de usar o desktop, certifique-se de que o LifeUp Cloud seja v2.0.0 ou superior.<br/>
> Se você usa o build do GitHub Releases, atualize o LifeUp Cloud em `Configurações` → `Labs`.<br/>
> Se você usa o build do Google Play, pode atualizar pelo [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) ou [GitHub Releases do LifeUp SDK](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Alguns navegadores podem bloquear downloads de instaladores por política de segurança. Escolha **Manter/Permitir** (a redação varia por navegador) ou use outro downloader.

### Plataformas de instalação

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> O MSI não está atualmente assinado com EV, então o Windows pode mostrar um aviso de "aplicativo não reconhecido".<br/>
> Depois de confirmar que o arquivo veio do GitHub Releases oficial, clique em **Mais informações → Executar mesmo assim**.

#### **Linux**

- Baixe em [GitHub Releases do LifeUp Desktop](https://github.com/Ayagikei/LifeUp-Desktop/releases) e use `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- Builds macOS ainda não foram totalmente testados, e alguns recursos como **Conexão automática** podem estar indisponíveis.

> [!TIP]
> **macOS Gatekeeper / assinatura**<br/>
> Builds macOS atuais não são notarizados. Você pode ver um aviso de "desenvolvedor não identificado".<br/>
> Você pode abrir o `.dmg`, mover o app para Aplicativos, depois clicar com o botão direito no app e escolher **Abrir**,<br/>
> ou ir em **Ajustes do sistema → Privacidade e segurança** e clicar em **Abrir mesmo assim**.<br/>
> Veja o [guia oficial da Apple](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) para detalhes.

<!-- tabs:end -->

Se um pacote estiver temporariamente ausente, atualize mais tarde. Os assets de release ainda podem estar sendo enviados.

<br/>

## Como usar

### Configuração inicial

#### Pré-requisitos

- Seu celular e o desktop devem estar na mesma LAN (por exemplo, mesma Wi-Fi).
- <del>Se sua rede for complexa, teste primeiro se o desktop consegue fazer ping no IP do celular.</del>
  - Novas versões do desktop suportam detecção automática de IP do celular, então isso frequentemente é desnecessário.

#### No celular

1. Atualize o LifeUp para a versão mais recente.
2. No LifeUp, abra `Configurações` → `Labs`, depois instale o **LifeUp Cloud**.
3. Abra o LifeUp Cloud e conceda as permissões necessárias:
   - Permissão de janela flutuante / desenhar sobre outros apps
   - Permissão de leitura de dados do LifeUp
4. Toque em **Iniciar serviço** no LifeUp Cloud. Ao fim da contagem regressiva, o computador emite um som e mostra um lembrete.

**Configuração adicional recomendada**

- Faça a configuração de compatibilidade tanto para o LifeUp quanto para o LifeUp Cloud, e desative a otimização de bateria para reduzir encerramentos em segundo plano.
- Se você usa MIUI (Xiaomi/Redmi), permita **Exibir UI em segundo plano** para ambos os apps.
- Mantenha o LifeUp e o LifeUp Cloud em execução.

#### No desktop

1. Instale o app desktop a partir do pacote de release.
2. Nas configurações do desktop, insira o IP do serviço mostrado no LifeUp Cloud.
   - No desktop v1.1.0+, você pode tentar **Conexão automática**.
3. Se tudo estiver configurado corretamente, você deve conseguir ver os dados do LifeUp no desktop.
   - Se falhar, revise a configuração adicional acima.

### Uso subsequente

1. Abra o LifeUp e o LifeUp Cloud no celular.
2. Toque em **Iniciar serviço** no LifeUp Cloud.
3. Inicie o cliente desktop.

<br/>

## Perguntas frequentes

<details>
<summary>Posso adicionar Tarefas pelo desktop?</summary>

Sim. O build desktop atual suporta criação básica de Tarefas.

Porém, nem todas as opções avançadas de Tarefas do App estão disponíveis no desktop ainda. Para configurações complexas, use o app mobile ou chame APIs via LifeUp Cloud.

</details>

<details>
<summary>Cliquei em "Solicitar permissão do LifeUp" no LifeUp Cloud, mas nada aconteceu / API não encontrada.</summary>

1. Se nada acontecer, você pode já ter concedido a permissão.
2. Se aparecer API não encontrada, entre no beta de membros e atualize o LifeUp para a versão beta mais recente.

</details>

<details>
<summary>Depois que o celular fica bloqueado por um tempo, o desktop não consegue mais ler dados.</summary>

Faça a configuração de compatibilidade tanto para o LifeUp quanto para o LifeUp Cloud.

</details>

<details>
<summary>Quando o LifeUp e o LifeUp Cloud estão em segundo plano, algumas APIs falham ao executar.</summary>

> Isso geralmente não afeta o uso básico do desktop, mas pode afetar chamadas de API personalizadas.

Certifique-se de que o LifeUp Cloud tenha permissão de janela flutuante/desenhar sobre outros apps.

Se você está no MIUI (Xiaomi/Redmi), também ative a permissão **Exibir UI em segundo plano** para ambos os apps.

</details>

<details>
<summary>A instalação no Windows falha com `Failed to launch JVM`.</summary>

Referência: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Isso geralmente está relacionado à configuração local de acessibilidade da JVM.

Uma solução comum é comentar estas linhas em `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Depois de editar, reinicie o app e teste novamente.

> `~` significa o diretório home do usuário.

</details>

<br/>

## Contribuição

O código-fonte do LifeUp Desktop está disponível sob a licença [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE), diferente da MIT padrão. Consulte os termos antes de modificar ou redistribuir o código. Fontes, ícones e outros recursos têm termos próprios.

Código-fonte:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)

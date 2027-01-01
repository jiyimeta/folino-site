---
layout: policy
locale: pt-BR
kind: privacy
permalink: /privacy-policy/pt-BR/
---
# Política de Privacidade do folino

Última atualização: 30 de dezembro de 2026

Esta Política de Privacidade descreve como o folino, o aplicativo de partituras fornecido pela Harmolo (doravante "nós"), trata as informações no iPhone, iPad, Mac, Android e Windows. Os demais aplicativos da Harmolo são regidos pela [Política de Privacidade da Harmolo](https://harmolo.com/privacy-policy/pt-BR/).

O folino funciona sem conta. Ler, reproduzir, editar e anotar partituras não exige login, e suas partituras permanecem no seu dispositivo a menos que você faça login ou use o Agente de IA. O que está descrito abaixo em "Conta, sincronização e grupos compartilhados" só acontece se você optar por fazer login.

## Informações que coletamos e finalidade de uso

1. **Dados de falha e diagnóstico**
   O folino coleta informações de falha e diagnóstico — como rastreamentos de pilha das falhas, um breve registro das etapas anteriores a um problema e dados padrão do dispositivo (modelo do dispositivo, versão do sistema operacional, versão do aplicativo) — por meio de um serviço de relatório de falhas (Firebase Crashlytics) para melhorar a estabilidade e corrigir problemas. O software do serviço também pode enviar sinais técnicos de diagnóstico sobre o próprio funcionamento. Você pode desativar os relatórios de falha em "Settings → Privacy" (Configurações → Privacidade). Esses dados não são vinculados à sua identidade.

   No Windows, o folino envia essas informações de falha e diagnóstico a um serviço de relatório de falhas (Sentry). Os nomes de usuário nos caminhos de arquivo são removidos no seu dispositivo das mensagens e registros incluídos, e o serviço está configurado para ocultar os que restarem antes de o relatório ser armazenado. Você pode desativar os relatórios de falha em "Settings → Privacy" (Configurações → Privacidade).

   Se você permitiu que o sistema operacional do seu dispositivo compartilhe relatórios de falha com desenvolvedores de aplicativos, a Apple ou a Microsoft também podem nos fornecer esses relatórios.

2. **Dados de uso**
   O folino coleta dados de uso, como visualizações de tela, os recursos usados e contagens de itens, por meio de um serviço de análise (Google Analytics for Firebase) para melhorar a funcionalidade. O serviço de análise também registra informações de contexto padrão — versão do aplicativo e do sistema operacional, modelo do dispositivo, idioma, início e duração da sessão — junto com um identificador da instalação do aplicativo, e deduz uma localização aproximada (em nível de cidade) a partir do endereço de rede. Nenhum nome, endereço de e-mail, identificador de conta ou conteúdo (como títulos ou arquivos) é enviado ao serviço de análise, e esses dados não são vinculados à sua identidade. Você pode desativar a análise de uso em "Settings → Privacy" (Configurações → Privacidade).

   No Windows, o folino envia esses dados de uso diretamente ao Google Analytics. Ele registra as mesmas informações de contexto padrão, exceto o modelo do dispositivo, e, em vez de uma localização aproximada a partir do seu endereço de rede, envia apenas o país da configuração de região do Windows. O mesmo tipo de identificador aleatório da instalação do aplicativo é usado, e você pode desativar a análise de uso em "Settings → Privacy" (Configurações → Privacidade).
   {: #windows-analytics}

3. **Microfone** (Mac, Windows)
   No Mac e no Windows, a barra de tom usa o microfone para mostrar em tempo real o tom da sua voz ou do seu instrumento. Esse áudio é processado exclusivamente no seu dispositivo. Ele nunca é gravado, armazenado nem transmitido a nós ou a terceiros.

4. **Conta, sincronização e grupos compartilhados** (somente se você fizer login)
   Fazer login é opcional e é o que permite sincronizar sua biblioteca entre seus dispositivos e compartilhar com um grupo. Se você fizer login, coletamos o seguinte, e esses dados são vinculados à sua conta:

   - **Informações da conta.** Você pode fazer login com a Apple, com o Google ou com um link de login enviado para o seu endereço de e-mail. Recebemos um identificador de conta, seu endereço de e-mail (com o recurso "Ocultar Meu E-mail" do "Iniciar Sessão com a Apple", um endereço de retransmissão) e, se o serviço de login fornecer um ou se você inserir um, seu nome. Quando você solicita um link de login, seu endereço de e-mail é enviado ao nosso servidor, que cria o link e envia o e-mail por meio do nosso provedor de envio de e-mails (a página em que você conecta um aplicativo de IA envia, da mesma forma, um código de 6 dígitos em vez de um link); mantemos hashes unidirecionais do endereço e do endereço de rede de onde veio a solicitação, com os horários das solicitações, apenas para limitar solicitações repetidas, e os excluímos automaticamente depois que passa um dia desde a última solicitação.
   - **Perfil.** O nome de exibição que você escolher e, se você adicionar uma, uma foto de perfil. Antes do envio, as fotos são redimensionadas e têm os metadados de localização e de câmera removidos. Seu perfil é mostrado aos membros dos grupos dos quais você participa, e outros usuários do folino que tenham feito login e conheçam seu identificador de conta podem consultá-lo.
   - **Suas partituras e anotações.** Quando a sincronização está ativada (você pode desativá-la a qualquer momento em "Settings" [Configurações]), os arquivos de partitura da sua biblioteca, os dados deles (como título, compositor, tamanho do arquivo e se estão marcados como favoritos), suas anotações, os arquivos de áudio que você anexa às partituras (com o alinhamento deles aos tempos) e um histórico das edições de notas que você faz (incluindo o dispositivo em que foram feitas) são armazenados na nuvem para que seus outros dispositivos os recebam.
   - **Melhoria do reconhecimento de partituras.** Podemos usar os arquivos de partitura sincronizados (os PDFs e a leitura que o folino faz deles) para avaliar e melhorar a precisão com que o folino lê partituras, incluindo o treinamento de modelos de aprendizado de máquina. Esse uso fica restrito ao âmbito interno da Harmolo, é tratado separadamente das informações da conta e nunca é compartilhado com terceiros. Se quiser que deixemos de fazer isso, entre em contato conosco.
   - **Grupos compartilhados.** Os grupos são somente por convite. O que você adiciona a um grupo — partituras e o áudio anexado a elas, as anotações que você marca como compartilhadas, o nome e a imagem do grupo — fica visível para os membros do grupo, junto com seu nome de exibição e sua foto de perfil. As anotações que você marca como privadas são armazenadas com o grupo, mas não são mostradas aos outros membros; o administrador do grupo tem acesso técnico a elas para que a exclusão de um grupo possa removê-las, e o folino nunca as exibe ao administrador.
   - **Atividade em partituras compartilhadas e sincronizadas.** Enquanto você tem uma partitura sincronizada ou compartilhada aberta, seus outros dispositivos e os membros desse grupo podem ver que você a está visualizando ou editando e onde está o seu cursor. Essas informações são removidas quando você fecha a partitura ou fica off-line. Enquanto você edita uma partitura sincronizada, um bloqueio de edição de curta duração contendo seu nome de exibição é mantido para que duas pessoas não editem ao mesmo tempo.
   - **Identificador do dispositivo.** Um identificador aleatório criado para cada instalação do aplicativo é armazenado com a atividade, o bloqueio de edição e o histórico de edições mencionados acima, para que seus próprios dispositivos possam ser diferenciados entre si. Ele não é usado para publicidade nem para rastreamento.
   - **Assinaturas.** Comprar o folino plus ou o folino pro é opcional e exige uma conta com login feito; o plano pertence à conta, e criar e editar partituras continua gratuito. A compra é processada pela App Store (iPhone, iPad, Mac), pelo Google Play (Android) ou pela Microsoft Store (Windows), e nunca recebemos os dados do seu cartão de pagamento nem de cobrança. Para aplicar o plano, o aplicativo envia as informações de transação assinadas da loja ao nosso servidor, que as verifica junto à loja e mantém um registro da assinatura (a loja, o produto — plano e período —, o estado da assinatura, as datas de compra e de expiração e o identificador de transação da loja) junto com um token de compra que vincula a compra à sua conta; somente o plano resultante (por exemplo, "plus") é gravado na própria conta, e o aplicativo lê apenas ele. A loja (Apple) notifica nosso servidor sobre renovações, cancelamentos e reembolsos, e nosso servidor também consulta periodicamente o estado da assinatura junto à loja para manter o registro atualizado. Esses dados são usados somente para fornecer o seu plano, não para publicidade nem rastreamento.
   - **Denúncias e feedback.** Se você denunciar um membro ou um grupo, ou enviar feedback, o seu próprio aplicativo de e-mail abre uma mensagem para nós contendo os identificadores necessários para dar andamento a ela (por exemplo, o grupo, o membro e seu identificador de conta) e a versão do aplicativo, a versão do sistema operacional e o modelo do seu dispositivo. Nada é enviado a menos que você envie esse e-mail.

   Usamos essas informações somente para fornecer esses recursos (login, sincronização, compartilhamento com seus grupos, aplicação de um plano de assinatura e tratamento de denúncias) e para a melhoria do reconhecimento de partituras descrita acima. Os dados são armazenados em nosso provedor de nuvem e não são criptografados de ponta a ponta, portanto ficam acessíveis para nós como operador do serviço; só os acessamos quando necessário para operar o serviço, melhorar o reconhecimento de partituras, responder a uma denúncia ou cumprir a lei.

5. **Agente de IA** (Mac, Windows, somente se você o configurar)
   O painel do Agente de IA permite que você peça a um agente de IA que você já usa — o Claude Code, da Anthropic, ou o Codex, da OpenAI — para ler e editar suas partituras. Ele não faz nada até você configurá-lo e, antes de cada agente ser usado pela primeira vez, o folino pede sua permissão para enviar seus dados a ele. Quando você o usa, suas mensagens, a lista de partituras da sua biblioteca, o conteúdo da partitura em que o painel trabalha e das outras partituras que o agente lê (inclusive as de grupos) e as páginas dos arquivos anexados que o agente consulta são enviados pelo programa desse agente à Anthropic ou à OpenAI, com a sua própria conta, e os termos e a política de privacidade dessa empresa se aplicam. Nada disso passa pelos nossos servidores, e nós não o recebemos. Você pode retirar sua permissão em "Settings → Agent" (Configurações → Agent).

   O agente também pode pesquisar na web e abrir páginas da web para responder a você. O que ele pesquisa é enviado à Anthropic ou à OpenAI. Quando o Claude Code abre uma página da web, o site recebe as informações comuns de uma solicitação, como o seu endereço de rede, e o conteúdo da página é enviado à Anthropic.

   Um agente de IA que você mesmo conecta ao folino, por exemplo a partir de um terminal, lê a partitura aberta. Ele só lê outras partituras da sua biblioteca enquanto "Allow reading other scores in the library" estiver ativado em "Settings → Agent" (Configurações → Agent); por padrão, está desativado.

6. **Conexão com outros aplicativos de IA** (somente se você conectar algum)
   Você pode conectar aplicativos de IA, como o Claude ou o Muse, à sua conta do folino. Depois de conectado, o aplicativo de IA obtém a lista das suas próprias partituras sincronizadas e, conforme suas solicitações exigirem, lê o conteúdo dessas partituras. Se você permitir a edição, ele também pode alterar e criar partituras. Esses dados passam pelo nosso servidor até a empresa que fornece o aplicativo de IA, e os termos e a política de privacidade dessa empresa se aplicam. Se você permitir, o mesmo vale para as partituras dos grupos de que você participa. As partituras que você compartilha com um grupo também podem ser enviadas aos aplicativos de IA conectados por outros membros. O administrador de um grupo pode desativar o uso de aplicativos de IA no grupo.

   Para manter a conexão, armazenamos o nome do aplicativo de IA, o que você permitiu que ele fizesse, quando ele foi conectado e quando foi usado pela última vez, informações de login criptografadas e os identificadores e o número das partituras que ele editou. Uma conexão termina 90 dias após o último uso ou um ano após ter sido estabelecida, e o registro dela é então excluído automaticamente. Os identificadores e o número das partituras editadas são excluídos automaticamente cerca de um mês após a última edição. Para encerrar, remova a conexão com o folino nas configurações do aplicativo de IA. Se você também quiser que o registro da conexão em nosso servidor seja excluído imediatamente, entre em contato conosco pelo e-mail abaixo.

O folino não exibe anúncios. Não vendemos informações pessoais nem as usamos para rastreamento entre aplicativos ou sites de outras empresas.

## Prestadores de serviços e compartilhamento de informações pessoais com terceiros

Não compartilhamos informações pessoais com terceiros, exceto conforme descrito nesta Política ou quando exigido por lei. Os seguintes prestadores tratam dados em nosso nome:

- **Google (Firebase)** — login na conta (Firebase Authentication), armazenamento em nuvem de dados sincronizados e compartilhados (Cloud Firestore, Cloud Storage, Realtime Database), funções de servidor, verificações de integridade do aplicativo (Firebase App Check), configuração, relatórios de falha (Firebase Crashlytics) e análise de uso (Google Analytics for Firebase; no Windows, Google Analytics).
- **Sentry** — relatórios de falha no Windows.
- **Cloudflare** — armazenamento em nuvem dos arquivos de áudio anexados às partituras (Cloudflare R2).
- **Resend** — envio dos e-mails de login.
- **Apple e Google** — quando você escolhe "Iniciar Sessão com a Apple" ou "Fazer login com o Google", esse serviço cuida do seu login de acordo com a própria política de privacidade. Quando você compra uma assinatura, a App Store ou o Google Play também processa o pagamento de acordo com seus próprios termos e sua própria política de privacidade.
- **Microsoft** — quando você compra uma assinatura no Windows, a Microsoft Store processa o pagamento de acordo com seus próprios termos e sua própria política de privacidade.
- **GitHub** — o folino baixa sons de instrumentos adicionais, bem como o modelo que usa para separar uma gravação em faixas (stems), do GitHub, que recebe informações padrão da solicitação, como seu endereço de rede.

O conteúdo que você adiciona a um grupo compartilhado é, por natureza, compartilhado com os membros desse grupo.

Se você usar o Agente de IA, os dados descritos acima em "Agente de IA" são enviados à Anthropic ou à OpenAI com a sua própria conta. Elas não são nossos prestadores de serviços, e as próprias políticas de privacidade delas se aplicam.

Se você conectar outro aplicativo de IA, os dados descritos acima em "Conexão com outros aplicativos de IA" são enviados, a seu pedido, à empresa que fornece esse aplicativo. Ela não é nossa prestadora de serviços, e a própria política de privacidade dela se aplica.

Seus dados podem ser armazenados e tratados em países diferentes do seu, incluindo Japão, Singapura e Estados Unidos.

## Retenção e exclusão de dados

- **Os dados de falha e diagnóstico** são retidos pelo serviço de relatório de falhas por um período limitado e depois excluídos. O Firebase Crashlytics mantém os dados de falha por 90 dias antes de começar a removê-los de seus sistemas ativos e de backup. No Windows, o Sentry mantém os dados de falha por 30 dias.
- **Os dados de uso** são retidos pelo serviço de análise pelo período de retenção que configuramos, de no máximo 14 meses.
- **Os dados da conta e os dados sincronizados** são mantidos até que você exclua sua conta. O histórico de edições de notas é excluído automaticamente cerca de 12 meses após cada edição. Uma partitura que você move para "Recently Deleted" (Excluídos recentemente) é removida dos seus outros dispositivos, mas a cópia dela no servidor é mantida até que você exclua sua conta. Um arquivo de áudio que você remove de uma partitura é excluído do servidor cerca de 30 dias depois, e os arquivos de áudio de uma partitura que você move para "Recently Deleted" são excluídos cerca de 30 dias depois que você a move. Também podemos remover áudio ou outro conteúdo após uma notificação de violação de direitos, conforme descrito nos [Termos de Uso do folino](/terms/en/).
- **Exclusão da conta.** "Settings → Account → Delete Account…" (Configurações → Conta → Excluir conta…) exclui sua conta junto com as partituras, anotações, histórico de edições, perfil e fotos armazenados para ela, e remove você dos seus grupos (um grupo do qual você era o último membro é excluído). As partituras que você adicionou a um grupo que continua existindo permanecem disponíveis para os outros membros desse grupo, e as cópias já baixadas para os dispositivos de outros membros não podem ser retiradas. Os dados no seu próprio dispositivo não são excluídos quando você exclui sua conta.
- **Desinstalar o folino no Windows** remove o que o folino mantém no próprio armazenamento naquele PC, como sua biblioteca e suas configurações. Se você tiver feito login, suas informações de login ficam guardadas apenas no Gerenciador de Credenciais do Windows naquele PC e permanecem lá depois da desinstalação; faça logout no folino antes de desinstalá-lo ou remova-as no Gerenciador de Credenciais.
- **Registros de assinatura.** Excluir sua conta do folino não cancela a assinatura junto à loja; cancele-a nas configurações de assinaturas da App Store, do Google Play ou da conta Microsoft. Ao excluir sua conta, removemos o token de compra e o vínculo do registro com sua conta. O registro da assinatura em si, sem o vínculo com você, é mantido como comprovante de uma compra na loja, para fins contábeis e de reembolso e para que uma futura restauração de compras (Restore Purchases) possa reassociar uma assinatura ativa a uma nova conta.
- Você também pode solicitar acesso, correção ou exclusão dos dados associados ao seu uso do folino entrando em contato conosco pelo e-mail abaixo.

## Alterações nesta Política

Podemos atualizar esta Política de Privacidade quando necessário. Quaisquer alterações entrarão em vigor assim que forem publicadas nesta página.

## Contato

Fornecedor: Harmolo
E-mail: contact@harmolo.com

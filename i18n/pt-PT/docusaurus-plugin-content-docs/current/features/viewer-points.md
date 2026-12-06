---
sidebar_position: 8.3
---

# Pontos de espectadores

Os espectadores fazem check-in e ganham pontos ao ver a sua transmissão: a conversar no chat, a seguir, a subscrever, a enviar Bits e a fazer donativos. Podem gastar os pontos nas recompensas que configurar ou usá-los em minijogos (aposta, slots, dados e plinko). Tudo funciona dentro da app: os pontos ficam guardados no seu computador e os resultados aparecem no OBS.

A Twitch e o YouTube têm cada um a sua própria lista de espectadores e as suas próprias regras de pontos. As recompensas e os jogos são partilhados pelas duas plataformas.

:::tip
Ative o interruptor junto a **Pontos de espectadores** no menu esquerdo e depois ative **Twitch** e/ou **YouTube** no separador **Definições**. Os pontos só são atribuídos enquanto está em direto.
:::

:::info YouTube
A app nunca publica texto no chat do YouTube. No YouTube, todos os resultados (check-ins, consultas de pontos, resultados de jogos) aparecem apenas nos overlays do OBS. O YouTube precisa do [início de sessão com um clique](../platforms/youtube).
:::

A página tem sete separadores: **Definições**, **Fontes de pontos**, **Comandos**, **Lista de recompensas**, **Jogos**, **Espectadores** e **Aspeto**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URLs das fontes do OBS
Copie os URLs em **URL da fonte OBS** no topo da página e adicione cada um ao OBS como fonte de navegador. Consulte [Como adicionar fontes no OBS](../getting-started/obs-source).

| Fonte | URL | O que mostra |
|---|---|---|
| Check-in / Consulta de pontos | `http://127.0.0.1:7272/points` | Um cartão de carimbos quando um espectador faz check-in, e cartões pequenos com os resultados dos comandos (os resultados do YouTube só aparecem aqui) |
| Classificação | `http://127.0.0.1:7272/points-board?n=10` | Os espectadores com mais pontos, Twitch e YouTube numa só lista. `n` define quantos são mostrados |
| Jogos | `http://127.0.0.1:7272/points-games` | Todos os jogos, um a seguir ao outro, com os avisos dos jogos no topo |
| Lista de recompensas | `http://127.0.0.1:7272/points-rewards` | Todas as recompensas ativadas e o respetivo custo, sempre visíveis |

:::warning
O cartão de check-in e os jogos reproduzem sons. Marque **Controlar áudio via OBS** nas propriedades da fonte de navegador, caso contrário o som não se ouvirá na transmissão.
:::

## Separador Definições
- **Nome dos pontos**: o nome dos seus pontos, por exemplo "Bolachas". É usado nas respostas do chat, no OBS e no título da classificação.
- **Tipos de check-in**: escolha um.
  - **Check-in por direto**: uma vez por direto. Os dias em que não faz direto não quebram a sequência. Voltar a entrar em direto até 30 minutos depois de terminar conta como o mesmo direto.
  - **Check-in diário**: uma vez por dia, para quem faz direto todos os dias. Num dia em que não faça direto, marque-o como dia de pausa (consulte **Espectadores**), caso contrário os espectadores perdem a sequência.
- **Check-in automático no chat**: a primeira mensagem de um espectador enquanto está em direto faz o check-in dele, por isso ninguém precisa de escrever o comando de check-in. Os comandos também contam: um espectador cuja primeira mensagem seja `!points` faz primeiro o check-in e depois vê o novo total.
- **Marcos de sequência**: pontos extra quando a sequência de check-ins de um espectador chega a estes valores (por predefinição 7, 14 e 28). Depois do último, a cada N seguidos volta a receber pontos. Falhar uma vez reinicia a sequência.
- **Contas ignoradas**: contas que nunca fazem check-in nem ganham pontos, por exemplo outros bots de chat. Uma por linha.

## Fontes de pontos
Defina quantos pontos cada ação atribui. A Twitch e o YouTube têm definições separadas, e cada fonte pode ser desativada.

| Fonte | Notas |
|---|---|
| Check-in por direto / diário | Pontos por cada check-in |
| Mensagens no chat | Pontos por mensagem, com um intervalo e um limite por direto para que fazer spam não compense |
| Seguir (Twitch) | Só uma vez por pessoa |
| Subscrição, subscrições oferecidas (Twitch) | As subscrições oferecidas dão pontos a quem oferece, não a quem as recebe |
| Bits (Twitch) | Pontos por cada 100 Bits |
| Subscrever (YouTube) | Só funciona para pessoas cujas subscrições são públicas |
| Novo membro, renovação de subscrição, subscrições oferecidas (YouTube) | As subscrições oferecidas dão pontos a quem oferece |
| Super Chat, Super Sticker (YouTube) | |
| Donativos (serviços de pagamento) | Os donativos do ECPay, O'Pay, PayPal e Stripe só têm uma alcunha, por isso a maioria não pode ser associada a um espectador do chat. Desativado por predefinição |

**Bónus por função** multiplica os pontos de check-in e de chat para subscritores, membros, VIPs e moderadores. Os bónus acumulam-se por multiplicação (100 × 120% × 150% = 180).

## Comandos
Todos os comandos partilham o mesmo prefixo (predefinição `!`). Pode alterar a palavra de cada comando. Os comandos que outra funcionalidade já usa (Bot de chat, Pedidos de música, Sorteios) aparecem a vermelho.

| Comando | Quem | O que faz |
|---|---|---|
| `!checkin` | Todos | Faz check-in (não é necessário com o check-in automático ativado) |
| `!points` | Todos | Os seus próprios pontos. `!points @nome` mostra os de outra pessoa |
| `!redeem nome da recompensa` | Todos | Resgata uma recompensa |
| `!shop` | Todos, **Só Twitch** | Lista as recompensas no chat da Twitch. Os espectadores do YouTube veem o overlay da **Lista de recompensas** |
| `!addpoints @nome 100` | Streamer e MOD | Adiciona pontos (use um número negativo para retirar pontos) |
| `!setpoints @nome 500` | Streamer e MOD | Define os pontos de um espectador |

As palavras de comando predefinidas seguem o idioma da app (chinês para chinês tradicional / simplificado, inglês para os restantes). As palavras que alterou são mantidas.

**Respostas em texto na Twitch**: cada comando pode responder no chat da Twitch; desative por comando. **Mostrar também os resultados da Twitch no ecrã do OBS** mostra os resultados da Twitch também em `/points`.

### Comandos de jogos
Uma lista só de leitura dos comandos de jogos. O ponto fica verde quando o jogo está ativado e cinzento quando está desativado. Clique em **Editar** para abrir esse jogo no separador **Jogos**.

### Mensagem fixada no chat
Cria uma linha com os comandos que os seus espectadores podem usar, pronta a colar no chat e fixar. Clique em **Copiar** junto a **Twitch** ou **YouTube**, envie-a no chat e depois fixe essa mensagem.

- Só são incluídos os comandos ativados que os espectadores podem usar. Os comandos da equipa ficam de fora, o comando de check-in fica de fora quando o check-in automático está ativado, e `!shop` só aparece na linha da Twitch.
- Aparece uma nota a vermelho quando a linha ultrapassa o limite do chat (Twitch 500, YouTube 200 caracteres).

## Separador Lista de recompensas
### Recompensas
Clique em **+ Adicionar** e preencha:

- **Nome da recompensa** e **Custo**
- **Ao resgatar**:
  - **Aviso no OBS (faz manualmente)**: aparece um cartão em `/points` e é você que cumpre a recompensa
  - **Pedido de música (toca a seguir)**: os espectadores escrevem `!redeem nome da recompensa música ou link`; a música passa a ser a próxima nos [Pedidos de música](./song-request)
  - **Rodar uma roleta**: roda uma das suas [roletas](./turntable)
  - **Adicionar tempo ao temporizador**: adiciona (ou retira) segundos a um dos seus [temporizadores de contagem decrescente](./timer)
- **Por espectador por direto** e **Intervalo** (0 = sem limite)
- **Precisa da sua aprovação**: o resgate fica em **A aguardar aprovação** até clicar em **Aprovar**. **Recusar** devolve os pontos
- **Só durante o direto**

Cada recompensa tem um botão **Testar** que mostra o respetivo cartão no OBS (nada é executado e ninguém paga). Arraste a pega ⠿ para reordenar as recompensas; o overlay da lista de recompensas segue a mesma ordem.

Por baixo das recompensas estão **A aguardar aprovação** e **Histórico de resgates**, separados para a Twitch e o YouTube.

### Overlay da lista de recompensas
`/points-rewards` mostra cada recompensa ativada com o respetivo custo, e como resgatar junto ao título. As recompensas de pedido de música mostram o comando completo por baixo, por exemplo `!redeem Música a seguir música ou link`. O aspeto é definido no separador **Aspeto**.

## Separador Jogos
Quatro jogos: **Aposta**, **Slots**, **Dados** e **Plinko**. As definições são partilhadas pela Twitch e pelo YouTube.

- Os jogos só funcionam enquanto está em direto.
- A app decide cada resultado; o OBS apenas reproduz a animação.
- Os pontos são descontados (e ganhos) no momento em que a jogada entra na fila. Todos os jogos partilham uma fila de até 20; quando está cheia, o espectador é avisado para tentar mais tarde e nada é descontado.
- Cada jogo tem **Aposta mínima**, **Aposta máxima** (0 = sem limite) e um **Intervalo** por espectador. Os espectadores podem apostar `all`.
- A página de definições mostra o **retorno a longo prazo** de cada jogo. Acima de 100% significa que os espectadores acabam com mais pontos quanto mais jogam.
- Cada jogo tem um botão **Testar** que reproduz uma amostra no OBS.

No topo do separador:

- **Texto dos avisos dos jogos**: tipo de letra, cor e tamanho dos avisos por cima do jogo em `/points-games`, por exemplo "Bob: A fila de jogos está cheia". Os avisos indicam sempre de quem era o comando. Clique em **Testar aviso** para percorrer os exemplos.
- **Atraso do resultado no chat**: os resultados da aposta, das slots e dos dados chegam ao chat da Twitch este número de segundos depois de o OBS os mostrar, para que os espectadores não leiam o resultado antes de o verem na transmissão. Iguale ao atraso da sua transmissão (normalmente 2–10 segundos na Twitch).

Cada jogo tem os separadores **Definições** e **Aspeto**.

### Aposta
`!gamble 500`. Defina a **probabilidade** de ganhar e quanto paga uma vitória (aposta × pagamento). Uma moeda é lançada no OBS. Aspeto: imagens de vitória/derrota, cores da moeda e textos.

### Slots
`!slots 500`. Três rolos; três iguais pagam aposta × o multiplicador **Trio** desse símbolo, e dois iguais pagam o multiplicador partilhado **Par** (0 = nada).

- De 3 a 8 símbolos. Cada um tem um **Peso** (quanto maior, mais vezes aparece); a probabilidade de cada um é mostrada ao lado. Altere a imagem de um símbolo no próprio lugar, ou arraste ⠿ para reordenar.
- Use os símbolos incluídos ou carregue as suas próprias imagens.
- **Imagem da máquina**: a máquina incluída (pode alterar as suas três cores) ou o seu próprio PNG de 1024 × 1024 com os buracos dos rolos transparentes. Clique em **Transferir modelo** para ver onde ficam os buracos e o texto.
- O som do giro, os cliques de paragem e a melodia de vitória podem ser ligados ou desligados. O multiplicador pode ser mostrado por baixo de cada símbolo.

### Dados
Uma ronda abre automaticamente a cada N minutos enquanto está em direto (predefinição 30), ou clique em **Abrir uma ronda agora**. Os espectadores apostam durante o tempo de apostas (predefinição 60 segundos):

| Aposta | Comando | Ganha com |
|---|---|---|
| Ímpar / Par | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Alto / Baixo | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Um número | `!1` a `!6`, por exemplo `!6 500` | Esse número |

- Os espectadores podem fazer várias apostas numa ronda, até ao **Máximo por espectador por ronda**. Defina o pagamento de cada aposta.
- Enquanto uma ronda está a decorrer, os outros jogos ficam em pausa e os espectadores são avisados para tentar daqui a pouco.
- Terminar o direto, **Cancelar ronda (devolver apostas)** ou fechar a app devolve todas as apostas.
- As apostas não recebem resposta no chat. Na Twitch, a abertura da ronda e o resultado são anunciados no chat uma vez cada.
- Música de espera (8 faixas incluídas ou nenhuma, com volume) e um som de lançamento.

### Plinko
`!plinko 500`. A bola cai por 8–12 filas de pinos e paga aposta × o multiplicador da casa onde cai. As extremidades são raras e as casas do meio são comuns; é você que define o multiplicador de cada casa. Um espectador pode largar até 5 bolas de uma vez, e o próximo jogador da fila não espera que o tabuleiro feche e volte a abrir. O Plinko nunca responde no chat.

## Separador Espectadores
Pesquise espectadores, edite pontos manualmente e veja a sequência de check-ins de cada espectador.

- **Dias de pausa** (check-in diário): marque um dia em que ninguém pôde fazer check-in (sem direto, um banimento, uma falha de energia). Os espectadores que falharam esse dia mantêm a sequência. Até 14 dias para trás.
- **Diretos que não contam para sequências** (check-in por direto): marque diretos só para membros ou só para subscritores. Os espectadores que os falharam mantêm a sequência.

Os dados dos espectadores são guardados num ficheiro próprio e é feita uma cópia de segurança sempre que entra em direto (são mantidas as últimas 7 cópias). Se o ficheiro não puder ser lido, é carregada a cópia de segurança mais recente e a app avisa-o.

## Separador Aspeto
Escolha **Check-in / Consulta de pontos**, **Classificação** ou **Lista de recompensas** no topo. Cada um tem uma pré-visualização, tipo de letra, cor e tamanho para cada tipo de texto, cores de fundo e CSS personalizado. **Repor predefinição** repõe o aspeto original.

Os três podem ser partilhados como [temas](./themes) e aplicados a partir do Workshop. Os jogos têm os seus próprios separadores **Aspeto** no separador **Jogos** e não fazem parte dos temas.

:::info Limites da versão de teste
- Só pode estar ativado um jogo de cada vez
- As slots não podem usar as suas próprias imagens (símbolos ou imagem da máquina)
- Só 1 recompensa
- Música de espera dos dados: só faixas incluídas
- O nome dos pontos não pode ser alterado (só o nome predefinido)
- Sem CSS personalizado, e não é possível aplicar temas
- Os overlays mostram uma marca de água: nos overlays de check-in e de jogos enquanto algo está a ser mostrado, e de poucos em poucos minutos na classificação e na lista de recompensas

Consulte [Comparação entre Versão de Teste e Versão Completa](../getting-started/trial-comparison).
:::

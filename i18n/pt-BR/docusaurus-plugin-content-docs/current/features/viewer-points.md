---
sidebar_position: 8.3
---

# Pontos de espectadores

Os espectadores fazem check-in e ganham pontos assistindo à sua transmissão: conversando no chat, seguindo, se inscrevendo, enviando Bits e doando. Eles podem gastar os pontos nas recompensas que você configurar ou usá-los em minijogos (aposta, caça-níqueis, dados e plinko). Tudo roda dentro do app: os pontos ficam salvos no seu computador e os resultados aparecem no OBS.

A Twitch e o YouTube têm cada um sua própria lista de espectadores e suas próprias regras de pontos. As recompensas e os jogos são compartilhados pelas duas plataformas.

:::tip
Ative o botão ao lado de **Pontos de espectadores** no menu à esquerda e depois ative **Twitch** e/ou **YouTube** na aba **Configurações**. Os pontos só são dados enquanto você está ao vivo.
:::

:::info YouTube
O app nunca publica texto no chat do YouTube. No YouTube, todos os resultados (check-ins, consultas de pontos, resultados de jogos) aparecem só nos overlays do OBS. O YouTube precisa do [login com um clique](../platforms/youtube).
:::

A página tem sete abas: **Configurações**, **Fontes de pontos**, **Comandos**, **Lista de recompensas**, **Jogos**, **Espectadores** e **Aparência**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URLs das fontes do OBS
Copie as URLs em **URL da fonte OBS** no topo da página e adicione cada uma ao OBS como fonte de navegador. Veja [Como adicionar fontes no OBS](../getting-started/obs-source).

| Fonte | URL | O que mostra |
|---|---|---|
| Check-in / Consulta de pontos | `http://127.0.0.1:7272/points` | Um cartão de carimbos quando um espectador faz check-in, e cartões pequenos com os resultados dos comandos (os resultados do YouTube só aparecem aqui) |
| Ranking | `http://127.0.0.1:7272/points-board?n=10` | Os espectadores com mais pontos, Twitch e YouTube numa só lista. `n` define quantos aparecem |
| Jogos | `http://127.0.0.1:7272/points-games` | Todos os jogos, um depois do outro, com os avisos dos jogos no topo |
| Lista de recompensas | `http://127.0.0.1:7272/points-rewards` | Todas as recompensas ativadas e seu custo, sempre visíveis |

:::warning
O cartão de check-in e os jogos tocam sons. Marque **Controlar áudio via OBS** nas propriedades da fonte de navegador, senão o som não vai sair na transmissão.
:::

## Aba Configurações
- **Nome dos pontos**: como seus pontos se chamam, por exemplo "Cookies". É usado nas respostas do chat, no OBS e no título do ranking.
- **Tipos de check-in**: escolha um.
  - **Check-in por live**: uma vez por live. Dias em que você não faz live não quebram a sequência. Entrar ao vivo de novo até 30 minutos depois de encerrar conta como a mesma live.
  - **Check-in diário**: uma vez por dia, para quem faz live todos os dias. Num dia em que você não fizer live, marque-o como dia de pausa (veja **Espectadores**), senão os espectadores perdem a sequência.
- **Check-in automático no chat**: a primeira mensagem de um espectador enquanto você está ao vivo faz o check-in dele, então ninguém precisa digitar o comando de check-in. Comandos também contam: um espectador cuja primeira mensagem é `!points` faz o check-in primeiro e depois vê o novo total.
- **Marcos de sequência**: pontos extras quando a sequência de check-ins de um espectador chega a esses números (por padrão 7, 14 e 28). Depois do último, a cada N seguidos ele volta a ganhar pontos. Faltar uma vez zera a sequência.
- **Contas ignoradas**: contas que nunca fazem check-in nem ganham pontos, por exemplo outros bots de chat. Uma por linha.

## Fontes de pontos
Defina quantos pontos cada ação dá. A Twitch e o YouTube têm configurações separadas, e cada fonte pode ser desativada.

| Fonte | Observações |
|---|---|
| Check-in por live / diário | Pontos por check-in |
| Mensagens no chat | Pontos por mensagem, com um tempo de recarga e um limite por live para que fazer spam não compense |
| Seguir (Twitch) | Só uma vez por pessoa |
| Inscrição, inscrições de presente (Twitch) | Inscrições de presente dão pontos para quem presenteia, não para quem recebe |
| Bits (Twitch) | Pontos a cada 100 Bits |
| Inscrever-se (YouTube) | Só funciona para pessoas cujas inscrições são públicas |
| Novo membro, renovação de assinatura, assinaturas presenteadas (YouTube) | Assinaturas presenteadas dão pontos para quem presenteia |
| Super Chat, Super Sticker (YouTube) | |
| Doações (serviços de pagamento) | Doações do ECPay, O'Pay, PayPal e Stripe têm só um apelido, então a maioria não pode ser ligada a um espectador do chat. Desativado por padrão |

**Bônus por função** multiplica os pontos de check-in e de chat para inscritos, membros, VIPs e moderadores. Os bônus se acumulam multiplicando (100 × 120% × 150% = 180).

## Comandos
Todos os comandos usam o mesmo prefixo (padrão `!`). Você pode mudar a palavra de cada comando. Comandos que outro recurso já usa (Bot de chat, Pedidos de música, Sorteios) aparecem em vermelho.

| Comando | Quem | O que faz |
|---|---|---|
| `!checkin` | Todos | Faz check-in (não é necessário com o check-in automático ativado) |
| `!points` | Todos | Seus próprios pontos. `!points @nome` mostra os de outra pessoa |
| `!redeem nome da recompensa` | Todos | Resgata uma recompensa |
| `!shop` | Todos, **Só Twitch** | Lista as recompensas no chat da Twitch. Os espectadores do YouTube veem o overlay da **Lista de recompensas** |
| `!addpoints @nome 100` | Streamer e MOD | Adiciona pontos (use um número negativo para tirar pontos) |
| `!setpoints @nome 500` | Streamer e MOD | Define os pontos de um espectador |

As palavras de comando padrão seguem o idioma do app (chinês para chinês tradicional / simplificado, inglês para os demais). As palavras que você mudou são mantidas.

**Respostas em texto na Twitch**: cada comando pode responder no chat da Twitch; desative por comando. **Mostrar também os resultados da Twitch na tela do OBS** mostra os resultados da Twitch também em `/points`.

### Comandos de jogos
Uma lista somente leitura dos comandos de jogos. O ponto fica verde quando o jogo está ativado e cinza quando está desativado. Clique em **Editar** para abrir esse jogo na aba **Jogos**.

### Mensagem fixada no chat
Monta uma linha com os comandos que seus espectadores podem usar, pronta para colar no chat e fixar. Clique em **Copiar** ao lado de **Twitch** ou **YouTube**, envie no chat e depois fixe essa mensagem.

- Só entram os comandos ativados que os espectadores podem usar. Comandos da equipe ficam de fora, o comando de check-in fica de fora quando o check-in automático está ativado, e `!shop` só aparece na linha da Twitch.
- Aparece um aviso em vermelho quando a linha passa do limite do chat (Twitch 500, YouTube 200 caracteres).

## Aba Lista de recompensas
### Recompensas
Clique em **+ Adicionar** e preencha:

- **Nome da recompensa** e **Custo**
- **Ao resgatar**:
  - **Aviso no OBS (você mesmo faz)**: um cartão aparece em `/points` e você mesmo cumpre a recompensa
  - **Pedido de música (toca em seguida)**: os espectadores digitam `!redeem nome da recompensa música ou link`; a música entra como a próxima em [Pedidos de música](./song-request)
  - **Girar uma roleta**: gira uma das suas [roletas](./turntable)
  - **Adicionar tempo ao temporizador**: adiciona (ou tira) segundos de um dos seus [temporizadores de contagem regressiva](./timer)
- **Por espectador por live** e **Recarga** (0 = sem limite)
- **Precisa da sua aprovação**: o resgate fica em **Aguardando aprovação** até você clicar em **Aprovar**. **Recusar** devolve os pontos
- **Só durante a live**

Cada recompensa tem um botão **Testar** que mostra o cartão dela no OBS (nada é executado e ninguém paga). Arraste a alça ⠿ para reordenar as recompensas; o overlay da lista de recompensas segue a mesma ordem.

Abaixo das recompensas ficam **Aguardando aprovação** e **Histórico de resgates**, separados para Twitch e YouTube.

### Overlay da lista de recompensas
`/points-rewards` mostra cada recompensa ativada com seu custo, e como resgatar ao lado do título. Recompensas de pedido de música mostram o comando completo embaixo, por exemplo `!redeem Música a seguir música ou link`. A aparência é definida na aba **Aparência**.

## Aba Jogos
Quatro jogos: **Aposta**, **Caça-níqueis**, **Dados** e **Plinko**. As configurações são compartilhadas pela Twitch e pelo YouTube.

- Os jogos só funcionam enquanto você está ao vivo.
- O app decide cada resultado; o OBS só reproduz a animação.
- Os pontos são descontados (e ganhos) no momento em que a jogada entra na fila. Todos os jogos compartilham uma fila de até 20; quando ela está cheia, o espectador é avisado para tentar mais tarde e nada é descontado.
- Cada jogo tem **Aposta mínima**, **Aposta máxima** (0 = sem limite) e uma **Recarga** por espectador. Os espectadores podem apostar `all`.
- A página de configurações mostra o **retorno a longo prazo** de cada jogo. Acima de 100% significa que os espectadores acabam com mais pontos quanto mais jogam.
- Cada jogo tem um botão **Testar** que toca uma amostra no OBS.

No topo da aba:

- **Texto dos avisos dos jogos**: fonte, cor e tamanho dos avisos acima do jogo em `/points-games`, por exemplo "Bob: A fila de jogos está cheia". Os avisos sempre dizem de quem era o comando. Clique em **Testar aviso** para percorrer os exemplos.
- **Atraso do resultado no chat**: os resultados da aposta, do caça-níqueis e dos dados chegam ao chat da Twitch essa quantidade de segundos depois de o OBS mostrá-los, para que os espectadores não leiam o resultado antes de vê-lo na transmissão. Use o mesmo valor do atraso da sua transmissão (normalmente 2–10 segundos na Twitch).

Cada jogo tem as abas **Configurações** e **Aparência**.

### Aposta
`!gamble 500`. Defina a **chance** de ganhar e quanto uma vitória paga (aposta × pagamento). Uma moeda é lançada no OBS. Aparência: imagens de vitória/derrota, cores da moeda e textos.

### Caça-níqueis
`!slots 500`. Três rolos; três iguais pagam aposta × o multiplicador **Trinca** daquele símbolo, e dois iguais pagam o multiplicador compartilhado **Par** (0 = nada).

- De 3 a 8 símbolos. Cada um tem um **Peso** (quanto maior, mais vezes aparece); a chance de cada um aparece ao lado. Troque a imagem de um símbolo ali mesmo, ou arraste ⠿ para reordenar.
- Use os símbolos embutidos ou envie suas próprias imagens.
- **Imagem da máquina**: a máquina embutida (você pode mudar as três cores dela) ou seu próprio PNG de 1024 × 1024 com os buracos dos rolos transparentes. Clique em **Baixar modelo** para ver onde ficam os buracos e o texto.
- O som do giro, os cliques de parada e a musiquinha de vitória podem ser ligados ou desligados. O multiplicador pode aparecer embaixo de cada símbolo.

### Dados
Uma rodada abre automaticamente a cada N minutos enquanto você está ao vivo (padrão 30), ou clique em **Abrir uma rodada agora**. Os espectadores apostam durante o tempo de apostas (padrão 60 segundos):

| Aposta | Comando | Ganha com |
|---|---|---|
| Ímpar / Par | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Alto / Baixo | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Um número | `!1` a `!6`, por exemplo `!6 500` | Esse número |

- Os espectadores podem fazer várias apostas numa rodada, até o **Máximo por espectador por rodada**. Defina o pagamento de cada aposta.
- Enquanto uma rodada está aberta, os outros jogos ficam pausados e os espectadores são avisados para tentar daqui a pouco.
- Encerrar a live, **Cancelar rodada (devolver apostas)** ou fechar o app devolve todas as apostas.
- As apostas não recebem resposta no chat. Na Twitch, a abertura da rodada e o resultado são anunciados no chat uma vez cada.
- Música de espera (8 faixas embutidas ou nenhuma, com volume) e um som de rolagem.

### Plinko
`!plinko 500`. A bola cai por 8–12 fileiras de pinos e paga aposta × o multiplicador da casa onde ela cai. As bordas são raras e as casas do meio são comuns; você define o multiplicador de cada casa. Um espectador pode soltar até 5 bolas de uma vez, e o próximo jogador da fila não espera o tabuleiro fechar e abrir de novo. O Plinko nunca responde no chat.

## Aba Espectadores
Pesquise espectadores, edite pontos manualmente e veja a sequência de check-ins de cada espectador.

- **Dias de pausa** (check-in diário): marque um dia em que ninguém conseguiu fazer check-in (sem live, um banimento, uma queda de energia). Os espectadores que perderam esse dia mantêm a sequência. Até 14 dias para trás.
- **Lives que não contam para sequências** (check-in por live): marque lives só para membros ou só para inscritos. Os espectadores que as perderam mantêm a sequência.

Os dados dos espectadores ficam salvos num arquivo próprio e recebem um backup toda vez que você entra ao vivo (os últimos 7 backups são mantidos). Se o arquivo não puder ser lido, o backup mais recente é carregado e o app avisa você.

## Aba Aparência
Escolha **Check-in / Consulta de pontos**, **Ranking** ou **Lista de recompensas** no topo. Cada um tem uma pré-visualização, fonte, cor e tamanho para cada tipo de texto, cores de fundo e CSS personalizado. **Restaurar padrão** volta a aparência ao original.

Os três podem ser compartilhados como [temas](./themes) e aplicados pelo Workshop. Os jogos têm suas próprias abas **Aparência** na aba **Jogos** e não fazem parte dos temas.

:::info Limites da versão de teste
- Só um jogo pode ficar ativado por vez
- O caça-níqueis não pode usar suas próprias imagens (símbolos ou imagem da máquina)
- Só 1 recompensa
- Música de espera dos dados: só faixas embutidas
- O nome dos pontos não pode ser alterado (só o nome padrão)
- Sem CSS personalizado, e não é possível aplicar temas
- Os overlays mostram uma marca d'água: nos overlays de check-in e de jogos enquanto algo está aparecendo, e a cada poucos minutos no ranking e na lista de recompensas

Veja [Comparação entre Versão de Teste e Versão Completa](../getting-started/trial-comparison).
:::

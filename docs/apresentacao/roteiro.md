# Roteiro do pitch (5 minutos, 4 apresentadores)

Slides: [`apresentacao.pdf`](apresentacao.pdf). Troque `[Integrante 1]` a `[Integrante 4]` pelos nomes do grupo.

| Quem | Slides | Tempo | Assunto |
|---|---|---|---|
| Integrante 1 | 1–2 | 0:00–1:10 | Abertura e o problema (condição de corrida) |
| Integrante 2 | 3–4 | 1:10–2:25 | O sistema e a arquitetura no Google Cloud |
| Integrante 3 | 5–6 | 2:25–3:35 | Exclusão mútua e o teste com 100 caixas |
| Integrante 4 | 7–9 | 3:35–5:00 | Sinais, resultados e encerramento |

Os tempos são uma referência. Se precisarem equilibrar, o slide 7 (sinais) pode passar para o Integrante 3.

---

## Slide 1 · Capa — Integrante 1 · 0:00 a 0:20 (20 s)

Bom dia! Nós somos [nomes do grupo]. Vamos apresentar o Estoque do Supermercado: um sistema web de controle de estoque que roda na nuvem do Google e usa conceitos de Sistemas Operacionais para garantir uma coisa simples, que nenhum pacote seja vendido duas vezes.

## Slide 2 · O problema — Integrante 1 · 0:20 a 1:10 (50 s)

Imaginem a cena: sobrou um único pacote de arroz. Dois caixas passam esse produto no mesmo instante. Os dois consultam o estoque, os dois veem 1 pacote e os dois confirmam a venda.

Resultado: duas vendas para um pacote só, e um cliente que pagou vai ficar sem o produto.

Em Sistemas Operacionais isso tem nome: condição de corrida. Acontece quando dois processos usam o mesmo recurso ao mesmo tempo, sem nenhuma coordenação entre eles.

Agora o [Integrante 2] mostra o sistema que a gente construiu.

## Slide 3 · A solução — Integrante 2 · 1:10 a 1:50 (40 s)

Nossa solução é um sistema web de controle de estoque.

Ele permite cadastrar produtos com categoria, código de barras, preço, validade e fornecedor; registrar entradas e saídas de mercadoria; e, no painel, mostra na hora o que está abaixo do estoque mínimo e o que vence nos próximos sete dias.

E se alguém tenta tirar mais do que existe, a saída é recusada.

## Slide 4 · Como funciona — Integrante 2 · 1:50 a 2:25 (35 s)

Por baixo, funciona assim: o navegador acessa o Google Cloud Run, que executa a nossa aplicação dentro de um contêiner Docker, com Node.js e Express.

Os dados ficam no Cloud SQL, um banco PostgreSQL gerenciado pelo Google. A aplicação conversa com o banco por um socket Unix, que é um mecanismo de comunicação entre processos.

Agora o [Integrante 3] explica o conceito de SO que resolve o problema dos dois caixas.

## Slide 5 · Exclusão mútua — Integrante 3 · 2:25 a 3:00 (35 s)

O conceito central do nosso trabalho é a exclusão mútua.

Do jeito ingênuo, o sistema faz dois passos: primeiro lê o estoque, depois grava o novo valor. Entre esses dois passos, outro caixa pode ler o mesmo valor, e é aí que nasce a condição de corrida.

No nosso sistema, verificar e dar baixa é um único comando. Durante esse comando o PostgreSQL trava a linha do produto, como um mutex. Só uma venda por vez entra na seção crítica.

(O código na tela está simplificado para a venda de 1 unidade.)

## Slide 6 · O teste — Integrante 3 · 3:00 a 3:35 (35 s)

E isso faz diferença de verdade. A gente testou: 100 caixas tentando vender, ao mesmo tempo, um produto que tinha 30 pacotes.

Do jeito ingênuo, o sistema confirmou as 100 vendas, e o banco ainda dizia que sobravam 29 pacotes.

Com exclusão mútua, como o nosso sistema faz: exatamente 30 vendas, 70 recusadas por falta de estoque, e o estoque terminou em zero. Repetimos três vezes, sempre igual.

Agora o [Integrante 4] fala do segundo conceito.

## Slide 7 · Sinais — Integrante 4 · 3:35 a 4:20 (45 s)

O segundo conceito são os sinais. Quando o Cloud Run vai desligar um contêiner, ele envia o sinal SIGTERM, que é um pedido para o processo terminar. Se o processo não sair em 10 segundos, vem o SIGKILL, que mata na hora.

Nosso servidor trata o SIGTERM: termina as vendas que estão em andamento, fecha a conexão com o banco e sai em 0,23 segundo.

Sem esse tratamento, tem um detalhe do sistema operacional: o Node.js é o PID 1 do contêiner, e o kernel ignora o SIGTERM para ele. O processo só morre à força, depois de 10 segundos, cortando quem estava comprando.

## Slide 8 · Resultado — Integrante 4 · 4:20 a 4:42 (22 s)

O resultado: o sistema está funcionando. Aqui, uma saída de 20 unidades foi recusada porque só havia 9 em estoque.

Os 10 testes automatizados passam, inclusive um com 100 vendas simultâneas em que nenhuma venda passa do estoque. E o relatório técnico detalha cinco conceitos de SO aplicados no projeto.

## Slide 9 · Encerramento — Integrante 4 · 4:42 a 5:00 (18 s)

Para resumir: na tela, o sistema é simples. Por trás, é o sistema operacional que garante que cada pacote seja vendido uma vez só e que a aplicação desligue sem derrubar ninguém.

O código e o relatório estão no GitHub. Obrigado! Ficamos à disposição para perguntas.

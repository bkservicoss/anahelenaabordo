<p align="center"><img src="icone.png" alt="Chá da Ana Helena" width="140"></p>

<h1 align="center">Chá da Ana Helena</h1>

<p align="center"><b>App de celular com as brincadeiras do Chá de Bebê da Ana Helena, no tema Ursinha Rosa.</b><br>
Página única (HTML, CSS e JavaScript) publicada no GitHub Pages, com banco no Supabase.</p>

<p align="center">
<img src="https://img.shields.io/badge/status-no%20ar-b63a58" alt="status">
<img src="https://img.shields.io/badge/plataforma-web%20%2F%20celular-e9a3b4" alt="plataforma">
<img src="https://img.shields.io/badge/banco-Supabase-b9774a" alt="banco">
<img src="https://img.shields.io/badge/uso-privado-8e2541" alt="uso privado">
</p>

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Brincadeiras](#2-brincadeiras)
3. [Área dos Papais](#3-área-dos-papais)
4. [Estado do projeto](#4-estado-do-projeto)
5. [Configuração](#5-configuração)
6. [Banco de dados](#6-banco-de-dados)
7. [Estrutura do repositório](#7-estrutura-do-repositório)
8. [Segurança](#8-segurança)
9. [Pendências](#9-pendências)

---

## 1. Visão geral

| Item | Detalhe |
|---|---|
| Endereço | https://bkservicoss.com.br/anahelenaabordo/ (o endereço do GitHub Pages redireciona para cá) |
| Evento | Chá de Bebê da Ana Helena, 13/12/2026 |
| Cadastro | Nome, sobrenome e telefone (sem e-mail e sem senha) |
| Lembrança do convidado | O aparelho guarda o cadastro; ao voltar, a pessoa cai direto nas brincadeiras |
| Atualização | Convidados veem novas brincadeiras liberadas em até 15 s; o painel do admin atualiza a cada 20 s |
| Prévia no WhatsApp | Metatags `og:`/`twitter:` no `index.html` com a imagem `previa.png` (1200 × 630) |

## 2. Brincadeiras

Cada jogo (BET da Helena, Palavra Secreta, Show do Bebezão, Mímica e Batata-Quente) tem um botão **?** no canto de cima que abre o tutorial com as regras em passos curtos. Na **primeira vez** que a pessoa abre cada jogo, o tutorial aparece sozinho (o aparelho lembra que já mostrou).

Na tela inicial, o convidado vê duas seções: **Para a Ana Helena** (BET da Helena e Mensagem de Carinho, que são funcionalidades sempre disponíveis) e **Brincadeiras** (Palavra Secreta, Show do Bebezão, Jogo da Mímica e as próximas, liberadas pelos papais).

| Brincadeira | Como funciona | Liberação |
|---|---|---|
| **BET da Helena** | Paródia de caça-níquel: o convidado digita altura (cm) e peso (kg) da Ana Helena (as caixas mostram só "cm" e "kg", sem números de exemplo, para não induzir o palpite), confirma e gira. Cada pessoa aposta uma vez. Tem som de roleta gerado no navegador (alavanca, tec-tec que desacelera, batida de cada rolo parando e musiquinha de prêmio) e botão para ligar/desligar o som, que fica lembrado no aparelho. | Sempre liberada |
| **Mensagem de Carinho** | Dois campos de até 500 caracteres cada: "Com Amor para Ana Helena" e "Com Amor para os Papais" (pelo menos um preenchido). O convite aparece logo depois da aposta no BET da Helena e também fica na lista de brincadeiras. A pessoa pode voltar e editar a mensagem dela. | Sempre liberada |
| **Palavra Secreta** | Ao abrir o jogo, o convidado recebe uma palavra única da lista de 100 (maternidade, menina, chá de bebê e recém-nascido); ninguém repete palavra. Os papais sorteiam **só entre as palavras que estão com alguém** e ainda não saíram, então cada sorteio elimina uma pessoa. Ganha a última pessoa cuja palavra não saiu. No celular, a palavra aparece em placas iluminadas (visual de programa de auditório); a cada sorteio, a palavra sorteada aparece em **verde com som de anel** se não for a da pessoa, ou em **vermelho com som de decepção** se for. Atualiza a cada 3 s. | Pelos papais |
| **Show do Bebezão** | Jogo ao vivo, todos contra todos, com as **20 afirmações de verdadeiro ou falso** (1–12 sobre os papais e a gravidez; 13–20 curiosidades sobre bebês, com explicação). Os papais soltam a pergunta e leem em voz alta; o convidado marca Verdadeiro ou Falso e pode trocar enquanto a pergunta está aberta. Quando os papais soltam a resposta, a escolha **trava** e o celular mostra se acertou (verde, som de anel) ou errou (vermelho). No fim, cada um vê a sua colocação e o pódio. **Classificação:** mais acertos › maior sequência de acertos › quem errou pela primeira vez mais tarde (pergunta sem resposta conta como erro). | Pelos papais |
| **Jogo da Mímica** | De 4 a 8 duplas montadas pelos papais com os convidados cadastrados. Na vez da dupla, os papais escolhem quem faz a mímica; a **roleta de 8 temas** aparece para todos, mas só o celular de quem faz a mímica tem o botão **Girar**. O tema sorteado aparece para todos e os papais soltam os **60 segundos**. **Só o celular de quem faz a mímica mostra a palavra** (quem adivinha e o público não veem). Os papais marcam **Acertou** ou **Pulou**; no fim do tempo, todos veem quantas a dupla acertou e o placar. | Pelos papais |
| **Batata-Quente** | Quem quer jogar toca em **Participar** (as inscrições fecham quando a 1ª rodada começa). Os papais começam a rodada: a batata vai para alguém sorteado **junto com uma prenda**, que aparece para todos. A pessoa **não passa a batata**: os papais decidem — **Cumpriu** (a batata vai para outro participante sorteado, com prenda nova) ou **Não cumpriu** (a pessoa é eliminada e a batata segue). A batata esquenta o tempo todo, sem mostrar o tempo: vai de bege a **totalmente vermelha em 1 min 30 s**; quando estoura (**BUM!**), quem está com ela também é eliminado. Pode sair mais de uma pessoa por rodada. Acaba quando sobra uma única pessoa. | Pelos papais |
| Próximas | Entram na tabela `cha_brincadeiras` e aparecem com cadeado até os papais liberarem. | Pelos papais |

Regra do prêmio: **só ganha quem acertar altura e peso exatos.** A altura é guardada em milímetros e o peso em gramas, então a comparação é exata (48,5 cm = 485 mm; 3,250 kg = 3250 g).

## 3. Área dos Papais

Acesso pelo link **Área dos Papais** no rodapé ou pelo endereço com `#papais` no final (`#admin` também funciona).

O botão **Sair**, no topo do painel ao lado de "Atualizar", desconecta na hora: apaga a sessão do aparelho, esconde os dados e volta para o app. Para entrar de novo, é preciso digitar a senha (o mesmo vale para o botão de sair na aba Ajustes).

São **no máximo dois admins: o papai e a mamãe**, cada um com a própria senha. O login é só pela senha; o app reconhece quem entrou e cumprimenta ("Oi, Papai!" / "Oi, Mamãe!").

| Aba | O que faz |
|---|---|
| Apostas | Total de cadastrados e de apostas, busca por nome ou telefone, exclusão (toque duas vezes no ×) |
| Resultado | Digitar altura e peso de nascimento e ver: **acertaram os dois (ganham)**, acertaram a altura, acertaram o peso e os mais perto (só curiosidade) |
| Mensagens | Todas as mensagens com nome, data e os dois recados; botão **Copiar todas** para guardar de lembrança (cola no WhatsApp ou num documento) |
| Show do Bebezão | Botão único que guia o jogo: soltar pergunta → soltar resposta → próxima pergunta → encerrar e ver o vencedor. Mostra a afirmação com a resposta certa (só para os papais), quantos marcaram Verdadeiro e Falso, a classificação ao vivo com os desempates, o editor das perguntas que ainda não foram soltas e o botão para recomeçar (apaga as respostas, dois toques). |
| Mímica | Montar as duplas (4 a 8), chamar a dupla escolhendo quem faz a mímica, acompanhar a roleta, **Começar os 60 segundos**, marcar **Acertou**/**Pulou** (a palavra só aparece se segurar o botão "Segure para ver a palavra"), parar o tempo, próxima dupla, encerrar com classificação, reabrir e recomeçar. |
| Batata-Quente | Começar cada rodada, ver com quem está a batata e a prenda, validar com **Cumpriu** (passa a batata) ou **Não cumpriu** (elimina), ver quem saiu em cada rodada e por quê, modo teste e recomeçar. |
| Palavra Secreta | Sortear (com animação e som), ver quem tem cada palavra com nome e palavra riscados quando saem, quantos ainda estão no jogo e o vencedor; recomeçar **com as mesmas palavras** ou **embaralhando as palavras** de todos (confirmação com dois toques). O primeiro sorteio fecha a entrada de novas pessoas na rodada. |
| Brincadeiras | Liberar ou bloquear cada brincadeira |
| Ajustes | Abrir ou encerrar as apostas da BET, **adicionar a mamãe** (só o papai vê; também serve para criar uma senha nova se ela esquecer), trocar a própria senha, sair |

No primeiro acesso, o app pede para o **papai criar a senha** (mínimo 6 caracteres). Depois disso, ninguém mais consegue criar outra; a mamãe só ganha acesso pelo papai, e as duas senhas precisam ser diferentes.

### Regras da Batata-Quente

| Regra | Como funciona |
|---|---|
| Tempo | 1 min 30 s por rodada. Os convidados veem só a batata mudando de cor; **os papais veem o cronômetro** junto com a batata, no painel |
| Prenda | Cada vez que a batata chega em alguém, sai uma prenda nova de um tema sorteado entre os 8, **nunca o mesmo tema da prenda anterior** |
| Cumpriu | A batata vai para outro participante ainda no jogo, sorteado, com prenda nova |
| Não cumpriu | A pessoa é eliminada e a batata segue para outro, com prenda nova |
| Estourou | Quem está com a batata quando ela fica toda vermelha é eliminado; a rodada acaba |
| Fim | Quando sobra uma única pessoa (mesmo no meio da rodada), ela é a campeã |
| Modo teste | Chave no painel (fora da rodada): 3 **bonecos de teste** na partida, com o tempo normal de 1 min 30 s (os papais validam as prendas deles). Ligar ou desligar começa uma partida nova. Os bonecos (`cha_convidados.teste = true`) não aparecem nas listas de convidados. **Desligar antes da festa** |

### Regras da Mímica

| Regra | Como funciona |
|---|---|
| Temas | Maternidade, Recém-nascido, Chá de bebê, Brincadeiras, Menina, Músicas infantis, Desenhos e Famosas mamães (50 palavras cada) |
| Tema da dupla | A mesma dupla **nunca repete** um tema que já fez |
| Tema seguido | O tema da rodada anterior fica **bloqueado** para a próxima dupla |
| Temas já usados | Podem voltar para outras duplas, mas com **chance menor** |
| Palavras | Não se repetem até as 50 do tema saírem; depois voltam em ordem embaralhada. Palavras puladas contam como usadas |
| Recomeçar | Zera o placar (nova partida); as palavras já usadas continuam no fim da fila |
| Modo teste | Chave na montagem das duplas que permite repetir pessoas (a mesma pessoa em várias duplas ou duas vezes na mesma dupla). Serve para testar com poucos celulares; **desligar antes da festa** |

## 4. Estado do projeto

| Parte | Situação |
|---|---|
| Cadastro dos convidados | Pronto |
| BET da Helena | Pronto |
| Painel do admin e apuração | Pronto |
| Liberação de brincadeiras | Pronto (infraestrutura); novas brincadeiras a criar |

## 5. Configuração

| Item | Valor |
|---|---|
| Hospedagem | GitHub Pages, ramo `main`, pasta raiz |
| Supabase | Projeto **BK Serviços & Sistemas** (`nmrxdymgxqlgrgeizgso`), região São Paulo |
| Chave usada no app | Chave pública `anon` (é pública por natureza; o acesso real é controlado pelas funções do banco) |

Para publicar: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**

## 6. Banco de dados

Tabelas com prefixo `cha_` no esquema `public`, todas com RLS ligada e **sem acesso direto** para `anon`/`authenticated`. Tudo passa por funções que ficam no esquema **`equipe`**, porque é esse o esquema que a API deste projeto expõe (o `public` não é exposto). O app envia o cabeçalho `Content-Profile: equipe` em toda chamada. As funções rodam com `search_path = public`, então leem as tabelas `cha_*` normalmente; a checagem de senha (`public.cha__senha_ok`) fica no `public` e não é chamável pela API.

| Função | Uso |
|---|---|
| `cha_cadastrar(nome, sobrenome, telefone)` | Cadastra ou reaproveita o cadastro pelo telefone |
| `cha_estado(convidado)` | Brincadeiras, aposta do convidado e se as apostas estão abertas |
| `cha_palpitar(convidado, altura_mm, peso_g)` | Registra a aposta (uma por pessoa, com limites de 30–65 cm e 1–6 kg) |
| `cha_admin_tem_senha()` / `cha_admin_definir_senha(senha)` | Primeiro acesso do admin |
| `cha_admin_painel(senha)` | Dados completos para o painel |
| `cha_admin_senha_mamae(senha, senha_mamae)` | Papai cria ou redefine a senha da mamãe |
| `cha_msg_minha(convidado)` / `cha_msg_salvar(convidado, para_ana, para_papais)` | Mensagem de Carinho: ler e salvar (cria ou edita) a mensagem do convidado |
| `cha_admin_mensagens(senha)` | Todas as mensagens para os papais |
| `cha_sb_estado(convidado)` / `cha_sb_responder(convidado, ordem, V/F)` | Show do Bebezão: estado da rodada e resposta do convidado (só aceita enquanto a pergunta está aberta) |
| `cha_admin_sb(senha)`, `cha_admin_sb_avancar(senha, acao)`, `cha_admin_sb_editar(senha, ordem, texto, correta, explicacao)` | Show do Bebezão: painel, avançar o jogo (`soltar_pergunta`, `soltar_resposta`, `encerrar`, `recomecar`) e editar perguntas |
| `cha_mm_estado(convidado)` / `cha_mm_girar(convidado)` | Mímica: estado da rodada (a palavra só vai para quem faz a mímica) e giro da roleta (só quem faz a mímica) |
| `cha_admin_mm(senha)`, `cha_admin_mm_duplas(senha, duplas)`, `cha_admin_mm_teste(senha, permite)`, `cha_admin_mm_acao(senha, acao, dupla, mimico)` | Mímica: painel, montagem das duplas e ações (`comecar`, `editar_duplas`, `chamar`, `cancelar`, `iniciar`, `acertou`, `pulou`, `parar`, `proxima`, `encerrar`, `reabrir`, `recomecar`) |
| `cha_bq_estado(convidado)`, `cha_bq_participar(convidado)` | Batata-Quente: estado (o estouro é calculado pelo servidor quando o tempo acaba) e inscrição. `cha_bq_passar` existe só por compatibilidade e sempre recusa: quem decide são os papais |
| `cha_admin_bq(senha)`, `cha_admin_bq_acao(senha, acao)`, `cha_admin_bq_teste(senha, ligar)` | Batata-Quente: painel e ações (`rodada`, `cumpriu`, `nao_cumpriu`, `recomecar`) |
| `cha_ps_estado(convidado)` / `cha_ps_pegar(convidado)` | Palavra Secreta: estado do jogo para o convidado e entrega de uma palavra livre |
| `cha_admin_ps(senha)`, `cha_admin_ps_sortear(senha)`, `cha_admin_ps_recomecar(senha, embaralhar)` | Palavra Secreta: visão, sorteio e recomeço pelos papais |
| `cha_admin_resultado`, `cha_admin_brincadeira`, `cha_admin_palpites`, `cha_admin_excluir`, `cha_admin_trocar_senha` | Ações dos papais |

| Tabela | Conteúdo |
|---|---|
| `cha_convidados` | Nome, sobrenome e telefone (único) |
| `cha_palpites` | Aposta do BET da Helena por convidado |
| `cha_brincadeiras` | Lista de brincadeiras e se estão liberadas |
| `cha_mensagens` | Mensagem de Carinho de cada convidado (para a Ana Helena e para os papais, até 500 caracteres cada) |
| `cha_sb_perguntas` | As 20 afirmações do Show do Bebezão (texto, resposta V/F e explicação) |
| `cha_sb_respostas` | Resposta de cada convidado por pergunta |
| `cha_sb_jogo` | Situação do jogo (`aguardando`, `pergunta`, `revelada`, `fim`), pergunta atual e até qual já foi revelada |
| `cha_mm_palavras` | As 400 palavras da Mímica (50 por tema) e quantas vezes cada uma já saiu |
| `cha_mm_duplas` | Duplas (só as `ativa` valem) |
| `cha_mm_rodadas` | Rodadas: dupla, quem faz a mímica, tema e fim do cronômetro (com `geracao` da partida e `cancelada`) |
| `cha_mm_lances` | Cada palavra mostrada na rodada e se foi acertada ou pulada |
| `cha_mm_jogo` | Situação (`config`, `pronto`, `roleta`, `tema`, `jogando`, `fim`), rodada atual e número da partida |
| `cha_bq_prendas` | As 200 prendas, em 8 temas de 25 (bebê, bichos, dança, carinho, caretas, falar, desafios, mímica) |
| `cha_bq_participantes` | Quem entrou em cada partida, em que rodada saiu, o motivo (`prenda` ou `batata`) e a prenda não cumprida |
| `cha_bq_jogo` | Situação (`inscricao`, `aguardando`, `rodando`, `prenda`, `fim`), rodada, com quem está a batata, fim do tempo, prenda atual e último tema |
| `cha_ps_palavras` | As 100 palavras do Palavra Secreta |
| `cha_ps_atribuicoes` | Palavra de cada convidado (única por pessoa e por palavra) |
| `cha_ps_sorteios` | Palavras sorteadas na rodada, em ordem |
| `cha_ps_jogo` | Situação do jogo (`aberto`, `em_jogo`, `fim`) e número da rodada |
| `cha_admins` | Papai e mamãe (no máximo esses dois) com o hash bcrypt de cada senha |
| `cha_config` | Apostas abertas, resultado do nascimento e contador de tentativas erradas |

## 7. Estrutura do repositório

```
anahelenaabordo/
├── index.html   # o app inteiro (telas, estilos e script)
├── previa.png   # imagem de prévia do link (1200 × 630)
├── icone.png    # ícone do app (512 × 512)
├── .nojekyll    # serve os arquivos como estão no Pages
└── README.md
```

## 8. Segurança

| Ponto | Como está |
|---|---|
| Senhas dos papais | Guardadas só como hash bcrypt no banco; nunca no repositório |
| Tentativas erradas | Após 5 erros, a Área dos Papais fica bloqueada por 5 minutos |
| Dados dos convidados | Telefones só aparecem na Área dos Papais |
| Acesso às tabelas | Bloqueado; só as funções acima respondem |

## 9. Pendências

- [x] Ligar o GitHub Pages (seção 5)
- [x] Criar a senha do papai
- [ ] Dar acesso à mamãe (Área dos Papais → Ajustes)
- [x] Mensagem de Carinho
- [x] Palavra Secreta
- [x] Show do Bebezão (20 perguntas de verdadeiro ou falso ao vivo)
- [ ] Liberar o Show do Bebezão na hora do jogo (Área dos Papais → Show do Bebezão)
- [ ] Liberar o Palavra Secreta na hora do jogo (Área dos Papais → Palavra Secreta)
- [x] Jogo da Mímica
- [ ] Desligar o modo teste da Mímica e recomeçar o jogo antes da festa
- [ ] Liberar a Mímica e montar as duplas na hora do jogo (Área dos Papais → Mímica)
- [x] Batata-Quente
- [ ] Desligar o modo teste da Batata-Quente antes da festa
- [ ] Liberar a Batata-Quente na hora do jogo (Área dos Papais → Batata-Quente)

<p align="center"><sub>Projeto privado · BK Serviços &amp; Sistemas</sub></p>

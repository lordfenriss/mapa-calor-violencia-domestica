# Painel do projeto — especificação (modelo Organizador, adaptado)

O painel é a **primeira entrega do projeto** (passo zero): a IA do autor o
constrói **antes de tudo** — antes da entrevista, do plano detalhado e de
qualquer fase — a partir desta especificação e de `painel/plano.json`. Ele é a
porta de entrada do projeto: pronto, ele chama o autor para começar ("vamos
começar este projeto agora, pelo painel") e tudo anda por ele — inclusive a
entrevista, que mora na fila de Decisões dele (ver seção 3). Esta página destila a
pesquisa sobre como o painel do Organizador OS chegou à forma atual, e adapta o
modelo — feito para vários projetos — a **um projeto só**.

## 1. Como o Organizador chegou à versão atual (pesquisa, 26/12/2026)

Fontes lidas na íntegra no repositório `lordfenriss/organizador-os`:
`README.md` (v1.7), `docs/briefing.md` (v1.4), `docs/principios-tdah.md` (v1.1),
`painel/LEIA-ME.md` (v3.8), `painel/FORMATO.md` (v1.10) e `CLAUDE.md` (v1.19).

A evolução, em quatro saltos:

1. **Tela "Onde parei" (v1, out/2026).** Uma página só: saudação de uma linha,
   UMA frente em destaque com o "onde parei" e o botão **"Começar (2 min)"**, as
   outras recolhidas. Nasceu do problema dito pelo dono: *"não tenho problema
   para fazer; tenho problema para começar"* e *"pelo último pedido de uma
   sessão, não sei mais o que estava fazendo ali — piora depois de dormir e
   muito mais depois de dois ou três dias fora"*.
2. **Fila de prioridades.** Máximo de 3 itens em "Agora", o resto em "Depois";
   cada item com o primeiro passo de 2 minutos; armadilhas detectadas por sinal
   mecânico, com contramedida, **sem culpa**; ideias novas estacionadas em
   segundos, sem abrir sessão nem trocar de assunto.
3. **Painel de comando local (v2–v3).** A tela "Onde parei" foi aposentada e as
   funções dela foram para o painel: uma central com telas **Agora** (uma ação
   em destaque, com a fila atrás), **Decisões** (uma por vez, com recomendação),
   **Trabalho do agente** (o que roda sem o dono), **Conversas**, **Ideias** e
   **Projetos**. Cada projeto virou **um arquivo de plano** (`painel/plano.json`)
   num formato comum (`FORMATO.md`, hoje v1.10), lido pelo motor; o estado de
   cada passo vem de marcas nos commits (`Painel: <passo> feito/mudou/reaberto`)
   e das escolhas gravadas do dono — **nunca de edição manual do estado**.
4. **Painel vivo.** As escolhas feitas na página voltam sozinhas ao repositório
   (ponte que registra a resposta), e o plano se mantém em dia por uma rotina que
   lê o que chegou de novo e encaixa no plano.

Princípios que atravessam todas as versões (de `docs/principios-tdah.md`, com
nível de evidência no original): informação **no ponto de execução**; **tempo
visível**; recompensa imediata/progresso visível; **começar é o gargalo** (todo
item tem primeiro passo de 2 minutos); plano "quando X, faço Y" gravado ao
parar ("estacionar na descida"); distração anotada e adiada por escrito; **menos
escolhas** (uma próxima ação sugerida); linguagem sem culpa — primeiro o que já
foi feito; **respeitar o hiperfoco** (nada bloqueia; só salva a retomada);
revisão curta e fixa.

## 2. Adaptação para um projeto só

O Organizador coordena vários projetos e motores; aqui há **um projeto, um dono
e uma IA**. O que fica, o que sai e o que muda:

| Do Organizador | Neste projeto |
|---|---|
| Tela Agora: uma ação em destaque + fila (máx. 3) | **Fica igual** — é o coração |
| "Onde parei" por frente | Vira **"Onde parei" da fase atual**, no topo, com data da última mexida |
| Decisões uma por vez, com recomendação e SWOT | **Fica** — decisões deste projeto: autorização, recorte, amostra, divulgação |
| Trabalho do agente separado do que espera o dono | **Fica** — duas listas visíveis: "esperando você" × "a IA faz sozinha" |
| `plano.json` no formato comum (FORMATO v1.10) | **Fica** — `painel/plano.json` deste repo já nasce nesse formato |
| Estado vindo de marca em commit e escolhas gravadas | **Fica** — commits neste repo levam `Painel: <passo> feito/mudou/reaberto` |
| Vários projetos, layouts por projeto, motores (Claude/Codex/Gemini) | **Sai** — um layout só, uma IA só |
| Inventário automático diário, faxina de sessões | **Sai** — não há sessões a inventariar; há fases e contagens do piloto |
| Tela de Conversas / Novidades de IA | **Sai** — sem função num projeto único |

## 3. Telas deste painel

1. **Agora** — o cartão único: a próxima ação (da fase corrente), com o quê, o
   porquê, o primeiro passo de 2 minutos e o botão de começar; atrás, a fila
   (máx. 3). Embaixo: "já feito" (fases e passos concluídos, com data) e as duas
   listas de quem faz.
2. **Fases** — as 5 fases do `PLANO.md` como trilha: objetivo de cada uma, seu
   critério de pronto conferível, estado (não começada / em andamento / travada /
   pronta) e **o que a trava** quando travada (ex.: Fase 1 travada pela Fase 0).
3. **Decisões** — uma por vez: contexto em linguagem comum, opções, recomendação
   marcada, SWOT nas decisões grandes (autorização, recorte, divulgação),
   "dá para voltar atrás?" e o registro da escolha com data. **A fila nasce
   carregada com a entrevista** (`ENTREVISTA.md`): cada pergunta é uma decisão
   separada, que o autor resolve quando tiver tempo, uma ou várias por vez —
   sem sessão de perguntas. Cada resposta ajusta o plano e fica registrada.
4. **Dados do piloto** (a partir da Fase 1) — só números agregados e públicos:
   universo contado, amostra, % de perda, contagem por bairro/setor, idade de
   cada dado ("coletado em…", "conferido em…"). **Nenhum dado de processo.**
5. **Mapa** (Fase 3) — o mapa de calor embutido, com metodologia e limitações
   na mesma tela.

## 4. Identidade visual

- Tema: território e calor — base cartográfica escura e discreta, calor em
  escala âmbar → laranja → vermelho-sangue sobre os bairros; o resto da
  interface em neutros frios, para o mapa ser a única coisa "quente" da tela.
- Tipografia e cartões no padrão das preferências: título curto por cartão,
  número grande no que importa (n, % de perda, fase atual), detalhe a um clique.
- Sem culpa e sem ruído: tela vazia de cada fase explica, em uma frase, o que
  vai aparecer ali e qual ação destrava.
- Acessível no celular (é onde o dono vai olhar entre um cumprimento e outro):
  fila Agora primeiro, tudo o resto abaixo.

## 5. Como construir (para a IA do autor)

- **Quando: no passo zero, antes de qualquer outra entrega.** O painel pronto é
  o convite para o projeto começar: ele abre mostrando o que já existe (o plano
  e as decisões fundadoras), a primeira decisão da entrevista esperando e a
  próxima ação na fila Agora.
- Um artefato/página web do projeto, lendo `painel/plano.json` deste
  repositório como fonte do estado — o mesmo desenho do Organizador: **plano
  como arquivo versionado, estado derivado de marcas e escolhas, nada de estado
  editado à mão**.
- Atualizar o painel no mesmo turno de qualquer mudança relevante do projeto.
- Antes de declarar pronto: abrir o painel como quem volta depois de 2 semanas
  fora e conferir se, em até 2 minutos, dá para saber onde parou, o que trava e
  qual é a próxima ação. Esse é o teste de pronto herdado do Organizador.

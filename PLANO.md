# Plano — Mapa de Calor da Violência Doméstica e Familiar (piloto: Carmópolis/SE)

**Versão 1.0 · 26/12/2026**
Estado: plano. Nenhuma fase executada. A ordem das fases é parte do plano:
governança antes de dados, dados antes de mapa, mapa antes de conclusão.

## 1. Objetivo

Produzir, para uma comarca (piloto: Carmópolis/SE), um mapa de calor dos fatos de
violência doméstica e familiar registrados em processos judiciais, agregado por
bairro/setor, acompanhado de um relatório que confronte o retrato local com as
estatísticas nacionais (Anuário Brasileiro de Segurança Pública/FBSP, IBGE e
estudos do TJ) — afirmando apenas o que a amostra local sustenta.

**Pronto quando:** o mapa e o relatório existirem, com metodologia, tamanho da
amostra, período e limitações escritos na mesma página do resultado — e nenhum
dado identificado tiver saído do ambiente judicial.

## 2. O que o mapa mostra — e o que não mostra

Isso vai escrito no produto final, não só neste plano:

- Mostra a violência **registrada e processada** na comarca, no período coletado.
- **Não** mostra a violência total: existe a **cifra negra** (fatos que nunca
  viraram registro), que varia por bairro, renda e confiança nas instituições —
  bairro "frio" no mapa pode ser bairro que não denuncia, não bairro sem violência.
- A percepção de campo de oficiais é **hipótese, não amostra**: os mandados são
  sorteados entre os oficiais, e a memória de campo superestima casos marcantes.
  O mapa serve justamente para sair da percepção — inclusive para refutá-la.
- Endereço da **abordagem/atendimento da PM** ≠ endereço do **fato**. Só entra no
  mapa o local do fato, conferido na peça certa (ver Fase 2).

## 3. Fases

### Fase 0 — Governança e autorização (trava tudo)

Objetivo: o projeto nascer autorizado e anonimizado por desenho.

1. Escrever o desenho do piloto em 1 página: finalidade, recorte (comarca, período,
   tipos de violência), unidade geográfica (bairro/setor), campos mínimos,
   anonimização e agregação, onde os dados brutos ficam (só dentro do ambiente
   judicial) e o que sai dele (só tabelas agregadas e o mapa).
2. Identificar, na entrevista (`ENTREVISTA.md`, bloco 1), quem autoriza no TJSE
   (juízo da comarca? Corregedoria? setor de estatística/pesquisa?) e submeter o
   desenho por esse canal. **Sem autorização registrada, não há Fase 1.**
3. Definir a regra de agregação mínima: nenhuma célula do mapa com menos de
   **5 casos** é exibida com valor; células menores são fundidas ao setor vizinho
   ou suprimidas. Nenhum ponto no endereço exato — calor por área, nunca pino.
4. Registrar neste repositório apenas o desenho e a decisão (autorizado / com
   ajustes / não autorizado), sem nenhum dado de processo.

**Pronto quando:** autorização registrada por escrito, ou o projeto encerrado
aqui com o motivo — o que também é um resultado válido.

### Fase 1 — Inventário e filtro dos processos

Objetivo: saber quantos processos são, onde estão e o que dá para extrair.

1. Na sessão do próprio autor, logada por ele no sistema do TJ (a IA opera o
   navegador dele; **ninguém compartilha senha, token ou certificado** — ver
   `SEGURANCA-E-GOVERNANCA.md`), levantar os filtros disponíveis: classe/assunto
   (medida protetiva de urgência, violência doméstica), comarca, período, situação.
2. Contar o universo do piloto (ex.: últimos 24 meses em Carmópolis) **antes** de
   abrir qualquer processo. Se o universo for grande demais para leitura
   assistida, definir amostra (período menor ou amostragem sistemática) e
   registrar a escolha e o motivo.
3. Testar a extração em **5 processos**: quais campos vêm estruturados (bairro?
   endereço do fato?), quais exigem ler peça, quais peças são digitalizadas sem
   OCR ou borradas. O resultado desse teste dimensiona a Fase 2 — e pode mudá-la.

**Pronto quando:** universo contado, amostra definida (se houver) e relatório do
teste de 5 processos escrito, com o custo real por processo (tempo e leitura).

### Fase 2 — Extração do local do fato

Objetivo: uma tabela bruta, **dentro do ambiente judicial**, com uma linha por
processo: `id interno · data do fato · tipo de violência · relação autor–vítima
(categoria) · bairro/setor do fato · fonte da informação (peça e página) ·
confiança (alta/média/baixa)`.

Regras de leitura (o coração do trabalho):

1. O local válido é o **do fato**, não o da abordagem da PM, não o endereço
   cadastral das partes. Quando as peças divergirem, vale a peça que narra o fato
   (BO/termo de ocorrência, representação, depoimento) — e a divergência é anotada.
2. Peça sem OCR ou borrada: OCR local na máquina do autor; se continuar ilegível,
   o processo entra como `confiança baixa / sem local` e conta na estatística de
   perda — nunca se chuta um bairro.
3. A IA propõe a linha; **o autor confere** cada linha antes de ela valer
   (amostragem de conferência pode ser negociada depois de medida a taxa de erro
   nos primeiros 30).
4. Nada dessa tabela sai do ambiente judicial com identificador. A exportação
   para o mapa é só a **agregação**: `bairro/setor · tipo · período · contagem`.

**Pronto quando:** agregação exportada, com % de perda (sem local / ilegível)
declarada, e conferência registrada.

### Fase 3 — Mapa e confronto com as estatísticas nacionais

1. Mapa de calor por bairro/setor (ferramenta simples e reproduzível: QGIS,
   Kepler.gl ou folha com geometria dos bairros — a entrevista decide com o que
   houver de base cartográfica oficial do município/IBGE).
2. Ao lado do mapa, a tabela de confronto: para cada afirmação nacional relevante
   (renda, relação com o agressor, local do fato — casa da vítima etc., faixa
   etária, raça/cor quando o dado existir e for lícito agregá-lo), o que a
   amostra local mostra, marcada como **[Confere]**, **[Não confere]** ou
   **[Amostra não sustenta]** — com o n ao lado de cada marca.
3. Nenhuma conclusão além da amostra: comarca pequena tem n pequeno; o relatório
   diz o n em toda afirmação.

**Pronto quando:** mapa + tabela de confronto publicados (só dados agregados),
com metodologia e limitações na mesma página.

### Fase 4 — Painel e continuidade

1. O painel do projeto (`PAINEL.md`) acompanha as fases: fila Agora com a próxima
   ação, onde parei, decisões pendentes separadas do trabalho autônomo.
2. Se o piloto funcionar, o plano de expansão (outras comarcas) é uma **nova**
   decisão, com nova autorização — não é continuação automática.
3. Revisão do produto por alguém de fora do projeto (colega de outra comarca ou
   setor de estatística) antes de qualquer divulgação fora do TJ.

## 4. Riscos principais

| Risco | Contramedida (onde) |
|---|---|
| Uso secundário de dado judicial sem autorização | Fase 0 trava tudo; desenho anonimizado desde o dia 1 |
| Identificação de vítima por célula pequena ou ponto exato | Agregação por área, mínimo de 5 casos por célula, sem pinos |
| Endereço da abordagem virar "local do fato" | Regra de leitura da Fase 2, com fonte e confiança por linha |
| Peça sem OCR/borrada inflar erro silencioso | Perda declarada; ilegível nunca é chutado |
| Conclusão maior que a amostra (n pequeno, cifra negra) | Marcas [Confere]/[Não confere]/[Não sustenta] com n; limitações junto do mapa |
| Credencial do autor exposta à IA ou a terceiros | A IA opera a sessão que **ele** abriu; senha/token/certificado nunca são digitados, colados ou compartilhados |
| Sistema do TJ bloquear automação | Volume humano, leitura assistida, sem robô de varredura; a IA trabalha no ritmo do autor, no navegador dele |

## 5. Papéis

- **Autor da ideia (oficial de justiça, TJSE):** dono do projeto e dos dados;
  loga, autoriza acessos na hora, confere as linhas da Fase 2, decide.
- **A IA dele:** entrevista, planeja, opera o navegador **na sessão dele**,
  propõe extrações, mantém o painel e este repositório (só com o plano e os
  agregados), e para em cada trava deste plano.
- **David / Joninho:** origem do método (painel, preferências, formato);
  não têm acesso aos dados nem ao sistema — e não precisam ter.

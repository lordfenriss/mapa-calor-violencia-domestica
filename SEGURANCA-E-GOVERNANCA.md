# Segurança e governança — travas inegociáveis

Este projeto lida com processos judiciais de violência doméstica: entre os dados
mais sensíveis que existem (vítimas identificáveis, endereços, medidas protetivas
em vigor). Estas regras valem antes e acima de qualquer fase do plano.

## 1. Autorização

- O acesso do autor ao sistema do TJ é **funcional**: serve ao trabalho dele.
  Pesquisa, estatística própria ou produto paralelo exigem **autorização
  institucional** (Fase 0 do `PLANO.md`). Sem ela registrada, a IA não acessa,
  não extrai e não agrega nada — nem "só para testar".
- Se a autorização vier com condições (recorte menor, revisão prévia, não
  divulgar), as condições entram neste arquivo e passam a valer como trava.

## 2. Credenciais — nunca

- Senha, token, certificado digital e código de verificação do autor **nunca**
  são digitados, colados, fotografados, ditados ou compartilhados — nem com a
  IA, nem com o David, nem com ninguém.
- O fluxo correto: **o autor loga pessoalmente** na própria máquina e sessão;
  a IA opera o navegador **já logado por ele**, na presença dele, e para quando
  a sessão cai ou pede nova autenticação (quem renova é ele).
- Nenhuma credencial é salva em arquivo, repositório, painel ou memória da IA.

## 3. Dados — o que pode existir onde

| Lugar | O que pode |
|---|---|
| Sistema do TJ / máquina do autor | A tabela bruta da Fase 2, com id interno do processo — e só enquanto durar o trabalho autorizado |
| Este repositório (público) | Plano, método, desenho, decisões de governança e, na Fase 3, **somente tabelas agregadas e o mapa** |
| O painel do projeto | Estado das fases, decisões e próximos passos — nenhum dado de processo |
| Conversas com qualquer IA | Método, dúvidas de procedimento, texto sem identificadores. **Nunca** nome, endereço, número de processo ou trecho de peça de um caso real |

- **Anonimização por desenho:** o produto é agregado por bairro/setor e período.
  Célula com menos de 5 casos não é exibida com valor. Não há pino em endereço,
  não há lista de casos, não há microdado.
- Endereço do fato é usado **transitoriamente** para classificar o bairro/setor
  e não é exportado, fotografado nem copiado para fora do ambiente judicial.
- Se um dado identificado aparecer por engano em qualquer arquivo deste
  repositório: remover, reescrever o histórico se necessário e registrar o
  incidente neste arquivo com data e providência.

## 4. Leitura automatizada — limites

- Sem robô de varredura em massa no sistema do TJ: volume humano, na sessão do
  autor, no ritmo de trabalho dele. Se o sistema sinalizar bloqueio, para-se —
  não se contorna proteção, não se troca de IP, não se insiste.
- A IA propõe; o autor confere o que vale (Fase 2 do plano). Nenhuma linha vira
  dado sem conferência humana enquanto a taxa de erro não for medida.

## 5. Divulgação

- Nada é divulgado fora do TJ (rede social, imprensa, evento) sem a revisão da
  Fase 4 e a cobertura da autorização da Fase 0. Mapa de violência doméstica
  mal comunicado estigmatiza bairro e pode expor vítimas — a comunicação do
  resultado segue o mesmo cuidado do dado.

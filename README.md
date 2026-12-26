# Mapa de Calor da Violência Doméstica e Familiar

**Um mapa, feito a partir dos processos reais, de onde a violência doméstica e familiar
acontece — começando por Carmópolis/SE — para testar no território o que as
estatísticas nacionais afirmam.**

> Projeto em fase de plano. Nenhum dado real de processo, vítima ou agressor entra
> neste repositório, em nenhuma fase. Ver `SEGURANCA-E-GOVERNANCA.md`.

## A ideia

Quem cumpre medidas protetivas de urgência na rua conhece o fato, não só o direito:
faz o afastamento do agressor, ouve as dúvidas ("vou perder meus bens?", "vou poder
ver meus filhos?") e vê, comarca a comarca, um retrato que nem sempre bate com os
relatórios nacionais (Anuário do Fórum Brasileiro de Segurança Pública, IBGE).

Exemplo levantado em curso recente no TJ: a estatística nacional atribui a grande
maioria dos casos a famílias de renda familiar de até 1 salário mínimo; oficiais de
várias comarcas sergipanas relataram o oposto nas suas — em algumas, a maioria dos
cumprimentos é na "região boa" da cidade.

Este projeto transforma essa percepção de campo em dado conferível: um **mapa de
calor por bairro/setor** dos fatos de violência doméstica e familiar (contra a
mulher, a criança e o idoso) registrados em processo, começando por Carmópolis,
com metodologia explícita sobre o que o mapa mostra — e o que ele **não** mostra
(cifra negra, viés de registro, sorteio de mandados).

## Como usar este repositório

| Arquivo | Para quê |
|---|---|
| `CLAUDE.md` | As instruções do projeto para o Claude/IA do autor: travas, método de trabalho e de painel — é lido automaticamente ao abrir o repositório |
| `COMANDO-PARA-IA.md` | **Comece por aqui se você é o autor da ideia:** cole o comando na sua IA e ela conduz tudo, a partir da entrevista |
| `ENTREVISTA.md` | As perguntas que a IA vai fazer, uma a uma, e por que cada bloco importa |
| `PLANO.md` | O plano completo: fases, entregas, critérios de pronto e riscos |
| `PAINEL.md` | A especificação do painel de acompanhamento do projeto (modelo Organizador, adaptado a projeto único) |
| `painel/plano.json` | O plano do projeto já no formato que o painel lê |
| `PREFERENCIAS.md` | As preferências de trabalho e de painel que regem este projeto (método cedido pelo David) |
| `SEGURANCA-E-GOVERNANCA.md` | As travas inegociáveis: autorização institucional, anonimização, LGPD, credenciais |

## A trava que vem antes de tudo

O acesso ao sistema judicial é **funcional** — existe para cumprir o trabalho, não
autoriza, sozinho, usar os processos numa pesquisa. Por isso a **Fase 0 do plano é
governança**: desenhar o piloto anonimizado e agregado (nunca endereço exato, nunca
dado identificado de vítima) e validar a autorização institucional **antes** de
qualquer extração. Sem isso aprovado, o projeto não sai do papel — e essa é uma
decisão de desenho, não um atraso.

## Origem

Ideia de um oficial de justiça do TJSE, registrada em áudio em 26/12/2026 e
organizada por David Issao Fonseca Almeida e seu agente (Joninho/Muse), com o
método de trabalho e de painel do projeto Organizador OS (`lordfenriss/organizador-os`,
privado — os princípios aplicáveis estão destilados em `PAINEL.md` e `PREFERENCIAS.md`).

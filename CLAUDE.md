# Resultados Loot Studios

Contexto próprio deste app. **Não é um protótipo da plataforma:** é a documentação de como as jornadas e pesquisas da Loot Studios foram construídas e o que deram de resultado.

## O que não vale aqui

O `CLAUDE.md` da raiz é carregado junto, mas as regras de protótipo dele **não se aplicam** a esta pasta: fidelidade ao Figma, Design System, tema escuro, paleta vermelha, interface em inglês, header/footer da plataforma, catálogo mock, "trabalhar só no `apps/loot/`" e backup em `_vN-backup/`. Continuam valendo: HTML/CSS simples, abrir por `file://`, sem npm nem bundler.

Não copie nada de `apps/loot/` para cá e não altere os outros apps a partir daqui.

## Objetivo

**Uso pessoal:** é o registro de quem cuida deste app sobre o próprio trabalho (2026-12-16). Não é relatório para o time nem para a liderança. Mesmo assim, escreva supondo que alguém de fora do projeto pode abrir: sem nomes do time e sem informação muito sensível.

Cada projeto conta uma história completa, na mesma ordem, para quem não participou (estrutura revista em 2026-12-24):

| Parte | Pergunta que responde |
|---|---|
| Abertura | A ideia em uma frase (parte principal em `em.d`), 3 ou 4 frases curtas, ficha com período e situação |
| Capa e números | Uma tela e 3 números com data. Pode ser um resultado ruim |
| Contexto | Que produto e que momento, para quem não conhece |
| Problema | Uma frase, depois onde travava, o que pesava para a pessoa e para o negócio, como soubemos |
| Meta e escopo | Qual meta, o que entra, o que ficou de fora |
| Meu papel | O que a autora fez |
| Como foi investigado | A lógica da pesquisa; a tabela de etapas fica recolhida |
| O que a pesquisa mostrou | Título = a descoberta. Até 5 abertas, com a evidência e o limite; o resto recolhido |
| O que foi decidido | O que escolhemos, por que, e o que foi descartado |
| Como ficou | Telas (pode ficar dentro das decisões, se houver rodadas) |
| O que mudou | Comparado com o ponto de partida |
| O que ainda não sei | A dúvida principal; a lista de pendências fica recolhida |
| Fontes | De onde veio cada dado (recolhido) |

Recolher (`<details>`) serve para detalhe, nunca para esconder resultado ruim ou o limite de um dado que está aberto. Só use "eu" para o que consta em "Meu papel".

Pesquisas com usuários (entrevistas, testes de usabilidade, surveys) usam a mesma estrutura. Em "O que mudou" entra o que a pesquisa mudou no produto.

## Estrutura

```
resultados-loot-studios/
├── CLAUDE.md              ← este arquivo
├── README.md              ← como abrir e como adicionar um projeto
├── index.html             ← apresentação e currículo da autora + lista dos projetos (inglês, padrão)
├── pt.html                ← a mesma página em português
├── style.css              ← estilo único para todas as páginas
├── modelo/                ← página em branco para copiar (index.html + pt.html)
└── projetos/<slug>/       ← um projeto por pasta (index.html + pt.html + pasta imagens/, se houver)
```

**Idiomas (pedido da autora, 2026-12-24):** inglês é o padrão (`index.html`) e português é a alternativa (`pt.html`, na mesma pasta, com as mesmas imagens). O link "Português" / "English" no menu troca de versão, e os links internos ficam sempre no mesmo idioma. **Toda mudança de conteúdo entra nas duas versões.** Os nomes das partes acima estão em português; os equivalentes em inglês estão em `modelo/index.html`. Os `id` das seções são iguais nos dois arquivos.

Layout (pedido da autora, 2026-12-24): referências `mahersinjary.com/resume` (título grande, linha do tempo, rótulo à esquerda e conteúdo à direita) e `guilhermesantribe.com` (título que defende uma ideia, números, blocos do problema). Só a estrutura vem deles; textos e identidade são próprios. Antes o layout era só o básico.

- Fontes Instrument Sans e Newsreader (itálico do destaque) pelo Google Fonts; sem internet, cai para a fonte do sistema.
- Linha do tempo do `index.html`: `--i` = mês de início e `--n` = duração em meses, contados de jan/2017 até dez/2026. Em 2027, aumentar o 120 no `style.css` e a lista de anos.
- Cada seção é `.bloco` (`h2` + `.corpo`).

## Regras de conteúdo

1. **Nada inventado.** Todo número, fala ou decisão tem fonte. Sem fonte, vira item em "O que ainda não sei" ou um bloco `.falta` na seção. Nunca preencha para parecer completo.
2. **Separe fato, hipótese e proposta.** Correlação não vira causa. Use os rótulos `Dado`, `Hipótese` e `Proposta` (`.tag`); em inglês, `Data`, `Hypothesis` e `Proposal`.
3. **Número em percentual e com data:** "28%, coleta de 05/11/2026". Contagens de assinantes, contatos, entregas e cliques ficam só na fonte. Amostra pequena é avisada em palavras ("menos de 100 entregas"). Em pesquisa, o número de participantes pode entrar.
4. **Só compare números calculados do mesmo jeito.** Se o método mudou entre duas medições, diga isso em vez de mostrar evolução.
5. **Decisão tem motivo e data.** Se uma decisão foi revista depois, mantenha as duas: a mudança de rumo faz parte da história.
6. **Resultado ruim ou inconclusivo também entra.**
7. **Privacidade:** sem nome, email ou ID de assinante. Participante externo é citado pelo perfil ("assinante há 13 meses, professor"). Pessoas do time nunca são citadas pelo nome, só pela função, e só quando fizer falta. Vale também para nomes em títulos de documentos, falas e imagens. Fonte que contém nomes ou emails é citada pelo título, sem link. Exceção: a apresentação da autora no `index.html` (nome, contato e currículo, do portfólio dela no Notion), a pedido dela em 2026-12-22.
8. **Informação sensível do negócio não entra:** faturamento, MRR, LTV, valor e limite de churn, tamanho da base, desempenho do motor de risco, estratégia interna de preço e desconto. Escreva a direção ou a variação ("acima do limite", "19% menor") e aponte a fonte. Print de painel com valores absolutos não entra. Na dúvida, deixe de fora e pergunte.
9. **Não publicar** (Artifact, Vercel, link) sem pedido explícito.
10. Texto direto e curto, em inglês e em português. Textos de email e de interface e títulos de documentos ficam no idioma original. Fala traduzida é avisada ("translated from Portuguese"). Em inglês, a data tem o mês por extenso ou abreviado ("5 Nov 2026"), nunca só números.

## Como adicionar um projeto

1. Copie `modelo/` para `projetos/<slug>/` (slug curto, kebab-case).
2. Leia as fontes antes de escrever. Preencha só o que elas sustentam.
3. Adicione o cartão em "Projetos" no `index.html` e no `pt.html`, o link em "Outros projetos" das demais páginas (nos dois idiomas) e na tabela abaixo.
4. Liste no fim da resposta as perguntas que só o time sabe responder.

Situação de cada projeto: `Em andamento`, `Aguardando resultado` ou `Concluído`.

## Projetos

| Pasta | Tema | Situação |
|---|---|---|
| `projetos/jornada-de-retencao/` | Fluxo de cancelamento, matriz de ofertas, pausa e emails | Em andamento |
| `projetos/busca/` | Busca da plataforma: tags e sinônimos do catálogo, resultados juntos e testes com assinantes | Em andamento |
| `projetos/play-network-eventos/` | Área de eventos do Malediction (malediction.gg), criada para trazer os eventos do Carde.io para dentro do site | Em andamento |

### Candidatos (a confirmar com Produto)

| Tema | Onde está o material |
|---|---|
| Loot Journey (pesquisa JTBD, nov/2026) | `Discovery/Loot Studios/relatorios/loot-journey-jtbd-apresentacao.html` |
| Assinantes de longa data (58 entrevistas, mai/2026) | Google Docs `Loot_Studios_Long_Term_Users` |
| Experiência de checkout | `Plataforma/Iniciativas/Checkout` |
| Campanhas Black Friday e Holiday Season 2026 | `apps/bf2026/`, `apps/holiday/` |

`Discovery/`, `Malediction/`, `Plataforma/`, `RD Dashboard/` e `Tag Cloud Project/` ficam em `G:\Drives compartilhados\Produto e Plataforma\`, fora deste workspace. São **somente leitura** para este app.

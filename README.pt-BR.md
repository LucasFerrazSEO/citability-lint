[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# citability-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`citability-lint` é uma ferramenta gratuita, de código aberto e de linha
de comando, que audita um texto e aponta o que atrapalha uma passagem de
ser recortada e citada por buscadores com IA: parágrafo fora da banda de
tamanho ideal, abertura com pronome vago, dado numérico sem fonte no mesmo
parágrafo e clichês típicos de texto gerado por IA sem revisão. Roda
inteiramente na sua máquina, e nenhum texto é enviado para servidor
nenhum.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Linter de citabilidade para busca com IA em linha de comando |
| Para quem é | Editores e redatores de conteúdo em português do Brasil e equipes que barram a publicação no CI/CD |
| Problema que resolve | Os buscadores com IA extraem um trecho, não a página inteira, então parágrafo que depende de contexto ou solta número sem fonte tem menos chance de ser citado |
| O que verifica | Tamanho do parágrafo (40 a 170 palavras por padrão), pronome vago na abertura, dado numérico sem fonte no mesmo parágrafo, muletas e clichês de IA, contrações coloquiais (opcional) |
| Entrada | Arquivo `.html`, `.md` ou `.txt` |
| Saída | Relatório no terminal, código de saída 1 com qualquer aviso no modo `--strict` |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente, nenhum texto enviado a servidor |
| Idioma do relatório | Português do Brasil |
| Superfícies relacionadas | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude |
| Limitações | As heurísticas de muletas e de pronomes cobrem só o português do Brasil, e falsos positivos acontecem |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Método e origem](#método-e-origem)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

O Google AI Mode, os AI Overviews, o Gemini, a Perplexity, o ChatGPT e o
Claude não leem a página inteira antes de responder. Eles recortam um
trecho e usam esse trecho como base da resposta ou da citação. Um
parágrafo que depende do parágrafo anterior para fazer sentido, ou que
solta um número sem dizer de onde veio, tem menos chance de virar essa
citação, mesmo que o texto, lido do início ao fim, esteja correto.
`citability-lint` audita exatamente essa característica, parágrafo por
parágrafo.

## O que a ferramenta verifica

1. **Tamanho do parágrafo.** Banda padrão de 40 a 170 palavras (ajustável
   por `--min-words` e `--max-words`). Parágrafo curto demais raramente
   carrega uma ideia completa; parágrafo longo demais mistura ideias e
   perde a passagem específica.
2. **Abertura sem pronome vago.** "isso", "este", "ele" e afins abrindo um
   parágrafo perdem o referente quando o parágrafo é recortado sozinho.
3. **Dado numérico com fonte no mesmo parágrafo.** Percentual, milhar ou
   "X milhões" sem atribuição (fonte, estudo, ano) no mesmo parágrafo não
   é uma passagem citável, é um número solto.
4. **Muletas e clichês de IA.** Lista embutida de expressões comuns em
   texto gerado por IA sem revisão ("é importante notar", "no mundo
   digital em constante evolução", "libere todo o potencial"...),
   extensível por arquivo próprio.

## Requisitos

Python 3.9 ou mais recente. Só biblioteca padrão, sem dependência externa
nenhuma para instalar.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/citability-lint.git
cd citability-lint
```

## Uso

**1. Rode a ferramenta apontando para o arquivo que quer auditar.**

```bash
python citability_lint.py meu-artigo.html
```

Funciona com `.html`, `.md` ou `.txt`. Em HTML, a ferramenta lê o texto de
dentro de cada `<p>`; em markdown e texto puro, divide por linha em branco.

**2. Leia o relatório.** Um exemplo de saída real:

```
=== citability-lint: meu-artigo.html ===
3 parágrafo(s) | OK 2 | ATENÇÃO 4

  ATENÇÃO  parágrafo 1: abre com pronome vago ("isso") — nomear a entidade
  ATENÇÃO  parágrafo 1: muleta/clichê encontrado: hoje em dia
  ATENÇÃO  parágrafo 3: 38 palavras (abaixo de 40)
  ATENÇÃO  parágrafo 3: muleta/clichê encontrado: é importante notar

(Checagem mecânica. Leitura humana e evidência real continuam manuais.)
```

Cada linha de ATENÇÃO diz o parágrafo, o problema e, quando cabe, o trecho
exato encontrado.

**3. Ajuste a banda de tamanho**, se seu formato editorial for diferente.

```bash
python citability_lint.py post.md --min-words 40 --max-words 170
```

**4. Adicione suas próprias muletas.** Crie um `.txt` com uma expressão
por linha e aponte com `--termos-extra`.

```bash
python citability_lint.py artigo.html --termos-extra minhas-muletas.txt
```

**5. Também quer pegar contração coloquial em pt-BR** (`num`, `numa`,
`pra`, `pro`...)? Use `--sem-contracoes`.

```bash
python citability_lint.py texto.txt --sem-contracoes
```

**6. Use em CI/CD**, bloqueando publicação de texto fora do padrão.

```bash
python citability_lint.py artigo.html --strict   # código de saída 1 se houver ATENÇÃO
```

Com `--strict`, o código de saída é 1 se houver qualquer ATENÇÃO; sem ele,
a ferramenta só relata.

## Perguntas frequentes

**citability-lint é realmente grátis?**
Sim, código aberto sob licença MIT, sem cadastro, sem limite de uso.

**Preciso de internet para usar?**
Não. A ferramenta só lê o arquivo local que você passar; nenhum dado sai
da sua máquina.

**Funciona em português e em outro idioma?**
As heurísticas de muleta e pronome vago são específicas de português
brasileiro. A checagem de tamanho de parágrafo funciona em qualquer
idioma. A checagem de dado sem fonte só reconhece a atribuição por
palavras em português (como "segundo", "fonte", "estudo") e por uma lista
fixa de nomes (IBGE, Gartner, Semrush e outros), então um número com fonte
em outro idioma ainda pode ser apontado.

**A ferramenta garante que meu texto vai ser citado por uma IA?**
Não, e nenhuma ferramenta garante isso. `citability-lint` reduz o atrito
mecânico que atrapalha a citação; não controla o que cada IA decide citar.

## Limitações

Cobre só português brasileiro nas heurísticas de muleta e pronome. Falso
positivo existe: um parágrafo curto de definição direta ou uma citação
entre aspas pode estar correto mesmo fora da banda de tamanho. Trate o
resultado como sinal, não como veredito final.

## Método e origem

As heurísticas vêm de um script de auditoria interno usado desde 2026 no
processo editorial de [lucasferrazseo.com](https://lucasferrazseo.com),
generalizado aqui para uso público, sem nenhuma regra específica de site
ou CMS.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é citação por IA?](https://lucasferrazseo.com/glossario/citacao-por-ia/) (verbete do glossário da Lucas Ferraz SEO): quando a IA usa uma página como fonte da resposta, a diferença para menção e como medir.
- [Chunking de conteúdo para IA sem fatiar o texto](https://lucasferraz.com/blog/passagem-citavel-e-chunking/) (artigo no lucasferraz.com): por que a passagem que se sustenta sozinha importa mais do que fatiar o texto para a IA.
- [Como o ChatGPT escolhe fontes segundo a OpenAI](https://lucasferraz.com/blog/como-o-chatgpt-escolhe-fontes/) (artigo no lucasferraz.com): o que a OpenAI documenta sobre reescrita de consulta, provedores de busca e OAI-SearchBot, e o que ainda é inferência.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que confere se o primeiro parágrafo de cada seção se sustenta sozinho quando uma IA o extrai.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que aponta seis construções estruturais comuns em texto em português gerado por máquina.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que confere a hierarquia de headings: H1 único, sem nível pulado, sem heading vazio.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que roda verificações de GEO de código aberto nos pull requests.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rodadas de citação em IA e calcula o share of voice por marca.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/citability-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).

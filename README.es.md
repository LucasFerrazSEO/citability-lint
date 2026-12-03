[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# citability-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`citability-lint` es una herramienta de línea de comandos gratuita y de
código abierto que audita un texto y señala lo que impide que un pasaje sea
extraído y citado por los buscadores con IA: párrafos fuera de la franja de
longitud ideal, párrafos que empiezan con un pronombre vago, datos
numéricos sin fuente en el mismo párrafo y frases típicas de texto generado
por IA sin editar. Se ejecuta por completo en tu máquina y ningún texto se
envía a ningún servidor.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

Las heurísticas de frases de relleno y de pronombres vagos son específicas
del portugués de Brasil, y la herramienta imprime su informe en portugués
de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Linter de citabilidad para búsqueda con IA en línea de comandos |
| Para quién es | Editores y redactores de contenido en portugués de Brasil y equipos que bloquean la publicación en CI/CD |
| Problema que resuelve | Los buscadores con IA extraen un fragmento, no la página entera, así que un párrafo que depende del contexto o suelta un número sin fuente tiene menos probabilidad de ser citado |
| Qué verifica | Longitud del párrafo (40 a 170 palabras por defecto), pronombre vago al inicio, dato numérico sin fuente en el mismo párrafo, muletillas y clichés de IA, contracciones coloquiales (opcional) |
| Entrada | Archivo `.html`, `.md` o `.txt` |
| Salida | Informe en la terminal, código de salida 1 ante cualquier advertencia con `--strict` |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, ningún texto se envía a un servidor |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude |
| Limitaciones | Las heurísticas de muletillas y pronombres solo cubren portugués de Brasil, y hay falsos positivos |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT y Claude no leen
una página entera antes de responder. Extraen un pasaje y lo usan como base
de la respuesta o de la cita. Un párrafo que necesita del párrafo anterior
para tener sentido, o que suelta un número sin decir de dónde salió, tiene
menos probabilidades de convertirse en esa cita, aunque el texto sea
correcto leído de principio a fin. `citability-lint` audita exactamente
eso, párrafo por párrafo.

## Qué verifica

1. **Longitud del párrafo.** La franja por defecto es de 40 a 170 palabras
   (ajustable con `--min-words` y `--max-words`). Un párrafo demasiado
   corto rara vez lleva una idea completa. Uno demasiado largo mezcla ideas
   y pierde el pasaje específico.
2. **Sin pronombre vago al inicio.** Palabras portuguesas como "isso",
   "este" o "ele" al abrir un párrafo pierden su referente cuando el
   párrafo se extrae solo.
3. **Datos numéricos con fuente en el mismo párrafo.** Un porcentaje, una
   cifra de miles o "X milhões" sin atribución (fuente, estudio, año) en el
   mismo párrafo no es un pasaje citable, es un número suelto.
4. **Frases de relleno y clichés de IA.** Una lista incorporada de
   expresiones comunes en texto en portugués generado por IA sin editar
   ("é importante notar", "no mundo digital em constante evolução", "libere
   todo o potencial"...), que puedes ampliar con tu propio archivo.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/citability-lint.git
cd citability-lint
```

## Uso

**1. Ejecuta la herramienta sobre el archivo que quieres auditar.**

```bash
python citability_lint.py meu-artigo.html
```

Funciona con `.html`, `.md` y `.txt`. En HTML, la herramienta lee el texto
dentro de cada `<p>`. En Markdown y texto plano, separa los párrafos por
líneas en blanco.

**2. Lee el informe.** Ejemplo de salida real (la herramienta imprime su
informe en portugués de Brasil):

```
=== citability-lint: meu-artigo.html ===
3 parágrafo(s) | OK 2 | ATENÇÃO 4

  ATENÇÃO  parágrafo 1: abre com pronome vago ("isso") — nomear a entidade
  ATENÇÃO  parágrafo 1: muleta/clichê encontrado: hoje em dia
  ATENÇÃO  parágrafo 3: 38 palavras (abaixo de 40)
  ATENÇÃO  parágrafo 3: muleta/clichê encontrado: é importante notar

(Checagem mecânica. Leitura humana e evidência real continuam manuais.)
```

Cada línea ATENÇÃO (advertencia) indica el párrafo, el problema y, cuando
corresponde, la frase exacta encontrada.

**3. Ajusta la franja de longitud** si tu formato editorial es distinto.

```bash
python citability_lint.py post.md --min-words 40 --max-words 170
```

**4. Agrega tus propias frases de relleno.** Crea un archivo `.txt` con una
frase por línea y pásalo con `--termos-extra`.

```bash
python citability_lint.py artigo.html --termos-extra minhas-muletas.txt
```

**5. Detecta también las contracciones coloquiales del portugués de
Brasil** (`num`, `numa`, `pra`, `pro`...).

```bash
python citability_lint.py texto.txt --sem-contracoes
```

**6. Úsala en CI/CD** para bloquear la publicación de textos que no pasan
las verificaciones.

```bash
python citability_lint.py artigo.html --strict   # código de saída 1 se houver ATENÇÃO
```

Con `--strict`, el código de salida es 1 cuando hay alguna advertencia. Sin
él, la herramienta solo informa.

## Preguntas frecuentes

**¿citability-lint es realmente gratuito?**
Sí. Es de código abierto con licencia MIT, sin registro y sin límite de
uso.

**¿Necesito conexión a internet?**
No. La herramienta solo lee el archivo local que le pasas. Ningún dato sale
de tu máquina.

**¿Funciona en portugués y en otros idiomas?**
Las heurísticas de frases de relleno y de pronombres vagos son específicas
del portugués de Brasil. La verificación de longitud de párrafo funciona en
cualquier idioma. La verificación de números sin fuente reconoce la
atribución solo mediante palabras portuguesas (como "segundo", "fonte",
"estudo") y una lista fija de nombres (IBGE, Gartner, Semrush y otros), así
que un número con fuente en otro idioma puede seguir siendo señalado.

**¿La herramienta garantiza que una IA citará mi texto?**
No, y ninguna herramienta puede garantizarlo. `citability-lint` reduce la
fricción mecánica que dificulta la cita. No controla lo que cada IA decide
citar.

## Limitaciones

Las heurísticas de frases de relleno y de pronombres cubren solo el
portugués de Brasil. Hay falsos positivos: una definición corta y directa o
una cita textual pueden estar bien aunque queden fuera de la franja de
longitud. Trata el resultado como una señal, no como un veredicto final.

## Metodología

Las heurísticas provienen de un script interno de auditoría usado desde
2026 en el proceso editorial de
[lucasferrazseo.com](https://lucasferrazseo.com), generalizado aquí para
uso público, sin reglas específicas del sitio ni de ningún CMS.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é citação por IA?](https://lucasferrazseo.com/glossario/citacao-por-ia/) (entrada del glosario de Lucas Ferraz SEO): cuándo la IA usa una página como fuente de la respuesta, en qué se diferencia de una mención y cómo medirlo.
- [Chunking de conteúdo para IA sem fatiar o texto](https://lucasferraz.com/blog/passagem-citavel-e-chunking/) (artículo en lucasferraz.com): por qué un pasaje que se sostiene por sí solo importa más que trocear el texto para la IA.
- [Como o ChatGPT escolhe fontes segundo a OpenAI](https://lucasferraz.com/blog/como-o-chatgpt-escolhe-fontes/) (artículo en lucasferraz.com): lo que OpenAI documenta sobre la reescritura de consultas, los proveedores de búsqueda y OAI-SearchBot, y lo que todavía es inferencia.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que comprueba si el primer párrafo de cada sección se sostiene solo cuando una IA lo extrae.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que señala seis construcciones estructurales comunes en textos en portugués generados por máquina.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que ejecuta verificaciones de GEO de código abierto en los pull requests.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rondas de citación en IA y calcula el share of voice por marca.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/citability-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).

# book-historical-rigor

> Claude Code / Claude Agent SDK skill that applies historical fact-verification methodology when presenting information extracted from books in your own projects (websites, essays, technical documentation, presentations, blog posts, articles, talks).

## What this skill does

Books — even academic ones — do not go through systematic fact-checking the way peer-reviewed journals do. When you present information from a book without verifying it, you inherit the book's errors under your own name. This skill provides a 10-protocol methodology to verify, attribute, and present historical information with epistemic honesty.

**Companion skill**: `book-eval` evaluates whether a book is worth reading. `book-historical-rigor` (this one) helps you present information you've extracted from a book without inheriting errors.

## When this skill triggers

Examples of phrases or contexts that should invoke it:

- "Voy a citar X libro en mi proyecto"
- "Estoy escribiendo sobre [tema histórico] basado en [autor]"
- "Cómo presento esto sin equivocarme"
- "Qué tan rigurosamente puedo afirmar X"
- "Estoy haciendo un proyecto basado en este libro"
- "Voy a escribir un capítulo de mi sitio web sobre [tema] basado en [autor]"
- "Tengo varios libros sobre [campo] y quiero hacer una síntesis"
- "Documentación de una tradición / práctica cultural / proceso histórico basado en literatura"

It does NOT apply to:
- Evaluating whether a book is worth reading (that's `book-eval`)
- Fiction, novels, poetry
- Decorative quotes or aphorisms without historical pretension

## The 10 protocols

1. **Triangulation of sources** — three independent axes (objects/iconography/testimonies) per claim
2. **Systematic source contrast** — never trust a single source; document contradictions rather than averaging
3. **Reading archival silence** — what's NOT in the documentation is data too
4. **Rhetorical epistemic honesty** — mark every claim as direct evidence / reasonable inference / speculative hypothesis
5. **Concrete economic causal chain** — when something disappears, name the specific causal links, not "modernity"
6. **Re-examining pioneers with suspicion** — pioneers' founding claims are usually oversimplified
7. **Looking for the parallel archive** — where something was produced isn't always where it's preserved
8. **Distinguishing survival from reconstruction** — a "tradition" with 30+ years of undocumented gap is a 20th-century reconstruction
9. **Accumulating case studies before synthesis** — the master index emerges from cases, not vice versa
10. **Retrospective method in source-poor fields** — when material is scarce, anchoring from the present backwards is legitimate if declared

## Origin

This methodology was distilled from a deep reading of the two foundational ethnomusicological works on Peruvian music:

- Bolaños, C., Iturriaga, E., Estenssoro, J.C., Quezada, J., Pinilla, E., Romero, R.R. (2007). *La música en el Perú* (2nd ed.). Fondo Editorial Filarmonía.
- Romero, R.R. (ed.) (2002). *Sonidos Andinos: una antología de la música campesina del Perú*. PUCP / Instituto Riva-Agüero / Centro de Etnomusicología Andina.

The methodology emerges from observing how five different specialists (Bolaños on prehispanic music, Quezada on the viceroyalty, Iturriaga and Estenssoro on the 19th century, Pinilla on the 20th century, and Romero on traditional and popular music) handle source verification in a field full of contradictions, gaps, and revisionable claims.

The protocols are general and apply equally to ethnomusicology, cybersecurity research, open source project history, product documentation, technical reports, biographies, or any case where one presents information extracted from books in one's own work.

## Structure

```
book-historical-rigor/
├── SKILL.md                                       # Main skill definition
├── README.md                                      # This file
├── LICENSE
├── references/
│   ├── 01-triangulacion.md                        # Protocol 1
│   ├── 02-contraste-fuentes.md                    # Protocol 2
│   ├── 03-silencio-archivistico.md                # Protocol 3
│   ├── 04-probidad-epistemica.md                  # Protocol 4
│   ├── 05-cadena-causal.md                        # Protocol 5
│   ├── 06-pioneros.md                             # Protocol 6
│   ├── 07-archivo-paralelo.md                     # Protocol 7
│   ├── 08-supervivencia-reconstruccion.md         # Protocol 8
│   ├── 09-casos-acumulativos.md                   # Protocol 9
│   ├── 10-metodo-retrospectivo.md                 # Protocol 10
│   └── casos-fundadores.md                        # 6 founding cases
└── templates/
    ├── ficha-verificacion.md                      # Single-claim verification sheet
    ├── presentacion-bloque.md                     # Information block template
    ├── documento-rigoroso.md                      # Full document template
    └── triangulacion.md                           # Triangulation tracking table
```

## Installation

### As a Claude Code user-level skill

Clone the repo into your Claude skills folder:

```bash
git clone https://github.com/Herrius/book-historical-rigor ~/.claude/skills/book-historical-rigor
```

The skill is then automatically available to Claude Code sessions.

### As a project-level skill

```bash
mkdir -p .claude/skills/
git clone https://github.com/Herrius/book-historical-rigor .claude/skills/book-historical-rigor
```

### As a plugin

If using the Claude plugin system, add it as a plugin via the plugin manifest.

## Language

The skill is written primarily in Spanish (origin: Peruvian musicological corpus). All triggers, examples, and templates are in Spanish. The methodology itself is universal and translatable. English translation of the SKILL.md is on the roadmap.

## Author and license

Created by [Enrique Ubaldo](https://github.com/Herrius) as part of his personal AI infrastructure (PAI).

Released under the MIT License — see `LICENSE`.

## Versioning

- **v1.0** (2026-05-19) — Initial release. 10 protocols, 4 templates, 6 founding cases.

## Contributing

This skill is a personal infrastructure artifact, but contributions are welcome:

- Issues for missing cases, methodological gaps, or unclear protocols
- Pull requests for additional founding cases from other fields (cybersecurity, open source history, etc.)
- Translations to other languages
- Real-world usage reports

## Related skills

- [`book-eval`](https://github.com/Herrius/book-eval) — Evaluate whether a book is worth reading (the companion skill)
- [`opus-optimizer`](https://github.com/Herrius/opus-optimizer) — Optimize ambiguous prompts

## Acknowledgments

This methodology would not exist without the rigorous work of César Bolaños, José Quezada Macchiavello, Enrique Iturriaga, Juan Carlos Estenssoro, Enrique Pinilla, and Raúl R. Romero, whose handling of Peruvian musical history showed the protocols in action. The skill systematizes what they practiced.

Particular debt to Raúl R. Romero (Director of the Instituto de Etnomusicología, PUCP) and to José María Arguedas, whose principle "from the magical to the popular, from the local link to the national" is the conceptual backbone of protocols 5 and 8.

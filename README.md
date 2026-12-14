# Emergent Ontology

Build source-grounded knowledge graphs with ontologies that emerge from your resources.

## Introduction

This skill guides an agent in constructing an [RDF](https://www.w3.org/RDF/) graph whose vocabulary and
organization emerge from specified resources. It uses [Turtle](https://www.w3.org/TR/turtle/) format for serialization. The graph links to supporting files or URLs instead of embedding their full contents. It can be read into context manually or loaded through an
agent’s instruction-file mechanism. Packaged Python tools validate its structure and
optionally generate an offline HTML visualization.

The motivation for this skill is to explore how making relationships explicit as a
graph in context influences a large language model’s reasoning about a corpus of
knowledge. The
[working hypotheses](docs/working-hypotheses.md) document discusses questions guiding the
development of this skill.

### Ontology characteristics

The skill guides agents in constructing a knowledge graph with the following characteristics:

- **Emergent:** Concepts, properties, and relationships develop from the material.
- **Connected:** Concepts form a connected graph; intermediary nodes may be used where needed.
- **Definitions first:** RDF Schema defines introduced vocabulary before use where practical.
- **Inferred relationships:** Inferences are distinguished from directly supported statements.
- **Source-linked:** Descriptions capture meaning; links provide supporting detail.
- **Internally meaningful:** Nodes can be explained within the graph, without external links.
- **Single or modular:** Use one Turtle file or a catalog of related graph modules.

## Use cases

Resulting graphs may be used in a wide range of applications including:

- **APIs and languages:** Map functions, types, constraints, and interactions,
  with links to reference documentation.
- **Codebases:** Represent components, dependencies, and design relationships
  to support navigation, debugging, and planning changes.
- **Research materials:** Connect concepts and evidence across papers, books,
  or technical documents.
- **Project knowledge:** Organize decisions, requirements, and supporting
  materials into a graph an agent can consult.

## Choose your agent

- [Codex installation and usage](docs/codex.md)
- [Claude Code installation and usage](docs/claude-code.md)
- [OpenCode installation and usage](docs/opencode.md)

All packages follow the [Agent Skills
specification](https://agentskills.io/specification) and share identical validation and
export scripts and runtime requirements.

### What's included

Each skill package contains these components:

| Component                              | Purpose                                                           |
| -------------------------------------- | ----------------------------------------------------------------- |
| `SKILL.md`                             | Instructions for creating, updating, and visualizing a graph      |
| `references/construction-template.md`  | Prompt template for graph construction                            |
| `references/update-graph.md`           | Guidance for revising existing single or modular graphs           |
| `references/modular-graphs.md`         | Instructions for optional catalog and module construction         |
| `references/visualization-template.md` | Prompt template for a separate visualization task                 |
| `references/visualization-tools.md`    | Guidance for running the Python tools                             |
| `scripts/`                             | Python tools for reading, validating, and exporting Turtle graphs |
| `requirements.txt`                     | RDFLib and ttl-explorer runtime dependencies                      |
| `LICENSE`                              | License for the skill package                                     |

## Development

This is an agent-managed project. Development tools and instructions are in [dev/](dev/).

## License

This project is licensed under the [MIT License](LICENSE).

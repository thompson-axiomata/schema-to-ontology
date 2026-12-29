# schema-to-ontology

Map six synthetic asset records from two CSV schemas into RDF, quarantine two ambiguous rows and query the result, with reproducible SHACL checks.

## Ontology documentation

<p align="center"><a href="https://thompson-axiomata.github.io/schema-to-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/schema-to-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Schema-to-Ontology Teaching Example, vocabulary"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/schema-to-ontology/) · 4 classes, 3 properties |
| **Persistent IRI** | <https://example.org/evidence/> (teaching namespace, not resolvable) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/schema> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/schema/> |
| **License** | [MIT (project repository)](https://github.com/thompson-axiomata/schema-to-ontology/blob/main/LICENSE.txt) |

## Run

Python 3.10 or newer, in a fresh virtual environment:

```
python -m pip install -r requirements.txt
python reproduce.py
```

Results are written to `actual/` and checked against `expected/`. The run exits with an error if a check fails. A passing run prints:

```
{"input_rows": 6, "accepted_rows": 4, "quarantined_rows": 2, "distinct_assets": 3, "operational_assets": 2, "mapped_graph_conforms": true, "missing_site_conforms": false}
```

## Read more

- Walkthrough: https://thompsonaxiomata.com/resources/schema-to-ontology
- Docs: https://thompsonaxiomata.com/docs/ontology/validation-shacl
- Learn: https://learn.thompsonaxiomata.com/tracks/ontologies-and-knowledge-graphs/shacl-and-sparql-basics/

All data is invented for teaching. Scope, limits and provenance are in [README.txt](README.txt). MIT licensed; see [LICENSE.txt](LICENSE.txt).

<a href="https://thompsonaxiomata.com/"><img src="https://raw.githubusercontent.com/thompson-axiomata/w3id-publisher/main/.github/brand-mark.svg" width="26" alt="Thompson Axiomata logo"></a> Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/).

## Verify saved results

After running `python reproduce.py`, run `python -m unittest -v` from the repository root. The tests compare the JSON outputs and the RDF graph by meaning, ignoring triple order and blank node labels against [the expected outputs](expected/). The runner checks SHACL outcomes separately because diagnostic wording can vary.

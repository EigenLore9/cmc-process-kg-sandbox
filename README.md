# cmc-process-kg-sandbox
This repository is an exploratory knowledge graph sandbox to understand document flows and process handoffs across the pharmaceutical development lifecycle.
It is intended as a learning and prototyping space, inspired by community efforts such as the Pistoia Alliance Pharmaceutical CMC Process Ontology.
The goal is to better understand how existing standards and ontologies (e.g., IDMP-O and related models) may support internal knowledge graph applications.

# Pharmaceutical CMC Stage-Gate Knowledge Graph Prototype

A Knowledge Graph prototype attempting to demonstrate how CMC drug product 
development documentation can be modelled, queried, and managed using 
semantic web standards.

## Domain
CMC drug product development — 12 stage gates, 11 functional areas, 
20+ document deliverables (currently built to cover) across the product lifecycle.

## Ontology Alignment
| Concept | Term Used | Source Ontology |
|---|---|---|
| Drug Product | idmp-mprd:PharmaceuticalProduct | Pistoia Alliance IDMP-O v1.4.0 |
| Functional Area | cmns-org:OrganizationalSubUnit | OMG Commons Organizations |
| Functional Area | org:OrganizationalUnit | W3C ORG Ontology |
| Document/Deliverable | prov:Entity | W3C PROV-O |
| Stage Gate | :StageGate (own namespace) | Future alignment: Pistoia CMC Process Ontology |

## Competency Questions
1. What stage is each compound currently at?
2. Which documents does each compound need right now, and who owns them?
3. Which documents require coordination across multiple functional areas?
4. How many documents does each functional area own across the whole lifecycle?

## Tools
- GraphDB Free (Ontotext) — triple store and SPARQL endpoint
- SPARQL for querying
- Excalidraw for schema diagram

## Status
Prototype — built as a capstone 
Next step: align StageGate to Pistoia Alliance CMC Process Ontology 
once access is granted.

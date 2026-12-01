# Methods and interpretation: R06 (568 mouse strains)

## Study scope
This dataset records the union of 568 RIKEN BioResource Research Center (BRC) mouse-strain IDs retrieved by three complementary candidate-discovery approaches for type 2 diabetes (T2D). The method-membership columns are binary (1 = retrieved, 0 = not retrieved). A strain can be retrieved by multiple approaches.

- **Explicit KG**: an explicit knowledge-graph search route, with LLM assistance for interpreting and organizing retrieved candidates (142 strain IDs).
- **KGE**: six knowledge-graph embedding methods, each contributing Top 50 ranked positions before deduplication (300 rank slots; 268 unique strain IDs).
- **MCP**: LLM-assisted access to knowledge-graph tools through TogoMCP, with a separate retrieval procedure from the other two approaches (310 strain IDs).

The union is 568 unique strain IDs; method counts must not be added to infer the union because of overlap. The full prompts, KG snapshots, training hyperparameters and individual run logs are not part of this data-only dataset; the five-column table alone is insufficient to reproduce upstream searches. Different source coverage and search paths may contribute to method differences, but this dataset does not establish a controlled causal attribution.

## ABCU V02 biological evidence classification
An identical biological evidence rubric was applied to candidates from all three approaches, considering direct glucose/insulin phenotypes, the reported experimental mouse, its relationship to the BRC-distributed strain/allele, and indirect biological evidence.

- **A**: direct published glucose/insulin experimental phenotype, with verified experimental-versus-distributed strain identity.
- **B**: direct published glucose/insulin experimental phenotype and credible relationship to the distributed resource, but distributed-strain/allele identity is not verified.
- **C**: specific traceable indirect or mechanistic T2D-related evidence, without qualifying direct experimental evidence for A/B.
- **U**: the reviewed sources do not meet A/B/C criteria; not evidence of biological irrelevance.
- **HOLD** is a verification-process status, not a fifth ABCU grade.

The R06 values are retained from the versioned science assessment. The 568-strain R06 set includes 546 shared strain IDs whose prior scientific grades were retained and 22 newly considered R06-only IDs. Historical revisions are retained in the private scientific provenance; no grading was recalculated in preparing this public extraction.

## Data provenance and limits
The 568-row five-column data file is a byte-for-byte copy of the previously created minimal R06 extraction, checked against the fixed R06 scientific source. The associated pointer file is a deliberately restricted extraction of recorded identifiers and external URLs. Semicolon-delimited identifiers/URLs may refer to more than one record. URLs are *recorded leads*, not independently validated evidence that the cited article performed the claimed assay on the identical distributed strain/allele.

Recorded structured PMID: 327 strains. Recorded external source URLs in the paper/source pointer field: 337 strains. Neither recorded: 229 strains. A missing pointer does not establish that no relevant paper exists. Some source links point to databases/annotations rather than original articles. The per-strain biological interpretation, allele context, treatment, background and effect direction require scientific examination beyond the public minimal table.

These ABCU grades evaluate available T2D-related biological evidence and do **not** prove experimental suitability, causality, model validity or predictive accuracy. Grade overlap between discovery methods does not constitute independent experimental replication. Researchers must review the source publications, distributed allele and model conditions before selecting experimental strains. This work reports T2D and requires additional disease settings to evaluate generalizability.

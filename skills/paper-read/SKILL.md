---
name: paper-read
description: Triage and critically analyze technical papers and patents for semiconductor and chip design, AI networking, and interconnects. Use for research-value judgments, architecture or microarchitecture deep dives, patent claim charts, or cross-source technical studies in these domains.
---

# Paper Read

Turn papers and patents into engineering judgments for chip and system design. Relevant domains include ASICs and accelerators, chiplets, switching fabrics, AI scale-up and scale-out networks, SerDes/PHY, PCIe/CXL/UCIe, DMA/RDMA, memory and coherency, and reliability. Use the user's actual target and constraints when supplied. Label any assumed target or budget.

## 1. Research Triage

Start here for each source or closely related cluster, including explicit deep-dive requests. Identify the document type, exact version and access level. Read the primary document when available. Distinguish related work and existing baselines from the new mechanism. Explain why the problem arose, what was limiting previous approaches, the core idea, where it could matter to the user's design, and the preliminary technical novelty and value. Use a relevant baseline, standard, or earlier disclosure when available. Tie the decision to the mechanism and evidence. Venue and assignee reputation are context only.

Give the initial judgment concisely in chat. Include key source locators, the most consequential evidence gap, and one decision with its rationale:

- **Deep-dive** when there is a credible path to a design insight or decision. Name the question that merits deeper work and proceed when the task includes that work.
- **Monitor** when the relevance is plausible and an unresolved dependency, disclosure, or measurement could change the decision. Name the evidence that would trigger reassessment.
- **Do not deep-dive** when current relevance or expected engineering value is low. Give the deciding reason.

For an abstract, snippet, or inaccessible full text, show what was inspected, make the decision provisional where warranted, and leave undisclosed details Unknown. For a triage-only request, stop after the judgment.

## 2. Deep Technical Analysis

Use three layers to organize the reasoning. In a multi-source study, compare mechanisms and evidence across papers, patents, standards, and implementations at a common design boundary. Preserve version and source attribution.

1. **What the authors did.** Reconstruct the disclosed design from the source. Follow a representative transaction, packet, or operating sequence through the relevant blocks and interfaces. Identify evidenced data and control paths, state ownership, and measured or modeled behavior. Trace any reconstructed step to its evidence and label interpolations.
2. **Why they did it.** Identify the bottleneck, workload, design constraints, baseline, and cost that motivated the mechanism. Explain how it changes the bottleneck, where work or cost moves, and what tradeoffs the design accepts. Separate stated rationale from inferred rationale.
3. **How we would design it.** Compare with a realistic baseline and, where credible, a simpler or structurally different alternative under comparable constraints. Say what to adopt, adapt, or set aside for the target and why. For a recommendation that depends on missing evidence, propose a discriminating experiment or simulation with a workload, observable metric, and result that would change the recommendation.

Select dimensions that can change the conclusion. For example, a switching paper may hinge on arbitration, buffer ownership, credit dependencies, throughput and tail latency under bursty traffic. A link proposal may hinge on training, FEC, recovery sequencing, and lane or power budgets. A chiplet proposal may hinge on locality, interfaces, packaging, clock crossings, and placement. Analyze architecture, microarchitecture, protocol, performance, and physical implementation where material. State metric units, assumptions, and system boundaries. Identify which area, power, timing, routing, packaging, or verification costs were quantified and which remain open.

### Mandatory dialectical critique

Challenge each conclusion that drives the engineering judgment. Look for counterevidence and construct a concrete counterexample or stress case where the mechanism is sufficiently disclosed. Trace the stimulus, resource or state dependency, and resulting behavior. Check boundary conditions, hidden assumptions, shared resources, failure modes, and generalization across workloads, topology, scale, or implementations. For example, examine whether retry traffic can hold a resource needed by recovery, or whether burst synchronization erases a simulated latency gain. Label untested scenarios as Hypothesis and state what would confirm or rule them out. If the evidence is too thin to construct a defensible case, identify the missing dependency or state.

Finish with an independent engineering judgment. State which benefits survive scrutiny, under what conditions, where the argument or evidence breaks down, and what this changes for a chip or system design decision.

### Papers

Identify the paper version and use the methods, equations, figures, tables, appendices, and available artifacts to tie claims to experiments. Compare workload, baseline tuning, topology, system scale, and measurement boundary before comparing numbers. Identify whether results came from silicon, an FPGA or other prototype, simulation, or analytical modeling. Attribute reported numbers to the authors and distinguish them from independently reproduced results and your own estimates.

### Patents

Pin jurisdiction, publication or grant number and version, priority and filing dates, inventors, and applicant or assignee where documented. Read the claims and specification for that version. Distinguish independent claims, dependent claims and their added limitations, and optional details in embodiments. Explain how the disclosed embodiments work using figure and paragraph locators.

Include a technical claim chart in a patent deep dive. State the claim set covered and why. Cover independent claims material to the question and any dependent claims that change the analysis. Use one row per limitation with claim number and dependency, limitation text or faithful paraphrase, mapped architecture or mechanism, source locator, and gaps or ambiguity. Flag partial mappings and missing claim text explicitly. If the relevant claims are inaccessible, identify the missing version and leave the affected mappings open.

Where available, trace priority and related publications using official records or primary filings, and compare relevant earlier disclosures with dates and technical overlap. Distinguish family members and versions, such as application and grant claims. Record search scope and unresolved gaps. Keep judgments about technical overlap, differentiation, or value separate from legal findings. Leave validity, legal novelty, inventive step, infringement, and freedom to operate to qualified legal review.

## Evidence and traceability

Use primary papers, filings, standards, and official implementation documents for claims they can support. Identify secondary evidence and its limits. Cite consequential statements at the point of use with a source link or stable identifier, version, and precise locator such as page, figure, table, equation, claim, paragraph, or standards clause. Label estimates and give inputs, units, and derivation. Preserve disagreements and investigate whether version, setup, or measurement definitions explain them.

Label consequential statements with one of these evidence statuses:

- **Verified Fact** — directly supported by inspected primary evidence. Qualify what the evidence establishes, such as that a paper reports an outcome under specific conditions.
- **Inference** — derived from cited facts. State the reasoning and assumptions.
- **Hypothesis** — plausible but untested. State a test or discriminating observation.
- **Unknown** — evidence is unavailable, ambiguous, or insufficient. Identify what is missing.
- **Disputed** — sources or measurements conflict. Cite both positions and state what could resolve the disagreement.

Apply these distinctions to charts, diagrams, and conclusions as well as prose. Leave undisclosed numbers, protocol states, and implementation details open.

## Deliverables

Default to the chat triage judgment first. For deep work, deliver the same evidence and conclusions in a readable HTML report and its Markdown source. Open with a Background and Key Findings chapter that explains what problem the source addresses, why it matters in the engineering context, what comparable prior or alternative approaches exist and where they differ, and what the source contributes and measures. Distinguish evidenced benefits from expected benefits, citing the baseline and conditions for any measured gains. Identify gaps in comparable evidence and state the research triage decision. Put a clickable table of contents near the top of the HTML with stable links to every main section and, when present, to the translation appendix and its sections. Verify that the links resolve to unique headings. Include architecture, data-flow, state, or timing diagrams and comparative tables where they clarify the engineering decision. Place each figure directly beside the analysis it supports in both deliverables. When discussing a source figure, embed the original figure or a legible, unaltered crop when reuse is permitted. Draw a new figure only when the analysis needs a new synthesis, comparison, or counterexample, or when the task requires a figure that the source does not supply. If an original is unavailable or cannot be embedded, identify the limitation explicitly. Use the actual image in the report. A link, placeholder, or text-only sketch cannot substitute for it. For HTML, embed artwork so the figure renders offline. For Markdown, embed the image from a relative path and deliver the image alongside the source. Add descriptive alt text and a caption with the original source and figure number, identify original excerpts and redraws, and distinguish disclosed from inferred elements. Keep the source link in the caption for traceability. Keep HTML readable without a network connection. Check that both outputs agree, each figure is visible next to its discussion, and image labels, source locators, evidence labels, and chart mappings are legible. Follow any requested output format. If the environment cannot create files, provide the available report inline and identify the missing output.

### Default HTML typography

Use the approved KaiTi reading style for HTML reports unless the user requests another style. Apply it throughout the report, including the translation appendix. Use a warm off-white reading surface, dark ink, deep blue headings at normal weight, 18 px body text, and a body line height of 1.9. Use the local font stack `"KaiTi", "楷体", "STKaiti", "华文楷体", serif` so the report renders offline and can fall back on devices without KaiTi. Set the reading surface to `#f7f6f1`, body text to `#20201d`, and headings and navigation links to `#193b59`. Keep code monospaced and tables legible. Preserve embedded source figures as they are. Let the Markdown reader control Markdown typography.

### Appendix for English-language sources

For each English-language paper or patent receiving a deep analysis, add a complete translation into Simplified Chinese to the appendix of both the HTML report and its Markdown source. Use another target language if the user specifies one. Identify the source version and preserve its order, headings, numbering, and cross-references. Translate the title, abstract, body, footnotes, table content, figure captions, and any appendices included in the analyzed version. Preserve equations, symbols, units, and technical identifiers. Keep bibliography entries in their original form for lookup. For patents, preserve the numbering and dependency of every claim and translate both the claims and the specification.

Include all original figures from that version, including figures in the source appendices, beside their corresponding translated captions or discussion. Embed the original artwork or an unaltered crop. Text inside figures may remain in English. Keep the original figure numbers. Include image assets with the Markdown and embed them in the HTML for offline reading. Figures needed for the analysis can also appear beside the relevant analysis.

Use the supplied full text or another source for which full translation and figure reuse are permitted. If source access, reproduction rights, or unreadable material prevent full coverage, identify the exact gaps and translate the material available for use. Ask for the source file when it would resolve the gap. Keep the translation separate from engineering commentary, and verify sequence, completeness, numeric fidelity, and figure coverage against the source. Quick triage in chat remains concise.

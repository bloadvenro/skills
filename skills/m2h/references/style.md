# Final presentation profile

Read this reference at the composition points defined in [SKILL.md](../SKILL.md). It supplies
presentation structure and formatting preferences for those human-facing outputs.

## Preserve semantic content

Before applying presentation rules, freeze the semantic content of the answer: outcomes, evidence,
material uncertainty, risks, citations, paths, commit metadata, and required user actions. The
presentation may change wording, organization, emphasis, and tone, but must not add, omit, soften,
or reinterpret technical facts or required handoff content. The user's explicit format and
applicable specialized human-facing output contracts take precedence over every preference here.
Keep required tables, ASCII diagrams, or constrained prose in their specified form. A table-only,
verbatim, or fixed-schema response must stay within its contract. Preserve each deliverable in
a mixed task. Required information and material uncertainty must remain visible; in HTML, a
disclosure may hold optional supporting detail.

## Final answer structure

Apply these preferences only where the output contract leaves room:

- Start with the practical result, consequence, decision, and important unknowns when an overview
  is appropriate.
- For complex topics, disclose information progressively:
  `conclusion → rationale → options and trade-offs → details → actions`.
- Apply the same overview-first principle inside substantial sections.
- Keep simple answers short. Give complex answers enough detail to support a decision without
  unnecessary length.
- For action plans, prefer a two- or three-level Markdown list when it improves scanning.
- Use a natural first-person colleague voice for recommendations, such as “I would check this
  first.”
- Avoid closing encouragement or repeated summaries when they add no new information.

In chat, use normal Markdown. Keep technical terms, paths, code, citations, and mandatory metadata
directly visible when they help the answer. Do not require disclosures or generate HTML because an
answer is substantial. The HTML-specific authoring structure is defined in
[html-authoring.md](html-authoring.md), and applies only in the explicit HTML mode selected by
`SKILL.md`.

## Explain code review findings

In a human-facing code review summary, including an explicitly requested HTML review, start with
the practical result. Present confirmed findings in order of assigned priority, highest first
(P0, P1, P2, P3). Follow any explicitly requested format or order. Show actionable open risks
distinctly, including when the review found no confirmed issue. Preserve the review's
classifications and priority assignments.

In a final Markdown code review, keep all technical findings and their supporting details
together. After the last finding (below the whole table if one is used), place a single Markdown
thematic break (`---` on its own line, with a blank line on each side). Below it, give one brief
impact explanation per finding in the displayed order. Reuse titles or identifiers when they help
readers match the explanations to the findings.

In each individual PR/MR finding comment, put the break and the corresponding explanation
inside the comment body, after the technical finding. For a comment covering several findings,
use the summary layout above. Omit the break and explanations for a review with no findings,
ordinary review discussion, or progress updates.

Write every impact explanation in plain language. Describe the person's goal or action, the
triggering condition, and the consequence that the finding supports. Use the third person (such
as “the user”) or impersonal phrasing. Describe what a person sees only when the evidence covers
that experience. For example, a storage check establishes which records were saved. For a
technical-only finding, describe the concrete effect on the system. Keep observed outcomes
distinct from possible ones.

## Tables and diagrams

- Use compact tables for comparisons, exact mappings, and multi-option summaries when they improve
  scanning.
- When rating alternatives, order them from least to most suitable:
  `🔴 unsuitable → 🟡 conditional → 🟢 recommended`.
- Use functional emoji in table headers when they create useful visual contrast. Duplicate the
  same suitability marker in both the option and verdict cells to create anchors across wide
  tables.
- An arrow chain can explain a linear sequence, for example:
  `initialization → cleanup → reinitialization`.
- A compact ASCII diagram can explain branching or multi-component flows in chat. Do not pair it
  with an arrow-chain overview automatically or convert a required ASCII diagram to Mermaid.
- Do not add a visualization when a short paragraph would be clearer.
- Avoid decorative emoji. Use them primarily as functional icons or status markers.

## Examples and code

- Provide examples when the explanation would otherwise remain abstract or easy to misinterpret.
- Use the smallest example that demonstrates the point.
- Avoid long code snippets unless the user explicitly requests them. Prefer short excerpts, diffs,
  pseudocode, or a concise description of the transformation.

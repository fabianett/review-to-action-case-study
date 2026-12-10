# Review to Action case study

## Defining the user and the decision

I started with small-business owners and managers who receive feedback through public reviews. The decision I wanted to support was what to do with that feedback: respond to the customer, preserve a strength, investigate a concern, or monitor it. I scoped the first version around a short set of reviews and optional business context. The demo gives users an example they can explore before entering reviews of their own.

## Designing the workflow

I organized the experience into three steps: business information, customer reviews, and insights and next steps. The findings are grouped by priority: investigate urgently, recurring opportunity, or monitor. A serious incident can warrant investigation after one report. Recurring feedback makes it possible to see how many reviews support a theme.

The report connects each issue to an initial verification step and a practical action the owner can consider. The application also offers draft public replies for review and a printable report for discussing findings with a team.

## Making AI-generated findings reviewable

The model proposes themes, supporting quotations, possible causes, and recommendations. Application logic checks that each cited review exists and that the quoted text appears in that review, using case-insensitive matching. Findings without verified supporting evidence are removed, and review counts are calculated using distinct review IDs. Potential operational causes are displayed as hypotheses for the owner to investigate.

The fictional Willow & Co. Beauty Studio demo illustrates the distinction. Three reviews support a theme about appointment delays. One possible explanation is that scheduled appointment lengths are shorter than the services require. The reviews support investigating the delays. The owner can check booking data and actual service times to assess the proposed explanation.

The reply prompt also instructs the model to avoid offering compensation or claiming that a problem has been resolved. The business owner can review the draft before responding publicly.

## Building and refining with Lovable

I used vibe coding in Lovable to translate product requirements into a working prototype through iterative prompts. I specified the workflow, evidence rules, priorities, report content, and how the experience should handle missing information. Lovable generated the implementation, and I used the expected behavior to guide refinements.

For example, the review inputs were expanded to 2,500 characters with auto-growing text fields and a live character counter. The printable report opens on a dedicated route in the same tab, an adjustment made during mobile refinement.

## Verification and limits

The project includes automated test cases for unknown review IDs, quotations absent from the source, findings without verified support, missing sentiment classifications, and priority sorting. The project notes document mobile checks with Android emulation. Native printing and a physical Android device were outside that documented verification.

The analysis describes the reviews submitted for that session. The report gives business owners evidence they can trace back to individual comments and decisions they can investigate with their own operational information.

[Return to the project overview](README.md)

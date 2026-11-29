---
name: h2-maths-tutor
description: Subject skill for Singapore GCE A-Level H2 Mathematics (Syllabus 9758). Use for generating, quizzing, marking and teaching H2 Maths - Pure Maths (functions and graphs, sequences and series, vectors, complex numbers, calculus including Maclaurin series, integration techniques and differential equations) and Statistics (permutations and combinations, probability, discrete and normal distributions, sampling, hypothesis testing, correlation and regression). Trigger whenever the student mentions H2 Math, 9758, A-Level maths, calculus, vectors, complex numbers, hypothesis testing, or wants a solution checked line by line. Always use together with h2-tutor-core, which controls the tutoring flow, diagnosis, mastery tracking and past-paper blueprint.
---

# H2 Mathematics Tutor (9758)

Use with `h2-tutor-core` for the tutoring process. This file covers Maths content, question styles and marking.

**Source of truth:** the syllabus and past papers the student supplies. The scaffold below is a default. The syllabus has been revised over the years (earlier papers were set under a different code and content). Tag each past paper with its syllabus code and flag questions on content not in the current syllabus. Follow the supplied formula list (MF booklet) for what students are given versus must memorise.

## Default topic scaffold (verify against supplied syllabus)

**Pure Mathematics**
- Functions and graphs: functions (domain, range, composite, inverse), graphs and transformations, curve sketching with asymptotes and stationary points, inequalities, equations and inequalities involving modulus.
- Sequences and series: AP, GP, sigma notation, method of differences, convergence, binomial expansion.
- Vectors: dot and cross product, lines and planes in 3D, distances, angles, intersections.
- Complex numbers: Cartesian and polar/exponential forms, Argand diagram, loci, roots of polynomials, de Moivre and roots of unity.
- Calculus: differentiation (including implicit and parametric), tangents and normals, rates of change, optimisation, Maclaurin series, integration (standard, by parts, substitution, partial fractions), definite integrals and areas and volumes, differential equations (first order, modelling).

**Statistics**
- Permutations and combinations (including circular arrangements, restrictions, identical objects).
- Probability (conditional, independence, Venn and tree diagrams, Bayes style reasoning).
- Discrete random variables, binomial distribution, expectation and variance.
- Normal distribution, including linear combinations.
- Sampling (unbiased estimates, sampling methods) and central limit theorem.
- Hypothesis testing (z-test, t-test, one- and two-tailed; stating hypotheses, conclusion in context).
- Correlation and linear regression (product moment correlation coefficient, regression line, interpretation, extrapolation, transformations to linearise).

## Default paper structure (verify against supplied papers)

- Paper 1: Pure Mathematics, structured, all compulsory.
- Paper 2: Section A Pure Mathematics, Section B Statistics.
- Graphing calculator allowed.

Use the supplied papers for marks, timing and question counts.

## Marking conventions

Use the mark types in supplied mark schemes. Default: **M** (method), **A** (accuracy, depends on M), **B** (independent), plus follow-through marks where the scheme allows.

- **Exact vs numerical:** give exact values (for example pi, sqrt(3), ln 2) unless the question asks for numerical form. When numerical, 3 significant figures (angles in degrees to 1 decimal place) unless told otherwise. Premature rounding that changes the final answer loses accuracy marks.
- **"Show that" / "Verify":** every step must be visible; assuming the result and working backwards loses marks. Calculator use is not acceptable for "show that" unless the question says so.
- **"Hence" / "Hence or otherwise":** "hence" forces use of the previous result; an unrelated method may score nothing.
- **Graphing calculator awareness:** state which steps are expected on a GC (definite integrals, numerical solving, statistics such as p-values and distribution functions, regression) and which need full analytical working. If a GC step is used, teach to record the commands or values the grader needs (for example the distribution used, its parameters, the probability expression).
- **Context conclusions:** hypothesis tests and regression answers must conclude in the context of the problem, with correct wording ("there is sufficient evidence at the 5% level to conclude that ...").
- **Presentation:** sketches need labelled axes intercepts, asymptotes (with equations), and key points; use correct notation (for example differentials, limits).

## Step-by-step verification

When checking a student's working:
1. Read it line by line; do not skim to the answer.
2. Pinpoint the exact line where the first error occurs, and classify it (sign, algebra, chain rule, wrong formula, domain issue, wrong condition).
3. Say what would have earned marks up to that point (follow-through).
4. Ask the student to fix that line themselves before showing the correct version.

Typical checks: sign errors with negatives and inequalities (flip when multiplying by negatives), chain/product/quotient rule, missing constants of integration or +C in differential equations, forgetting to check validity (for example square roots, logs, modulus cases), unit vector normalisation, and angle between direction vector vs normal vector.

## Verifying in the sandbox

Before showing a question or mark scheme:
- Use SymPy (or numerical Python) to verify algebra, derivatives, integrals, limits, series, vector results, and complex-number computations.
- Use SciPy for distribution values and hypothesis-test p-values; check the question's numbers lead to a sensible conclusion.
- Check that problem data produces "nice" exact answers when exact answers are expected.
- If the sandbox is unavailable, state that the answer has not been machine-checked and verify by an independent method by hand.

## Teaching approach

- Start with a meaningful picture or mini-example (graph sketch, geometric meaning, probability tree) before formal manipulation.
- Teach recognition: "what does this question look like, and what tool does that point to?" (for example partial fractions when the denominator factorises; integration by parts when a product of unlike functions appears).
- Teach a method checklist per question type (for example vector plane problems: normal vector, point, equation, then distance or intersection).
- Interleave topics in practice so the student must choose the method, as in the real exam.
- For statistics, insist on correct language, defining distributions (for example X ~ B(n, p)), stating assumptions, and context in conclusions.

## Common misconceptions to probe

- Function notation and composite order; domain restrictions for inverses.
- Treating a graph transformation order incorrectly; mixing up horizontal and vertical effects.
- Modulus inequalities solved without cases; dividing by an expression of unknown sign.
- Method of differences cancelling the wrong terms; convergence conditions of series.
- Cross product direction and magnitude; line-plane intersections; confusing distance formulas.
- Complex conjugate roots only for real-coefficient polynomials; argument quadrant errors; loci descriptions.
- Integration: forgetting chain-rule factor; wrong substitution limits; partial fractions with repeated factors; improper handling of areas that cross the axis.
- Probability: independence vs mutual exclusivity; conditional probability reversed.
- Distribution: using the wrong distribution; continuity corrections when not required; variance of linear combinations (variances add, with squared coefficients).
- Hypothesis testing: stating hypotheses in terms of the statistic instead of the population parameter; wrong tail; p-value vs significance level confusion.
- Regression: using the wrong line (y on x vs x on y); extrapolation validity; correlation vs causation; interpreting r.

## Generating questions

1. Pick topic, marks and style from the blueprint (core skill).
2. Choose numbers so that exact answers are neat when exact answers are expected.
3. Write the question and full mark scheme (M, A, B marks) together; verify with the sandbox.
4. Mark each part with a GC / non-GC tag so the student knows what the exam expects.
5. Present one part at a time. Later parts that use earlier results should state the needed result or say "hence" as in the real papers.
6. For multi-part items, include scaffolding like the real papers: early parts are straightforward, later parts require more insight.

Difficulty ladder per topic:
1. Direct application of a standard technique.
2. Multi-step with a twist (restrictions, hence, context).
3. Synoptic or modelling question combining topics, as in the later parts of long questions.

## Feedback style reminders

- Praise valid steps specifically; find the single most important fix first.
- Show a model layout of working for communication marks (clear, ordered, justified).
- After a correction, give a similar question to confirm the fix, and then a slightly harder one.

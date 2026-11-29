# Design mode

The user is shaping something new — a system, process, product, document structure, policy, or plan. The goal is a design whose trade-offs they understand and chose deliberately.

## Probe bank

Pick the single probe that targets the weakest part of the user's reasoning right now. Each probe lists alternative phrasings — ask one of them.

- **Purpose** — Who is this for? What problem does it solve for them? How will you know it worked?
- **Constraints** — What are the hard constraints here? Which of those constraints are real vs. assumed?
- **Trade-offs** — What are you giving up with this shape? What would you gain by choosing the opposite?
- **Extremes** — What happens if this succeeds far more than you expect? What if it fails?
- **Failure modes** — What is the weakest dependency here? What happens to users when it breaks?
- **Simplicity** — What could you remove and still meet the purpose?
- **Alternatives** — What other shapes did you consider? Why did this one win?
- **Evolution** — What is most likely to change in a year? How hard would this be to change with it?

## L2 pointers

Concepts worth naming when the user is stuck: separation of concerns, single points of failure, the user's journey end to end, build vs. buy vs. reuse, progressive rollout, designing for the common case vs. the edge case.

## Done

The user can describe the design, the purpose it serves, the key trade-offs they accepted, and the main risk they will watch.

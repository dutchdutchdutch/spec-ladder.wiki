Problem: Source of truth confusion kills team momentum which kills confidence, the remediations often more drift in debt beyond the codebase, in design, in specs, in PRDs, etc.   

Coding agents are literal, and tireless, which means they amplify whatever we feed them. Feed them a crisp contract and they produce what we meant. Feed them multiple overlapping documents and they invent the gaps.

Proposal: one spec/ folder, layered by kind of truth  so coding agents build without guessing, and every team member can read, correct, and steer without touching code.

Our PRDs spawn Designs, stories, Slack threads. Each a partial copy of the same feature, each drifting from the others. After a while nobody can say which one is authoritative, so the agent picks one, implements it. And if incorrect, we often spent days till the drift  is uncovered and hours debating which source is the right one.

The change. One document per kind of truth. Seven layers, each added only when its specific pain shows up. A new major use case, component or feature, starts with three of them.  Conventions, Vocabulary, and Scenarios; roughly three pages.

What's different for you. Four of the seven layers are plain language and yours to edit. No design file, no dev ticket, no code.
Welcome to the spec-ladder wiki!

# Code review

Trace a real use case through the code. Check for bugs, regressions and missing tests first. Leave the code unchanged unless asked to fix it.

- What input breaks an assumption? ([Less wrong](less-wrong.md))
- What could go away without breaking callers? ([Remove](remove.md))
- Where do names or control flow obscure behavior? ([Tidy](tidy.md))
- Can flags or callbacks put the system in an impossible state? ([Implicit to explicit](implicit-to-explicit.md))
- Do multiple components make the same decision? ([Architecture](../rules/how-to-architect.md))

Report concrete findings by severity. Give the location, impact and smallest fix. If none, say what you checked and what remains untested.

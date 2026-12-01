# Implicit to explicit

Trace a workflow where several flags, callbacks, or timers decide what happens next. Write down which states are reachable and what ends each one.

When the current representation allows contradictory states, represent the alternatives explicitly. Keep pending work with the state that owns it. Check a normal completion, an interruption, and a late callback after a retry.

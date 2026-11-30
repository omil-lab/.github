# Security policy

## Reporting a vulnerability

Do not open a public issue. Use GitHub's private vulnerability reporting on the affected
repository (Security tab, "Report a vulnerability"), with the version, the input that triggers the
problem, and what happens.

You get an acknowledgement within a week. Fixes ship in a release with an advisory that credits the
reporter, unless you ask not to be named.

## What counts

- A lifted program reaching a real operating-system API without going through the runtime's policy
  layer.
- A lifted program escaping the policy: an effect that a denied capability should have blocked.
- Missing or forged trace events, so that the trace no longer shows what the program did.
- Lifting itself (reading an untrusted `.exe` or `.dll`) crashing, hanging, or touching files other
  than its input and its outputs.

## What does not count

Lifted code runs inside the host process with raw pointers, like the native program would: it is
not memory-isolated. Running a lifted untrusted program is as dangerous as running the original,
except for what the policy layer denies. Isolation is the job of the future sandbox, not a
vulnerability of the lifter.

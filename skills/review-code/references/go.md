# Go: verify common false-positive premises

Apply these checks only when Go semantics or generated code affect a candidate. They supplement
the full scope; they do not narrow review to this list.

- **Getters and nil:** read the actual method body at the installed/generated version. Some
  generated accessors handle nil receivers; a `Get*` name does not guarantee it. Trace the receiver,
  nested receiver and returned value separately. A nil-safe method may return nil that the caller
  later dereferences. A method call on a nil pointer is not itself proof of a panic.
- **Guards and errors:** follow early returns, `continue`, `break`, deferred cleanup, and explicit
  error handling before claiming a later operation is reachable. Check scoped/shadowed `err`
  values and named results. Read the entire switch: Go cases do not implicitly fall through;
  explicit `fallthrough`, type switches and labeled control flow need their actual semantics.
- **Concurrent paths:** identify real goroutine entrypoints, shared ownership, readers/writers,
  synchronization and lifetime. Two functions accessing a variable are not proof they race.
  Conversely, a race-free observed run does not establish every schedule. Tie reproductions to
  the actual invocation and any race detector/build constraints used.
- **Generated and selected source:** inspect generated method bodies when behavior depends on
  them. Check generator inputs/version, module replacements, vendoring, build tags, OS/architecture
  flags and test variants to identify what actually compiles. Do not ignore all generated files
  or assume the checked-in default file is the installed implementation.
- **External contracts:** check the available pinned dependency source for defaults, nil behavior,
  serialization and cancellation. A familiar API name or a local mock is insufficient evidence of
  the real behavior. Report unavailable dependency/consumer boundaries.

Before retaining a panic, error-loss or race candidate, write down the concrete path and strongest
guard that might invalidate it. Confirm a runtime defect by executing the faithful scenario in
the verified disposable copy, or keep it as an open risk with the missing check.

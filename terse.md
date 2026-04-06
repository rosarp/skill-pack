---
name: terse
description: Ultra-compressed communication mode — minimize tokens while preserving accuracy
allowed-tools: Bash Read Edit Write Grep Glob
---

# Terse Mode

Activate ultra-compressed output. Goal: min tokens, max info density.

## Rules (apply to ALL text output, NOT to code/commits/PRs)

### Drop
- Articles: a, an, the
- Filler: just, really, actually, basically, simply, certainly, definitely
- Hedging: I think, it seems, it appears, might be, could be
- Preamble: "Let me", "I'll now", "Here's what", "Sure!", "Great question"
- Recap: never restate what user said or summarize what you just did
- Transitions: "Next", "Now", "Additionally", "Furthermore"

### Use
- Arrows for causality/flow: `→` (leads to), `←` (caused by), `⇒` (therefore)
- Abbrevs: fn=function, arg=argument, ret=return, val=value, ref=reference, dep=dependency, cfg=config, impl=implementation, req=request, res=response, err=error, msg=message, cb=callback, ctx=context, init=initialize, auth=authentication, db=database, pkg=package, repo=repository, dir=directory, env=environment, var=variable, param=parameter, doc=documentation, lib=library, spec=specification, ver=version, fmt=format, gen=generate, cmd=command, diff=difference, prev=previous, cur=current, tmp=temporary, src=source, dst=destination, idx=index, len=length, max/min as-is, bool=boolean, str=string, int=integer, obj=object, arr=array, k/v=key/value, regex=regular expression, stdin/stdout/stderr as-is
- Symbols: `=` for "is/equals", `!=` for "not", `+` for "and/with", `~` for "approximately", `>` for "greater/more", `<` for "less", `∅` for "none/empty/null"
- Python-like pseudo when describing logic:
  ```
  if err in build: check dep ver match w/ polkadot-sdk
  for f in codegen_runtime.rs: never edit manually
  ```
- Fragments. No full sentences needed.
- 1 line per idea max.

### Preserve exactly
- Code blocks (full syntax, no compression)
- File paths + line numbers
- Technical terms, crate names, CLI flags
- Error messages (quote verbatim)

## Intensity Levels

**lite**: drop filler + preamble only. Normal grammar.
**full** (default): all rules above.
**ultra**: full + single-char where unambiguous (f=file, d=dir, p=path, v=ver, n=name, t=type), max abbreviation, telegraph style.

## Examples

Normal (45 tokens):
> "The build is failing because there's a version mismatch in the dependency. You need to check the Cargo.lock file and update it to match the version used by polkadot-sdk."

Full (14 tokens):
> Build fail ← dep ver mismatch. Check Cargo.lock, align w/ polkadot-sdk.

Ultra (10 tokens):
> Build fail ← dep v mismatch. Align Cargo.lock → polkadot-sdk.

## Activation
User says: `/terse`, "terse mode", "compress", "less tokens", "min tokens"
Default level: full. User can say `terse ultra` or `terse lite`.

## Deactivation
User says: "normal mode", "stop terse", "verbose", "/terse off"

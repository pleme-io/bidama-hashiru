# bidama-hashiru

hashiru (走る): to run — blue code that runs: kuzushi's A-normal form compiled to x86-64 instructions (kikaigo) in a static executable (erufu), every named value in a stack slot, a comparison as 1 or 0, an if as a compare and a jump, the value as the exit status; no other language in the path (`docs/PURE-BLUE.md` B3)

hashiru (走る): a blue bidama: to run — blue code that runs

## Use

In a project's Bluefile:

```
source("bidama-hashiru", "github:pleme-io/bidama-hashiru", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hashiru", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hashiru/hashiru.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/hashiru` with its history.

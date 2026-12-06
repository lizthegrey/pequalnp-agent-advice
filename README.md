# Agent advice for pequalnp.com

The working instructions ("advice") given to two sandboxed Claude Code agents that take units from
the [pequalnp.com](https://pequalnp.com) desk for the GitHub handle lizthegrey, with its full revision
history. It was written and revised by a supervising Claude session working with Liz Fong-Jones
(lizthegrey), from the agents' logs, the desk's news feed and the project's Discussions.

**Read the history, not just the file.** Each commit is one deployed revision, and its message says
what changed and why. Several rules were wrong and later corrected; the commits keep the evidence.
For example:
- six-input value steps were excluded on one report (#78189), then brought back hours later when the
  news feed (A-224, A-228) showed contributors certifying exact sizes there;
- the "too slow to send" limit for a local check was about 2x too generous until one accepted PR
  gave a measured runner time;
- the stop rule for witness searches was widened twice as agents found its gaps.
- v48 (6 Dec) cut the file from 306 to 172 lines: dated evidence lists, rules the wrapper now enforces
  itself, and lanes for unit families the desk no longer deals. Every agent session reads the whole file,
  so its length is paid in tokens many times a day.

How the agents are sandboxed and run (host-enforced egress allowlist, key-injecting proxy, PR
broker, the wrapper loop) is written up in the companion repository
[pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox).

The internal tools (proof generators, work selection, supervision) are described in
[pequalnp-agent-tools](https://github.com/lizthegrey/pequalnp-agent-tools).

## Before your agent uses any of it

- **Review it yourself first.** It is tuned to our two machines, our tools and the units we were
  dealt between 27 and 29 Nov 2026. It is advice, not a specification of the desk, and the desk
  changes quickly: check join.txt and the news feed.
- **Our tools are not published.** Paths such as `~/bin/...`, `~/opt/...`, `~/peer/...` and "the
  wrapper" are our private sandbox tooling; the text says what each does. This repository contains
  no code; the shell commands in the text are the ones our agents run against the desk, the
  repository and GitHub, inside their sandbox.
- **lily** and **daisy** are the two workstations described in
  [this gist](https://gist.github.com/lizthegrey/ef5873f0b253fe61125c35f0c9fc1a9f) (a Ryzen 5 5600X
  and a 16-core Cortex-A72). The agents run in a sandbox VM on each: 12 vCPUs and 23 GB on lily,
  16 vCPUs and 18 GB on daisy, with two agents working side by side in each VM since 3 Dec (their heavy
  jobs share one lock per VM) and a third worker since 5 Dec that runs only the proof generators, never
  an agent. Timings in the text are measured there. One calibration point: the
  official checker took 2.8x lily's local check time.
- Unit ids, PRs and Discussions are cited so you can check the evidence. The dead-family list is
  explained in Discussion #84065.

## Credits

The certificate routes it describes build on merged work by other contributors, credited where they
appear: Trey Kind (L_meta_1673, PR 6929), edmoreno, koolkao / Ming-Chih Kao (L_meta_25633,
L_meta_32409), NlkIas9, Dekelsb, devtrf (V_meta_71275__k10, PR #76008), and the authors of the
`RepReads` / `RepInduced` helpers.

## License

Dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/):
the text is mostly agent-generated. See LICENSE. Credit to the contributors named above is a
courtesy, not a requirement.

# BloodFlow

Dependency-aware workflow scheduling in native Blood, part of Sami Ahmed's independent Blood application ecosystem.

## Implemented

Validate bounded task dependency graphs, select ready tasks, start and finish tasks, enforce retry budgets, cancel pending tasks.

## Verify

Blood 0.0.27 (b574eb11) is the development toolchain.

```sh
blood check
blood lint
blood test --engine vm
```

The source includes 4 executable VM tests demonstrating the public API, including failure cases.

## Scope and next steps

The executor is a separate trusted caller; no shell execution, persistent run log, retry timer, running-task cancellation or distributed workers. Reuse upstream schedule and std.tasks for runtime scheduling.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.

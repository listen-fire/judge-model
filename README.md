# listen-fire module for Judge model

You connect a listen-fire program to Judge model through this module. This repository is where the module lives: its code is in `modules/judge-model`.

Once the modules list has an entry for Judge model, you add it to a listen-fire project by name.

```
listen-fire add judge=@lf/model
```

`add` finds the module in [the modules list](https://github.com/listen-fire/modules), which records where each module is published and the checksum of every release.

The module sends no requests to other hosts: `lf.reaches` in `modules/judge-model/package.json` is empty.

The module is published as a WebAssembly file to GitHub's container registry, at `ghcr.io/listen-fire/judge-model`. This is `publishTo` in `modules/judge-model/package.json`. To see what a publish would do before anything is published, build the module with `corepack pnpm build:component` in its folder, then run this from the root folder:

```
listen-fire modules publish modules/judge-model --dry-run --to ghcr.io/listen-fire/judge-model
```

The dry run prints the module's name and version, the adapter protocol it needs, the hosts it may send requests to, and the size and checksum of its file. It publishes nothing.

The module fills the host role `judge`, so it is written `judge=@lf/model` wherever a module's name is typed.

A release becomes addable by name when its line is in the modules list. [CONTRIBUTING.md](CONTRIBUTING.md) says how, and how to fix the module.

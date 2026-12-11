# AGENTS.md

lmgallery is a catalog of 50 runnable multi-host compositions (`examples/*.lms`): compute a result with one lmctl host, draw or publish it with another. The root README gallery is generated.

## Start here

Read `durable-memory/index.md` first (document map, how to add a composition, release notes), then only the chapters relevant to your task.

## Build and test

```sh
python3 scripts/build-readme.py          # regenerate the README gallery from showcases.json
./test.sh                                # README check, gallery checks (add --network, --run or --urls for more)
```

## Rules for agents

- Add a composition as `examples/showcase-NN-<name>.lms`, register it in `showcases.json` and the CI autorun matrix, then regenerate the README. Never hand-edit the generated gallery.
- Pin hosts in examples as `install="github:lmctl-ai/<host>@<tag>"`; `scripts/health.sh` audits pins.
- Respect image size budgets and asset licences (`licenses/`, `docs/ATTRIBUTION.md`).
- Record durable findings in `durable-memory/`. Markdown only, no secrets, no emoji.
- Do not edit CI (`.github/workflows/ci.yml`) unless asked.

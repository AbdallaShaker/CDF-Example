# CDF example: Nile water-quality satellite

A small independent project that **uses the published CDF mission-analysis method** (`@abdallashaker/cdf-mission-method`) to study a new satellite. It installs the method as a package, models the satellite with the method's vocabularies, edits it through the method's editor pages, and generates an Interface Control Document with the method's own generator.

## How it uses the method

| Step | Where |
|---|---|
| Declares the method as a dependency | `.oml/settings.yml` → `dependencies: "@abdallashaker/cdf-mission-method": "^0.1.1"` |
| Installs it from the local registry | `oml install -r http://localhost:4873` → `deps/@abdallashaker/cdf-mission-method/` (git-ignored, see `evidence/02-installed-deps.txt`) |
| New descriptions with the method's vocabularies | `src/oml/example.com/cdf-example/`: `team.oml` (disciplines, experts), `work.oml` (design activities, data products, exchanges), `components.oml` (system, subsystems, parts, owners), `connections.oml` (ports, connections, items), `masses.oml` (part masses), `bundle.oml` |
| Markdown pages built from the method's editor templates | `src/md/Components.md` (components editor), `src/md/Masses.md` (mass budget editor), `src/md/Exchanges.md` (exchanges editor), `src/md/System.md` (system dashboard) |
| Elements added for code generation | the part masses in `masses.oml` and the Magnetorquer part in `components.oml`; these are the files the Masses and Components pages edit |
| Generation with the **installed** generator | `src/oml/example.com/cdf-example/codegen.oml` points at `icd:IcdSpec` inside `deps/`; `oml codegen -c icd` writes `build/docs/NileWQSat-ICD.md` (copy in `generated/`) |

## Reproduce

Start the local registry first (see the course's verdaccio repository), then:

```bash
oml install -r http://localhost:4873
oml start
oml lint
oml validate
oml reason
oml codegen -c icd
oml render
```

## Evidence

All outputs are in `evidence/`:

- `01-install.txt` and `07-install-0.1.1.txt`: installing 0.1.0 and then 0.1.1.
- `02-installed-deps.txt`: the installed `deps/` folder.
- `03-validation-gate.txt`: a validation error caught by the method's exchanges rule, and its fix.
- `05-gates-final.txt`: lint, validate and reason, all passing.
- `06-codegen.txt`: the generator run.
- `08-render.txt` and `page-*.png`: the markdown pages rendered from the installed templates.

## Notes

- **Mass values.** The masses are first estimates for the example, not measured values.
- **Version 0.1.1.** This project first ran on method version 0.1.0. That ICD listed part masses but no subsystem or system totals, so the method was fixed and republished as 0.1.1, and this project then moved to 0.1.1.
- **How elements were added.** The masses and the Magnetorquer were added to the description files from the command line, because the VS Code editor could not run at the same time as the command-line OML server. The Masses and Components pages show these elements when opened in OML Code.

# CDF example: Nile water-quality satellite

A small independent project that **uses the published CDF mission-analysis method** (`@abdallashaker/cdf-mission-method`) to study a new satellite. It installs the method as a package, models the satellite with the method's vocabularies, edits it through the method's editor pages, and generates an Interface Control Document and a requirements specification per discipline with the method's own generators.

## How it uses the method

| Step | Where |
|---|---|
| Declares the method as a dependency | `.oml/settings.yml` → `dependencies: "@abdallashaker/cdf-mission-method": "^0.2.1"` |
| Installs it from the local registry | `oml install -r http://localhost:4873` → `deps/@abdallashaker/cdf-mission-method/` (git-ignored, see `evidence/02-installed-deps.txt`) |
| New descriptions with the method's vocabularies | `src/oml/example.com/cdf-example/`: `team.oml` (disciplines, experts), `work.oml` (design activities, data products, exchanges), `components.oml` (system, subsystems, parts, owners), `connections.oml` (ports, connections, items), `masses.oml` (part masses), `requirements.oml` (mission needs, mass and power budgets, allocations), `bundle.oml` |
| Markdown pages built from the method's editor templates | `src/md/Components.md` (components editor), `src/md/Masses.md` (mass budget editor), `src/md/Exchanges.md` (exchanges editor), `src/md/System.md` (system dashboard), `src/md/Requirements.md` (mission, system and subsystem requirement editors), `src/md/Budgets.md` (budgets dashboard) |
| Elements added for code generation | the part masses in `masses.oml` and the Magnetorquer part in `components.oml`; these are the files the Masses and Components pages edit |
| Generation with the **installed** generator | `src/oml/example.com/cdf-example/codegen.oml` points at `icd:IcdSpec` inside `deps/`; `oml codegen -c icd` writes `build/docs/NileWQSat-ICD.md`, and `oml codegen -c reqspec` uses `reqspec:RequirementsSpec` to write one `build/docs/requirements/<Discipline>-Requirements.md` per discipline (copies in `generated/`) |

## Reproduce

Start the local registry first (see the course's verdaccio repository), then:

```bash
oml install -r http://localhost:4873
oml start
oml lint
oml validate
oml reason
oml codegen -c icd
oml codegen -c reqspec
oml render
```

## Evidence

All outputs are in `evidence/`:

- `01-install.txt`, `07-install-0.1.1.txt` and `09-install-0.2.0.txt` and `14-install-0.2.1.txt`: installing 0.1.0, 0.1.1, 0.2.0 and 0.2.1.
- `02-installed-deps.txt`: the installed `deps/` folder.
- `03-validation-gate.txt`: a validation error caught by the method's exchanges rule, and its fix.
- `05-gates-final.txt`: lint, validate and reason, all passing.
- `06-codegen.txt`: the generator run.
- `08-render.txt` and `page-*.png`: the markdown pages rendered from the installed templates.
- `10-gates-0.2.1.txt`: lint, validate and reason on 0.2.1 with the requirements added.
- `11-requirement-rules.txt`: the method's requirement rules catching a requirement with no discipline (BR1) and an incomplete budget (BR5).
- `12-codegen.txt` and `13-render.txt`: both generators and the rendered pages on 0.2.1.

## Notes

- **Mass values.** The masses are first estimates for the example, not measured values.
- **Version 0.1.1.** This project first ran on method version 0.1.0. That ICD listed part masses but no subsystem or system totals, so the method was fixed and republished as 0.1.1, and this project then moved to 0.1.1.
- **How elements were added.** The masses and the Magnetorquer were added to the description files from the command line, because the VS Code editor could not run at the same time as the command-line OML server. The Masses and Components pages show these elements when opened in OML Code.
- **Version 0.2.0.** The method added requirement levels, budgets and a second generator. This project moved to 0.2.0 and added its own requirements: an 8 kg mass limit and a 20 W power limit, each with a 10% margin, split over the five subsystems. The attitude allocation (0.15 kg) is tighter than the parts already weighed (0.2 kg), and the Budgets page reports it as over allocation. The attitude power value is still TBD and is listed as an open point in the generated specification.
- **Version 0.2.1.** The first version of this project's requirements put the subsystem allocations at subsystem level. They passed every rule, but the ICD and the Budgets page did not count them, because the method only adds up system requirements. The rule was nowhere written down, so the method now says it in the System requirements editor (0.2.1), and the allocations here were moved to system level.

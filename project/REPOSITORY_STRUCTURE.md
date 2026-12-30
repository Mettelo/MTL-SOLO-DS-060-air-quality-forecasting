# Solo Delivery Repository Standard

The challenge repo is read-only specification for participants. Create your own GitHub repository and preserve the following minimum structure (add sensible optional folders if necessary).

```text
README.md
CONTRIBUTIONS.md
project/
  PROJECT_BRIEF.md
  DELIVERABLES.md
  ACCEPTANCE_CRITERIA.md
data/
  README.md
  SOURCE_REGISTER.md
  metadata/SOURCE_MANIFEST.md
  raw/                    # local; ignored by Git
  processed/              # local; ignore bulky outputs
config/                   # frozen scope / split / batch manifest, where relevant
src/                      # implementation or queries as applicable
analysis/                 # notebooks, queries or analytical working
outputs/                  # final charts, report or safe small evidence
evaluation/               # prediction-level evidence, where relevant
tests/                   # validation/test scripts or SQL checks
docs/
  01-discovery/README.md
  02-implementation/README.md
  03-validation/README.md
  04-handover/README.md
submission/
  FINAL_SUBMISSION.md
```

Use `src/` for code, `analysis/` for notebooks/SQL, `outputs/` for the report/dashboard and documented small summary tables. Folder contents must reflect your actual method, not empty placeholders. Keep large raw/processed files local and do not redistribute third-party content without verifying exact terms. Provide installation and run instructions specific to your environment.

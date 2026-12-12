# skip-actions-probe

A probe of cigen's in-job skip running through the two local composite actions that `cigen generate` writes
(`.github/cigen/skip-start` and `.github/cigen/skip-end`). Job `arr` runs on `${{ fromJSON(vars.RUNNER) }}`, an array
that `toJSON` writes over several lines; job `plain` runs on `ubuntu-latest`. Both jobs skip when their inputs haven't
changed. It's a test fixture, not a real project.

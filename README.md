# repokit-workflows-spike

Throwaway repository for a spike: does a reusable GitHub Actions workflow (`on: workflow_call`) work when it is
pinned by commit SHA from public and private callers, does Dependabot raise that pin, does an explicitly passed
secret arrive, and what do `github.*` and `job.*` show inside the called workflow?

- `.github/workflows/reusable.yml`: the reusable workflow (one input, one secret).
- `.github/workflows/self-call.yml`: calls it from this repository.

This repository will be archived after the spike. Contact: mail@ollornog.de

License: MIT

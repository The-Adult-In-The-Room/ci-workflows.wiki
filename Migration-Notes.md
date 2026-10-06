Template and history for breaking changes.

## Template: vX.Y.Z → v(X+1).0.0

### Breaking changes

- Renamed input `old-input` → `new-input`
- Changed default of `run-lighthouse` from `false` to `true`
- Renamed job/check from `CI / lint` to `CI / lint-and-test`

### Consumer update checklist

- [ ] Update all `The-Adult-In-The-Room/ci-workflows/...` references to `v(X+1).0.0`
- [ ] Rename any `old-input` usages to `new-input`
- [ ] Review whether the new default for `run-lighthouse` is acceptable
- [ ] Update branch protection required checks from `CI / lint` to `CI / lint-and-test`
- [ ] Run `npm run verify` and `npm run build` locally
- [ ] Open a PR and confirm `CI / verify` passes

### Example diff

```yaml
# Before
jobs:
  verify:
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/verify.yml@v1.0.0
    with:
      old-input: true

# After
jobs:
  verify:
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/verify.yml@v2.0.0
    with:
      new-input: true
```

---

## Past migrations

### v1.x.x → v2.0.0

_Add details here when the first major version is cut._

- Breaking change 1
- Breaking change 2

Versions follow [Semantic Versioning](https://semver.org). Changes are listed in [CHANGELOG.md](https://github.com/Brain-Development-and-Disorders-Lab/task_intentions/blob/main/CHANGELOG.md).

## Publishing a release

1. Update `version` in `package.json`, the `CHANGELOG.md` entry, and `version` and `date-released` in `CITATION.cff`. Merge to `main`.
2. Tag the commit with the same version and push the tag:

   ```sh
   git tag v1.7.14
   git push origin v1.7.14
   ```

Pushing a `v*` tag runs `.github/workflows/release.yml`:

1. Checks that the tag matches `version` in `package.json`, and stops if it does not.
2. On macOS: lint, type check and tests, then `pnpm build:macos`.
3. On Windows: `pnpm build:windows`. The Windows app is built on Windows so its executable icon and details can be set.
4. Creates a GitHub release named after the tag, with notes generated from merged pull requests, and attaches:
   - the macOS zip (universal)
   - the Windows zip (x64)
   - `index.js` for Gorilla

If the workflow is re-run for an existing release, the files are replaced.

## Version history

> [!WARNING]
> Versions before v1.7.2 are deprecated. They depend on an external server for the partner model and must not be used for data collection. Use v1.7.2 or later.

| Version | Notes                                                                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1.7.13  | pnpm package management. Social status, Cyberball and questionnaires that can be turned on or off.                                      |
| 1.7.2   | Button input for MRI with a trigger waiting period. Partner model runs in the browser with WebR; the external server is no longer used. |
| 1.7.0   | Three-stage task. Partner model computed on an external server.                                                                         |

Each version includes the features of earlier versions.

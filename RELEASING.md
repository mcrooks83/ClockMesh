# ClockMesh Release Guide

## Overview

ClockMesh is distributed as an independent Python library through PyPI.

The release process uses GitHub Actions and PyPI Trusted Publishing to build, validate and publish Python distributions without requiring persistent API tokens.

Releases follow a two-stage publication process:

1. Build, test and publish to TestPyPI.
2. Verify the published package and promote the same distribution artifacts to production PyPI.

Production publication does not rebuild the package. This ensures that the artifacts published to PyPI are the same artifacts previously published and verified through TestPyPI.

## Project information

| Property | Value |
|---|---|
| Project | ClockMesh |
| Repository | https://github.com/mcrooks83/ClockMesh |
| Distribution name | `clock-mesh` |
| Python import | `clock_mesh` |
| License | MIT |
| Minimum Python version | 3.10 |
| Runtime dependencies | None |
| Release workflow | `.github/workflows/release.yml` |
| Test registry | https://test.pypi.org/project/clock-mesh/ |
| Production registry | https://pypi.org/project/clock-mesh/ |

## Versioning

The package version is defined in `pyproject.toml`.

ClockMesh follows a semantic versioning approach using `MAJOR.MINOR.PATCH`.

- PATCH: Backwards-compatible corrections and bug fixes.
- MINOR: New capabilities and, during initial `0.x` development, potentially incompatible API changes.
- MAJOR: Breaking changes to an established public API.

During the initial `0.x` development period, the public API may evolve as further integration and validation are undertaken.

Version `1.0.0` should establish the first stable public API contract.

Git release tags must use the format `vX.Y.Z` and match the version declared in `pyproject.toml`.

The current production workflow supports numeric `X.Y.Z` versions. Pre-release identifiers are not currently supported by the production verification step.

## 1. Prepare the release

Ensure that all intended implementation, test and documentation changes have been reviewed.

From the repository root:

```bash
git switch main
git pull --ff-only origin main
git status
```

The working tree should be clean before release preparation begins.

Create a release preparation branch if further changes are required.

Update the version in `pyproject.toml`.

For example:

```toml
version = "0.2.0"
```

Review the README and developer documentation to ensure they accurately describe the implementation and public API.

## 2. Run local tests

Activate the development virtual environment:

```bash
source .venv/bin/activate
```

Install the library and development dependencies:

```bash
python -m pip install -e ".[dev]"
```

Run the full test suite:

```bash
python -m pytest -v
```

All tests must pass before continuing.

Verify any new or modified documentation examples.

## 3. Build and validate distributions locally

Install the packaging tools:

```bash
python -m pip install --upgrade build twine
```

Remove previous build artifacts:

```bash
rm -rf build/ dist/ src/clock_mesh.egg-info/
```

Build the distributions:

```bash
python -m build
```

Validate their metadata:

```bash
python -m twine check --strict dist/*
```

Both distributions must pass validation.

Inspect the generated files:

```bash
ls -lh dist/
```

For version `0.2.0`, the expected distributions are:

```text
clock_mesh-0.2.0-py3-none-any.whl
clock_mesh-0.2.0.tar.gz
```

ClockMesh is a pure Python package. Its wheel should remain independent of operating system and processor architecture unless the implementation requirements change.

## 4. Verify local wheel installation

Install the generated wheel into a fresh virtual environment outside the development repository.

For example:

```bash
WHEEL_PATH="$(realpath dist/clock_mesh-0.2.0-py3-none-any.whl)"
TEST_ENV="$(mktemp -d /tmp/clock-mesh-wheel.XXXXXX)"

python -m venv "$TEST_ENV"

"$TEST_ENV/bin/python" -m pip install \
  --no-cache-dir "$WHEEL_PATH"
```

Verify the installed version, import location and basic functionality using the functional verification procedure at the end of this guide.

The installed library must be imported from the temporary environment's `site-packages` directory rather than the development source tree.

## 5. Commit and merge release changes

Review the release preparation changes:

```bash
git status
git diff --check
```

Commit the version, documentation and any other intended release changes.

Merge the reviewed release preparation branch into `main` and push it to GitHub.

Confirm that local and remote `main` are aligned and that the working tree is clean:

```bash
git switch main
git pull --ff-only origin main
git status
git log -3 --oneline
```

## 6. Create the release tag

Check existing tags:

```bash
git tag --list
```

Create an annotated tag matching the package version:

```bash
git tag -a v0.2.0 -m "ClockMesh release v0.2.0"
```

Verify the tagged commit:

```bash
git show --no-patch v0.2.0
```

Push the tag:

```bash
git push origin v0.2.0
```

Pushing the tag triggers the ClockMesh Release workflow.

Do not move or reuse tags belonging to published releases.

## 7. Automated TestPyPI publication

Monitor the workflow at:

https://github.com/mcrooks83/ClockMesh/actions

The tag-triggered workflow performs the following operations:

1. Checks out the tagged source.
2. Installs the development and build dependencies.
3. Verifies that the Git tag matches the package version.
4. Runs the unit tests.
5. Builds the wheel and source distribution.
6. Validates the distributions using Twine.
7. Stores the distribution artifacts.
8. Publishes the artifacts to TestPyPI using Trusted Publishing.

Both the build and TestPyPI publication jobs must complete successfully.

Record the successful workflow run ID. It is the numeric identifier at the end of the workflow run URL.

For example:

```text
https://github.com/mcrooks83/ClockMesh/actions/runs/48005741375
```

The run ID in this example is `48005741375`.

Release distribution artifacts are configured for 90-day retention, subject to GitHub repository retention settings. Production publication must occur while the artifacts remain available.

## 8. Verify installation from TestPyPI

Create a fresh virtual environment:

```bash
TEST_ENV="$(mktemp -d /tmp/clock-mesh-testpypi.XXXXXX)"
python -m venv "$TEST_ENV"
```

Install the intended release:

```bash
"$TEST_ENV/bin/python" -m pip install \
  --index-url https://test.pypi.org/simple/ \
  --no-cache-dir \
  clock-mesh==0.2.0
```

ClockMesh has no runtime dependencies, so an additional package index is not required.

Verify the package version, import location and functionality using the functional verification procedure below.

Do not proceed to production publication until the TestPyPI installation has been verified.

## 9. Publish to production PyPI

Open the ClockMesh Release workflow in GitHub Actions:

https://github.com/mcrooks83/ClockMesh/actions

Select **Run workflow**.

Select the `main` branch and provide the following inputs:

| Input | Example |
|---|---|
| Release version | `0.2.0` |
| Source run ID | Successful TestPyPI workflow run ID |

The production workflow checks that:

- The source workflow completed successfully.
- The source workflow was triggered by a tag push.
- The recorded release tag matches the requested package version.
- The source workflow belongs to the ClockMesh repository.
- The expected release workflow was executed.
- TestPyPI publication completed successfully.
- Exactly one matching, unexpired distribution artifact is available.

The production publication job downloads the original artifacts and verifies that the expected wheel and source distribution are present.

Where GitHub environment approval is configured and enforced, approve the production deployment after reviewing the release information.

The verified distributions are then published to production PyPI through Trusted Publishing.

The production workflow does not rebuild the library or change the release tag.

## 10. Verify production publication

Confirm that the release appears at:

https://pypi.org/project/clock-mesh/

Create a new virtual environment:

```bash
TEST_ENV="$(mktemp -d /tmp/clock-mesh-pypi.XXXXXX)"
python -m venv "$TEST_ENV"
```

Install the published version:

```bash
"$TEST_ENV/bin/python" -m pip install \
  --index-url https://pypi.org/simple/ \
  --no-cache-dir \
  clock-mesh==0.2.0
```

Run the functional verification procedure below.

Check dependency consistency:

```bash
"$TEST_ENV/bin/python" -m pip check
```

The expected result is:

```text
No broken requirements found.
```

The release is complete once the package has been successfully installed and verified from production PyPI.

## Functional verification

The following example verifies that the installed library can learn and apply an affine clock relationship.

Set the expected version to match the release under verification:

```bash
EXPECTED_VERSION=0.2.0
```

Execute the verification outside the development source tree:

```bash
(
  cd /tmp

  EXPECTED_VERSION="$EXPECTED_VERSION" \
    "$TEST_ENV/bin/python" - <<'PY'
import os
import clock_mesh
from importlib.metadata import version
from clock_mesh import AffineClockModel, ClockModelState

installed_version = version("clock-mesh")

assert installed_version == os.environ["EXPECTED_VERSION"]

model = AffineClockModel()

for i in range(31):
    source_time = i * 100_000
    reference_time_ns = (
        5_000_000_000 + source_time * 1_000
    )

    model.observe(source_time, reference_time_ns)

assert model.state == ClockModelState.TRACKING

assert abs(
    model.estimated_scale_ns_per_source_unit - 1000
) < 1e-6

assert model.map(3_000_000) == 8_000_000_000

print("Version:", installed_version)
print("Imported from:", clock_mesh.__file__)
print("State:", model.state)
print("Scale:", model.estimated_scale_ns_per_source_unit)
print("Mapped timestamp:", model.map(3_000_000))
print("All package checks passed.")
PY
)
```

Expected functional results:

```text
State: ClockModelState.TRACKING
Scale: 1000.0
Mapped timestamp: 8000000000
All package checks passed.
```

The imported module location should point to the temporary virtual environment.

## Publishing infrastructure

### GitHub environments

The repository uses two GitHub Actions environments.

| Environment | Purpose | Allowed refs |
|---|---|---|
| `testpypi` | Test publication | Tags matching `v*` |
| `pypi` | Production publication | `main` and tags matching `v*` |

Production publication is additionally restricted by the release workflow to manual dispatch from `main`.

Production environment approval should be enabled where supported. Verify that protection rules are effective before relying on them.

### Trusted Publishing

TestPyPI and production PyPI maintain separate Trusted Publisher configurations.

| Setting | TestPyPI | Production PyPI |
|---|---|---|
| Project | `clock-mesh` | `clock-mesh` |
| Owner | `mcrooks83` | `mcrooks83` |
| Repository | `ClockMesh` | `ClockMesh` |
| Workflow | `release.yml` | `release.yml` |
| Environment | `testpypi` | `pypi` |

Trusted Publishing uses short-lived authentication through GitHub Actions OIDC.

No persistent PyPI API tokens or repository publishing secrets are required.

Changes to the repository owner, repository name, workflow filename or environment names may require updating the Trusted Publisher configurations.

## Failed releases and recovery

### Build or test failure

If a release fails before publication, investigate and correct the underlying issue.

Do not bypass failing tests or distribution validation.

Confirm whether any distributions have already been uploaded before deciding whether the version can be reused.

### TestPyPI publication failure

Inspect the publication logs.

Check Trusted Publisher configuration, environment restrictions, distribution metadata and version availability.

If any distribution files have already been published, do not assume that deleting them will make their filenames reusable.

### Production publication failure

Inspect the workflow logs and determine whether any distribution files were uploaded.

If no files were uploaded, the production workflow may be retried using the original verified source run.

If publication was partial, determine which files are already available and resolve the remaining upload carefully. Do not rebuild or replace previously published distribution files.

### Expired distribution artifacts

The production workflow requires the original distribution artifacts from the successful TestPyPI run.

If those artifacts have expired, the normal promotion process cannot continue.

Do not silently substitute a new build. Prefer preparing and validating a new release version.

### Defective published release

Published distribution filenames cannot be reused.

Correct the defect and publish a new package version.

Where appropriate, consider yanking the defective release through PyPI rather than deleting it.

## Release checklist

- [ ] Version updated in `pyproject.toml`.
- [ ] Implementation and documentation reviewed.
- [ ] Full unit test suite passed.
- [ ] Wheel and source distribution built locally.
- [ ] Distribution metadata validated.
- [ ] Local wheel installation verified.
- [ ] Release changes merged into `main`.
- [ ] Matching annotated Git tag created and pushed.
- [ ] GitHub Actions build completed successfully.
- [ ] TestPyPI publication completed successfully.
- [ ] TestPyPI installation and functionality verified.
- [ ] Successful source workflow run ID recorded.
- [ ] Production publication triggered manually.
- [ ] Production PyPI publication completed successfully.
- [ ] Production installation and functionality verified.
- [ ] Dependency consistency verified.

## Initial release

ClockMesh `0.1.0` was published on 8 December 2026.

The first release established the independent Python distribution, MIT licensing, public documentation, automated distribution builds and Trusted Publishing to both TestPyPI and production PyPI.

Installation and basic clock-alignment functionality were verified from both package registries.

The initial TestPyPI release workflow is recorded at:

https://github.com/mcrooks83/ClockMesh/actions/runs/48005741375

The generalised release workflow was prepared following the initial publication and remains subject to verification during the next release.
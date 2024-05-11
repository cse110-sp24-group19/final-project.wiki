# CSE 110 Final Project Internal Documentation

## Branch Protection Rules on `main`
#### Require a pull request before merging

- All commits must be made to a non-protected branch and submitted via a pull request before they can be merged into a branch that matches `main`

#### Require approvals (1 approval)

- Pull requests targeting `main` require one approval and no changes requested before they can be merged.

#### Require status checks to pass before merging

- `run-lint`must pass before branches can be merged into `main`. When enabled, commits must first be pushed to another branch, then merged or pushed directly to `main` after status checks have passed.

- Require branches to be up to date before merging. This ensures pull requests targeting a matching branch have been tested with the latest code.
	- *We'll have to see how this goes, this is probably optional and disabling would speed things up a lot.*

#### Lock Branch

- `main` is read-only. Users cannot push to `main`

#### Do not allow bypassing the above settings

- The above settings will apply to administrators and custom roles with the "bypass branch protections" permission.
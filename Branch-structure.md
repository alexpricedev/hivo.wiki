# Branch structure

Hivo uses a simple branch structure:
* `master` - Production branch (currently live on [hivo.io](hivo.io))
* `develop` - Development branch
* `feature/<feature_name>` - Feature specific branches, should correspond to specific `feature` issues on GitHub.
* `hotfix/<issue_number>` - Issue branches linking to fixes of single issues on Github.

`feature/` and `hotfix/` branches should be merged to `develop` when feature is complete or issue is fixed.

The `develop` branch should be merged to `master` when pushing to production.

### `master` pre-merge checks

1. `develop` passes all tests
2. Updated `package.json` version number
3. Assigned a corresponding tag to `master`
    * `git tag -a v1.0.0 -m "<simple_message>"`
    * `git push origin v1.0.0`
4. Development log should be updated


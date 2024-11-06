1. Create a pull request to pull any `feature/feature-name` branches into the `develop` branch
2. Test develop branch locally and in CI
3. When tests pass, create a new pull request to merge `develop` into `main`
4. Test main branch locally and in CI
5. When tests pass, goto the releases page and draft a new release
6. Create a new release
   * Click Choose Tag, and create a new tag using SEMVER (ex: vMajor.Minor.Hotfix -> v1.2.3)
   * Title the release `Excelsior Design System vn.n.n-alpha`
   * Draft detailed release notes 
   * Publish release
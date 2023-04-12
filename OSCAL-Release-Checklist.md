# Purpose

This page is for NIST OSCAL Team members to know how they perform quality checks on releases [as we follow our branch, version, and release guidance](https://github.com/usnistgov/OSCAL/blob/main/versioning-and-branching.md). This page documents for staff how to quality check a release from the appropriate release branch before it is merged and tagged as ready.

## Hotfix Branches

You will apply one or more PRs targeting the `release-X.Y` branch so that you can add a bug fix, so for `v1.0.9` you would use this method to fix a bug with high priority and not merge any new functionality by targeting `release-1.0`. At the end you would have `release-1.0` branch be updated and tagged for `v1.0.10` release.

- [ ] Create PR(s) and with a target branch of `release-X.Y`, **not `main`**: `git clone git@github.com:usnistgov/OSCAL.git -b pr-branch-for-release ./your/choice/of/path/to/branch-for-release && pushd !$`.
- [ ] Set up the branch on your workstation locally and set up the development containers: `pushd build && docker compose up -d && docker compose exec cli /bin/bash`.
- [ ] Simulate the build and testing process locally for quality control:
  - [ ] Validate source code definitions of OSCAL models against their schemas: `./build/ci-cd/validate-metaschema.sh -v`.
  - [ ] Generate schemas: `./build/ci-cd/generate-schema.sh -v`
  - [ ] Generate reference docs for different model versions and this latest version (pretend it is in `main`, or the diff will be misleading): ` ./build/ci-cd/generate-model-documentation.sh -b main -v`
  - [ ] Generate updated documentation for profile resolution specification (only if relevant to PR, if not skip, details below): `./build/ci-cd/generate-specification-documentation.sh -v`
  - [ ] Generate updated content converters: `./build/ci-cd/generate-content-converters.sh -v`
- [ ] Review the diff by examining it locally or creating a derived branch (`git checkout $(git branch --show-current)-artifacts && git push origin` that branch side-by-side with this PR branch and review the diff in GitHub. (Example release PR to merge [usnistgov/OSCAL#1736](https://github.com/usnistgov/OSCAL/pull/1736) and throwaway branch to reviewing resulting auto-generated content before merge and drop once completed [usnistgov/OSCAL#1737](https://github.com/usnistgov/OSCAL/pull/1737))
- [ ] Update the OSCAL submodule in oscal-content by creating a branch from `main`, open a PR targeting the `main` branch and review CI/CD tests as a final integration test.

## Important Notes

### Why skip the profile specification resolution step when prepping a build?
Currently, [the stylesheet template that generates each anchor `id` in HTML for each section of the specification](https://github.com/usnistgov/OSCAL/blob/320c6078ede5418a18c65b848f9b64967276172c/src/specifications/profile-resolution/specml-html-xslt1.xsl#L38-L42) in a `<h3/>` header will use the XSLT 1.0 `generate-id()` function. This function, per the specification, will generate a unique ID for the XML node (underlying the specification in the adjacent `.specml` file) but given the context of the document and tree changes the `id` in that position will change almost every run.
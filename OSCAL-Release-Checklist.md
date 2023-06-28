# Purpose

This page is for NIST OSCAL Team members to know how they perform quality checks on releases [as we follow our branch, version, and release guidance](https://github.com/usnistgov/OSCAL/blob/main/versioning-and-branching.md). This page documents for staff how to quality check a release from the appropriate release branch before it is merged and tagged as ready.

## Hotfix Branches

You will apply one or more PRs targeting the `release-X.Y` branch so that you can add a bug fix, so for `v1.0.9` you would use this method to fix a bug with high priority and not merge any new functionality by targeting `release-1.0`. At the end you would have `release-1.0` branch be updated and tagged for `v1.0.10` release.

- [ ] Create PR(s) and with a target branch of `release-X.Y`, **not `main`**: `git clone git@github.com:usnistgov/OSCAL.git -b pr-branch-for-release ./your/choice/of/path/to/branch-for-release && pushd !$`.
- [ ] Make sure before you proceed, make sure your submodules are current with `git submodule update --init --recursive`!
- [ ] Set up the branch on your workstation locally and set up the development containers: `pushd build && docker compose up -d && docker compose exec cli /bin/bash`.
- [ ] Simulate the build and testing process locally for quality control:
  - [ ] Validate source code definitions of OSCAL models against their schemas: `./build/ci-cd/validate-metaschema.sh -v`.
  - [ ] Generate schemas: `./build/ci-cd/generate-schema.sh -v`
  - [ ] Generate reference docs for different model versions and this latest version (pretend it is in `main`, or the diff will be misleading): ` ./build/ci-cd/generate-model-documentation.sh -b main -v`
  - [ ] Generate updated documentation for profile resolution specification (only if relevant to PR, if not skip, details below): `./build/ci-cd/generate-specification-documentation.sh -v`
  - [ ] Generate updated content converters: `./build/ci-cd/generate-content-converters.sh -v`
- [ ] Review the diff by examining it locally or creating a derived branch (`git checkout $(git branch --show-current)-artifacts && git push origin` that branch side-by-side with this PR branch and review the diff in GitHub. (Example release PR to merge [usnistgov/OSCAL#1736](https://github.com/usnistgov/OSCAL/pull/1736) and throwaway branch to reviewing resulting auto-generated content before merge and drop once completed [usnistgov/OSCAL#1737](https://github.com/usnistgov/OSCAL/pull/1737))
- [ ] Update the OSCAL submodule in oscal-content by creating a branch from `main`, open a PR targeting the `main` branch and review CI/CD tests as a final integration test.

## What do I look for in a quality check (QC)?

To be clear up front: there will be no exhaustive, detailed guidance on how to definitively spot a quality control issue when performing this final review. As you increase your experience with the codebase, the CI/CD automation, and their relationship in the release process, you will get a better sense for what is a potentially low-risk change and what is a potentially high-risk change. This section provides a high level overview.

### What specifically am I checking?

1. Any changes to the Metaschema modules with model definitions for OSCAL models (`./src/metaschema`)
1. Any changes to the generated schema output (in `./json/schema` and `./xml/schema`)
1. Any changes to the generated documentation for the models (in `./docs/content/reference`)
1. Any changes to the content converters (in `./json/convert` and `./xml/convert`)

For a release, there may be changes to Markdown documentation (anywhere in repo) or website page content (anything in `./docs/content`, but not what is in `./docs/content/reference`; only the other directories in this context), but those changes are *most often* not important to a release. Those changes will, outside of the release creation process summarized here, be promoted to `main` and added to the `nist-pages` branch to be published to pages.nist.gov. They are part of the changes but not formally part of the release branch, its tagged commit, or the release bundle archives generated from the the important artifacts itemized above.

### What changes are often important?

1. Any addition, change, or removal of a part of the Metaschema modules
1. Any addition, change, or removal of a part of the schemas you cannot determine is directly linked to a change in 1
1. Invalid schemas generated from 1
1. Any addition, change, or removal of a part of the generated reference documentation for the models you cannot determine is directly linked to a change in 1
1. Generated catalogs and/or example content in the oscal-content repository (i.e. those not in the `./src` directory) that doesn't validate against the JSON schemas or XML schemas

### What changes are often not important?

1. Adding or removing individual spaces that are not in documentation strings of the Metaschema modules or schemas
1. Adding or removing blank lines to the Metaschema modules or schemas
1. Indentation of lines in the Metaschema modules or schemas with nearly identical syntax or content

## FAQ

### Why skip the profile specification resolution step when prepping a build?
Currently, [the stylesheet template that generates each anchor `id` in HTML for each section of the specification](https://github.com/usnistgov/OSCAL/blob/320c6078ede5418a18c65b848f9b64967276172c/src/specifications/profile-resolution/specml-html-xslt1.xsl#L38-L42) in a `<h3/>` header will use the XSLT 1.0 `generate-id()` function. This function, per the specification, will generate a unique ID for the XML node (underlying the specification in the adjacent `.specml` file) but given the context of the document and tree changes the `id` in that position will change almost every run.
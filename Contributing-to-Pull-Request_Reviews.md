# Background
The OSCAL project thrives on collaboration. While NIST staff and automated tools like Dependabot maintain the core repositories, community participation is essential for a robust and secure standard. This guidance outlines the procedure for community members' review of Pull Requests (PRs), whether they are submitted by automated dependency updates or contributor-submitted enhancements.

# Community Participation in Reviews
Any individual is welcome and encouraged to contribute to the OSCAL project by reviewing open Pull Requests; peer review is a vital part of our quality control and security posture. Proposed features that may impact organizational or individual community members are carefully evaluated by the NIST OSCAL team, which remains committed to supporting the global OSCAL community. 

For high-impact or controversial PRs, reviews are actively solicited through different channels from established communities (e.g., OSCAL Foundation, CNCF, FINOS). To ensure the standard reflects global requirements and technical consensus:

**Community Endorsements**: Reviews submitted by established communities (e.g., OSCAL Foundation, CNCF, FINOS) are expected.

**Weighted Consensus**: In instances where a proposed solution or architectural change is controversial, reviews from these representative bodies will be given higher weight, provided the review:
1. Represents the official view of the majority of that community’s members.
1. Was reached through a documented consensus process among its members.

# Procedure for Reviewers
NOTE: Reviewers should check for activity across [all core OSCAL repositories](https://pages.nist.gov/OSCAL/about/projects/). Use the following checklist as a standard for high-quality reviews.

### 1. Identify and Assign
Navigate to the Pull Requests tab of the relevant repository.

To help the team coordinate, select your GitHub account as the assignee (or leave a comment stating you are reviewing) so others can focus on unaddressed PRs.

For dependency updates, you can [filter on the dependencies label](https://www.google.com/search?q=%5Bhttps://github.com/usnistgov/OSCAL/pulls%3Fq%3Dis%253Apr%2Bis%253Aopen%2Blabel%253Adependencies%5D(https://github.com/usnistgov/OSCAL/pulls%3Fq%3Dis%253Apr%2Bis%253Aopen%2Blabel%253Adependencies)).

### 2. Verify the Target Branch
Ensure the PR targets the correct branch (typically `develop` for new features or configurations).

If a PR has a merge conflict or an "Update branch" button is visible, ask the contributor to rebase. For Dependabot PRs, you can trigger this by commenting: `@dependabot rebase`.

### 3. Evaluate the Changes
Review the "Files Changed" tab. For code or schema changes, ensure they align with the [OSCAL Metaschema](https://www.google.com/search?q=https://pages.nist.gov/OSCAL/concepts/metaschema/) and project goals.

For dependency updates, review the release notes or commit summaries provided in the PR description. If official release notes are hosted externally (e.g., Saxon XSLT), make a best-effort attempt to locate them to identify potential breaking changes.

If changes appear reasonable, test locally the changes.
1. clone locally the repo, 
1. checkout the branch the PR is submitted against. This is the `develop` branch in the majority of cases. 
1. create locally a new branch from the develop branch (e.g. `pr-xxx-review`). 
1. pull the proposed changes locally and merge them 
1. build and validate the artifacts (check for error)
1. review the results and build confidence the proposed PR changes are adequate.

### 4. Continuous Integration (CI) and Validation
Ensure all GitHub Actions workflows have a green checkmark.

CI-CD: For changes affecting build scripts, attempt to run validate-metaschema.sh or relevant scripts in the build/ci-cd directory.

Website/Hugo: For documentation changes, ensure the website generation and preview workflows pass.

Schema/Java: For XSLT or Java-based tooling, verify that the Metaschema artifact and model documentation generate as intended.

### 5. Final Approval
If the PR meets all technical requirements, has no security risks, and all CI checks pass, submit your review with an `Approve` status. If you identify errors or issues with he PR, you can leave a comment documenting your findings and select `Request Changes` status.

## Note on Controversy 
If you notice significant disagreement on a PR, please flag it and reference any relevant community consensus (e.g., CNCF/Foundation positions) as noted in the "Community Participation" section above. 
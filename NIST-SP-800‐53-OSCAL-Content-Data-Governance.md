# Summary

Per [ADR 8](https://github.com/usnistgov/OSCAL/pull/1947/files), this guidance exists so that NIST OSCAL Team developers can have clear expectations on how to review and prepare profiles, catalogs, and examples. As the primary data owner of the official representation of NIST SP 800-53A and SP 800-53B are staff in the [SERM Group](https://csrc.nist.gov/Groups/Computer-Security-Division/Security-Engineering-and-Risk-Management). Given below criteria, there are criteria where the SERM Group must be consulted before some releases.  

# Change Criteria

If any OSCAL catalog, profile, or resolved catalogs should align with the textual content of the controls and related tables for the SP 800-53 document (which includes textual and table-based description of 800-53B baseline profiles) and assessment methods for controls in 800-53A. This means the control and assessment content, and relevant tables for only those portions of the documents. For the SP 800-53 document (which includes the 800-53 catalog and the 800-53B baseline profiles), the front matter is everything excluding "THE CONTROLS," "REFERENCES," and tables in "THE CONTROL SUMMARIES" section. In the 800-53A document, the front matter is everything except the "SECURITY AND PRIVACY ASSESSMENT PROCEDURES" and "REFERENCES" section.

Other than front-matter, OSCAL catalogs, profiles, and resolved catalogs may have "upstream changes" (to the official data in SP 800-53 and 800-53A documents relevant to OSCAL not in front matter) and OSCAL-specific changes.

When an upstream change occurs, initiated by either SERM or the NIST OSCAL Team, the NIST OSCAL Team should brief a SERM Group staff member and confirm via written communication the changes are acceptable for a coordinated release. For the OSCAL Team, this would constitute a major or minor release.

# OSCAL Team Release Review


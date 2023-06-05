# Background

The link-check.yml workflow is used to check links in markdown documents. 

# What triggers link checking?

The link checking is triggered by a cronjob scheduled GitHub Action workflow. The job runs every day at 0800 UTC (0400 EST).

# Checklist
1. Search the usnistgov/OSCAL repo for "Scheduled Check of Markdown Documents..."
1. Check the github-action comment for the results: 
- links with a ✓ indicate that no issue was found
- links with a ✖ indicate an error occurred ,
- links with a / indicate ???
1. Check for false positives by clicking the links with errors

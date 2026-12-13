---
agent: ""
description: "Initial database schema required by the planning system"
---

# Initial Database Schema Required by the Planning System

This instruction provides unified conventions and recommendations for common LYRASOFT project practices and database operations in the Windwalker framework.
The generated schema is normally a YAML file, which can later be used with the `windwalker mig:from xxx.yml` command to generate migration files and entities.

## Steps

- A sub-agent may execute the task, with the main agent responsible for reviewing the quality and results.
- Follow all steps in this document: <https://lyrasoft.atlassian.net/wiki/x/OAAWZg>
- Additional references:
  - Table design principles and the `mig:from` command skill: <https://lyrasoft.atlassian.net/wiki/x/AQCNow>
- When finished, store the YAML file in `.agents/plans/db/`.

# Verification

- Perform the review according to this document: <https://lyrasoft.atlassian.net/wiki/x/OAAWZg>

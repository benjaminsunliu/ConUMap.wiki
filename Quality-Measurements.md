**TO BE UPDATED EACH SPRINT**

_At the end of each Sprint record the values for each of the following metrics:
size, duplication, documentation, complexity, technical debt, security vulnerabilities, and code convention violations.
You should take actions in each Sprint to improve these metrics. List the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations have been addressed. Link to your Refactoring report actions taken to improve complexity, duplication, readability and other design/code quality metrics.
Finally, create a chart showing the evolution of each metric over the Sprints._

# Quality Measurement Metrics

## Birds Eye View

This is an overview of all the quality metrics for the app, updated after each sprint.

### Official Documentation Size

![alt text](./assets/quality-measurements/image-1.png)

### Size & Duplication on new code

![alt text](./assets/quality-measurements/image.png)

### Internal Documentation Size

![alt text](./assets/quality-measurements/image-3.png)

### Code convention violations

![alt text](./assets/quality-measurements/image-2.png)

### Security Vulnerabilities

![alt text](./assets/quality-measurements/image-4.png)

### Project Complexity

![alt text](./assets/quality-measurements/image-5.png)

## Sprint 1 & 2

1. Core Metrics (From SonarQube)

- Size: 22 493
- Duplication: 0.0%
  - Only duplicated code comes from `theme.ts` for light mode vs dark mode colours. It has been deemed acceptable.
- Documentation: 1.5%
  - We might need more comments...
- Complexity:
  - Cyclomatic Complexity: 158
  - Cognitive Complexity: 64
- Technical Debt:
  - Estimated effort to fix
    - Reliability Issues: 15 min
    - Maintainability Issues: 1h15
    - Total: 1h30
- Security Vulnerabilities:
  - 0 security hotspots (3 deemed safe)
- Code Convention Violations:
  - 12 code smells

1. Addressed Issues (Commits & PRs)

- Technical Debt & Security Fixes:

  - https://sonarcloud.io/project/security_hotspots?status=SAFE&id=benjaminsunliu_ConUMap
  - check the security hotspots deemed safe

- Refactoring Actions (Complexity, Duplication, Readability): N/A

1. Evolution Data (For Wiki Charting)

- Current Debt: 1h30
- Current Vulnerabilities: Listed above
  - 0 security hotspots (3 deemed safe)
  - 3 reliability issues
  - 12 maintainability issues
- Current Complexity: Listed above
  Check for all metrics & details: https://sonarcloud.io/summary/overall?id=benjaminsunliu_ConUMap&branch=master

## Sprint 3

No new issues were merged into master and no issues in master were fixed either so the statistics are the same as above. Specific issues were addressed during PR reviews and never made it to master.

| Improvement Effort                                            | Reference                                                                                                     |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Fix technical debt of catastrophic backtracking vulnerability | [COMMIT](https://github.com/benjaminsunliu/ConUMap/pull/100/changes/a525d276547bd3d61e2f3688edf6e0f39703f35f) |
| Remove dead code                                              | [COMMIT](https://github.com/benjaminsunliu/ConUMap/pull/100/changes/431db5da68426f9c10e9483bba24d30e21939d3e) |
| Update package depedancies to keep vulnerabilities up to date | [COMMIT](https://github.com/benjaminsunliu/ConUMap/pull/100/changes/60da9f3d7df0814fcfd31e61cce86f3f4492fa3a) |
| Address cognitive complexity in ternary operator              | [COMMIT](https://github.com/benjaminsunliu/ConUMap/pull/100/changes/c62c62f142a3fe11d93cec01b6ef522dc15a97ba) |
| Remove mutability of objects code dept                        | [COMMIT](https://github.com/benjaminsunliu/ConUMap/pull/124/changes/6ece32e1de45e98d82640f97f0efed58e588435c) |

## Sprint 4

<img width="831" height="544" alt="image" src="https://github.com/user-attachments/assets/ec8e6fcc-ab26-4794-a4d4-1a796c7627a4" />

- Size: 8062 new lines
- Duplication: 0.0%
- Documentation: 3.6%
- Complexity:
  > Cyclomatic: 503
  > Cognitive: 268
- Technical Debt:
  > Reliability Issues: 0 min
  > Maintainability Issues: 5 min
- Security Hotspots: 0
- 1 Code Smells

## Release 2

During this release, we have adopted a more proactive approach to addressing Sonar Issues. For all PR's, we solved and address all issues before merging. This resulted in no new issues being merged into our master branch. We have also done a PR dedicacted to solving all issues from Release 1.

In future releases, we plan on keeping this approach to avoid accumulating issues and to keep our repo clean, safe and maintainable.

## Sprint 5

![alt text](./assets/quality-measurements/image-7.png)

- Size: 9,380 lines
- Duplication: 0.0%
- Documentation: 4.2%
- Complexity:
  > Cyclomatic: 624
  > Cognitive: 342
- Technical Debt:
  > Reliability Issues: 0 min
  > Maintainability Issues: 8 min
- Security Hotspots: 0
- 2 Code Smells

## Sprint 6

<img width="1142" height="681" alt="image" src="https://github.com/user-attachments/assets/4a6b903d-3ab4-4615-91b2-ce4e7e71358c" />

Size: 24082 new lines

Duplication: 0.6%

Documentation: 2.8%

Complexity:
Cyclomatic: 1346
Cognitive: 741

Technical Debt:
- Reliability Issues: 0 min
- Maintainability Issues: 0 min

Security Hotspots: 0

0 Code Smells

## Release 3
During this release, we have kept the same proactive approach to addressing Sonar Issues. For all PR's, we solved and address all issues before merging. This resulted in no new issues being merged into our master branch.

As a result we end the release with no issues.
This approach helped us avoid accumulating issues and to keep our repo clean, safe and maintainable.



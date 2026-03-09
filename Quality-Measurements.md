**TO BE UPDATED EACH SPRINT**

_At the end of each Sprint record the values for each of the following metrics:
size, duplication, documentation, complexity, technical debt, security vulnerabilities, and code convention violations.
You should take actions in each Sprint to improve these metrics. List the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations have been addressed. Link to your Refactoring report actions taken to improve complexity, duplication, readability and other design/code quality metrics.
Finally, create a chart showing the evolution of each metric over the Sprints._

# Quality Measurement Metrics

## Birds Eye View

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

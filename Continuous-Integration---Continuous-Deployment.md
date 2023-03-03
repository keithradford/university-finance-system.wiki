# CI/CD 
## Continuous Integration (CI)
CI for our application is fully implemented via GitHub actions. This tool allows us to build custom workflows which directly integrate with GitHub. Since we are using GitHub for this project, it is the perfect choice for CI. The direct integration with GitHub means these workflows can be automatically run when pull requests are created, which is what is done. Therefore all contributed code must run through the CI pipeline before being deployed.
### Linting
The first step of CI is linting. This is the process of checking code to ensure the code conforms to a standardized format. This keeps the code readable which increases maintainability of the project. If the code conforms to a format, every contributor will have a universal understanding of how code is formatted. Furthermore, it helps with security as it will raise a warning if there are `console.log`'s that have been forgotten.
### Unit Tests
For CI to pass, all unit tests must pass. This is crucial as it verifies that any changes made to the code do not break it.
### Build
The last step of the main CI workflow is building.
### Security Check
## Continuous Deployment (CD)
### Preview Builds
### Deploy to Vercel
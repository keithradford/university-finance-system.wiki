# CI/CD 
This Wiki page contains a full breakdown of the University Finance System's CI/CD pipeline.
## Continuous Integration (CI)
CI for our application is fully implemented via GitHub actions. This tool allows us to build custom workflows which directly integrate with GitHub. Since we are using GitHub for this project, it is the perfect choice for CI. The direct integration with GitHub means these workflows can be automatically run when pull requests are created, which is what is done. Therefore all contributed code must run through the CI pipeline before being deployed.
### Linting
The first step of CI is linting. This is the process of checking code to ensure the code conforms to a standardized format. This keeps the code readable which increases maintainability of the project. If the code conforms to a format, every contributor will have a universal understanding of how code is formatted. Furthermore, it helps with security as it will raise a warning if there are `console.log`'s that have been forgotten.
### Unit Tests
The next step for CI, is to run all unit tests. This is crucial as it verifies that any changes made to the code do not break it. When a pull request is made tests are run using Jest a JavaScript testing framework. All unit tests need to pass to continue.
### Build
The last step of the main CI workflow is building the web application. If the build is successful it will continue on to the next step. If it is not, an error will occur and will need to be resolved prior to continueing.
### Security Check
After building, the next step in the CI process is security checks. Security checks are important to prevent cybersecurity risks. The code is analyzed using CodeQL, a tool developed by Github to automate security checks. CodeQL will detect vulnerabilities such as XSS, bugs and other errors. It will then alert the user if there it detects a problem. Otherwise it will continue through the pipeline.
## Continuous Deployment (CD)
### Preview Builds
Upon the creation of any pull request, a preview build is generated. Using the code changes in the pull request, the application is built and deployed to a temporarily generated URL. This allows reviewers to view the changes in a simulated environment without having to pull the branch and run it locally. Furthermore, since a local development environment can differ from how a production environment will function, the preview build allows for further testing by the developer.

For more information on preview builds see the [Vercel docs](https://vercel.com/docs/concepts/deployments/preview-deployments).
### Deploy to Vercel
After a pull request is approved and CI has passed, the code can be merged into the `main` branch. Upon the merging of the code, the deployment process automatically begins. The new state of the codebase is built, deployed, and served at https://university-finance-system.vercel.app/. Through code review and CI, deployments are well protected from receiving faulty changes. However, if we had additional resources, a staging environment would be ideal. This would allow the initial deployment to go through a final testing environment before being fully released to production.

For more information on deployment see the [Vercel docs](https://university-finance-system.vercel.app/).

## How it is Helping
## Why These Tools?
#Play 10: Automate Testing and Deployments
Today, developers write automated scripts that can verify thousands of scenarios in minutes and then deploy updated code into production environments multiple times a day. They use automated performance tests which simulate surges in traffic to identify performance bottlenecks. While manual tests and quality assurance are still necessary, automated tests provide consistent and reliable protection against unintentional regressions, and make it possible for developers to confidently release frequent updates to the service.

##Checklist
- [x] 1. Create automated tests that verify all user-facing functionality
> We created automated end-to-end tests using Protractor (consult the [Development Guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md) for more details).

- [x] 2. Create unit and integration tests to verify modules and components
> As part of our [Definition of Done](https://github.com/kpmg-agile/ca-pqvp/wiki/Definition-Of-Done-(DOD)), unit and integration tests must be checked in with code changes. We use Jasmine as the test framework, Karma for unit tests, and Protractor for end-to-end tests (consult the [Development Guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md) for more details).

- [x] 3. Run tests automatically as part of the build process
> As part of our Continuous Integration process, unit tests are triggered automatically once a developer checks code into their feature branch on Github, and the results of the build pipeline are automatically pushed to a slack channel for the team to review.

- [x] 4. Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques
> As part of our Continuous Integration process, once the technical architect approves and merges a code change to the master branch the code is automatically deployed to the development environment. A similar process, including approval from the Product Owner, is used to automatically deploy a build to the testing and production environments. This is all accomplished using Github, Jenkins, and Docker.

- [x] 5. Conduct load and performance tests at regular intervals, including before public launch
> TBD

##Key Questions
1. What percentage of the code base is covered by automated tests?
> TBD

2. How long does it take to build, test, and deploy a typical bug fix?
> Not including the Technical Architect approval that must occur, an automated build, test, and deploy to Development Environment takes about forty minutes.

3. How long does it take to build, test, and deploy a new feature into production?
> Not including the Product Owner approval that must occur, an automated build, test, and deploy to Production takes about forty minutes.

4. How frequently are builds created?
> As part of our Continuous Integration process, a build is created every time a developer commits code.

5. What test tools are used?
> We are using a customized front end that utilizes Jasmine, Karma, and Protractor.

6. Which deployment automation or continuous integration tools are used?
> We are using Github, Jenkins, and Docker as the core components of our continuous integration process.

7. What is the estimated maximum number of concurrent users who will want to use the system?
> TBD

8. How many simultaneous users could the system handle, according to the most recent capacity test?
> TBD

9. How does the service perform when you exceed the expected target usage volume? Does it degrade gracefully or catastrophically?
> TBD

10. What is your scaling strategy when demand increases suddenly?
> TBD

#US Digital Services Playbook

1. [Play 1 Understand what people need](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-1)
2. [Play 2 Address the whole experience, from start to finish](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-2)
3. [Play 3 Make it simple and intuitive](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-3)
4. [Play 4 Build the service using agile and iterative practices](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-4)
5. [Play 5 Structure budgets and contracts to support delivery](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-5)
6. [Play 6 Assign one leader and hold that person accountable](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-6)
7. [Play 7 Bring in experienced teams](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-7)
8. [Play 8 Choose a modern technology stack](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-8)
9. [Play 9 Deploy in  flexible hosting environment](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-9)
10. [Play 10 Automate testing and deployments](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-10)
11. [Play 11 Manage security and privacy through reusable processes](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-11)
12. [Play 12 Use data to drive decisions](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-12)
13. [Play 13 Default to open](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-13)
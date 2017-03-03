#Problem Statement - Prototype A

The working prototype will be an application that will allow authorized users to compare and order end-user computing hardware (e.g., desktops, laptops, monitors), software (e.g., office productivity tools), and related services from pre-established state contracts, and allow authorized users to cancel, track and analyze their orders. 

In addition, the working prototype will provide the authorized administrative users who are employees of state’s lead purchasing organizations – the Department of General Services and the Department of Technology – with the ability to publish product and service information and track, analyze and visualize order data. 

The working prototype does not need to implement any authentication or authorization against an external directory or authentication mechanism.

##Compliance with Requirements


### a. Assigned one (1) leader and gave that person authority and responsibility and held that person accountable for the quality of the prototype submitted;
> Product Owner Ben Rogers is the (1) leader.

### b.Assembled a multidisciplinary and collaborative team that includes, at a minimum, five (5) of the labor categories as identified in Attachment B: PQVP DS-AD Labor Category Descriptions;
> 
1. Product Manager – Ben Rogers
2. Technical Architect – Robert Levy
3. Interaction Designer/User Researcher/Usability Tester – Ryan Lee
4. Writer/Content Designer/Content Strategist – Cory Fritzsching, David Wolf
5. Visual Designer – Ryan Lee
6. Front End Web Developer – Casey Rayl, Nick Pierce, Robert Levy
7. Backend Web Developer – Sandeep Pedditi, Bhavesh Jain
8. DevOps Engineer – Chris Robinson, Sikender Mohammed
9. Security Engineer
10. Delivery Manager
11. Agile Coach – Matt Kwong
12. Business Analyst – Stacy Lee, Simon Chen
13. Digital Performance Analyst

### c. Understood what people needed, by including people in the prototype development and design process;
> Identified [6 Users](https://github.com/kpmg-agile/ca-pqvp/wiki/User-Interview-participants:) to serve as interviewees, design reviewers, and usability testers. Their feedback at each iteration informed the goals of the next.  As design wireframes and full fidelity comps evolved, our users leveraged KPMG's proprietary [Cycle tool](https://www.youtube.com/watch?v=ExHlOl7m0U0) to provide ongoing feedback.  Cycle allows users to interact with design concept as "clickable prototypes" and provide comments to the design team in the form of annotations.

### d. Used at least a minimum of three (3) “user-centric design” techniques and/or tools;
> We used multiple “user-centric design” tools including User Interviews ([#1](https://github.com/kpmg-agile/ca-pqvp/wiki/User-Interview-%231-(Auth))/[#2](https://github.com/kpmg-agile/ca-pqvp/wiki/User-interview-%232-(Admin))/[#3](https://github.com/kpmg-agile/ca-pqvp/wiki/User-interview-%233-(Auth))/[#4](https://github.com/kpmg-agile/ca-pqvp/wiki/User-Interview-%234-(Admin))), [User Stories](https://github.com/kpmg-agile/ca-pqvp/labels/story), [User Personas](https://github.com/kpmg-agile/ca-pqvp/wiki/Persona-Structure-(Draft-In-Process)), Workflow Diagrams, KPMG Cycle, and [Usability Testing](https://github.com/kpmg-agile/ca-pqvp/wiki/Usability-Testing-Notes).

### e. Used GitHub to document code commits;
> Our [GitHub Repository](https://github.com/kpmg-agile/ca-pqvp).

### f. Used Swagger to document the RESTful API, and provided a link to the Swagger API;<br>
> Authored API specs in RAML and converted to Swagger via a raml2swagger script ([Issue 71](https://github.com/kpmg-agile/ca-pqvp/pull/71), [RAML spec](https://github.com/kpmg-agile/ca-pqvp/tree/master/raml), [RAML docs](https://jenkins.calproc.website/job/SIT/job/4_Gather_Reports/lastSuccessfulBuild/artifact/docs/raml/index.html), [Swagger Spec](https://github.com/kpmg-agile/ca-pqvp/tree/master/swagger), [SwaggerHub](https://app.swaggerhub.com/api/robertlevy/KPMG-Agile-CALPROC/1)).  In addition to authoring specs for RESTful APIs, our standard software approach heavily leverages tools that parse these specs.  This includes automatic code generation of mock services (so UI development can proceed before backend systems are ready), a NodeJS intercepter that validates requests/responses against schemas (to identify defects quickly), and client-side wrappers around the API (to expedite development).

### g. Complied with Section 508 of the Americans with Disabilities Act and WCAG 2.0;<br>
>  Incorporated standards from http://usability.gov and http://standards.usa.gov into our design, including Section 508 and WCAG 2.0 compliance. See [Design Links](https://github.com/kpmg-agile/ca-pqvp/wiki/Design-Links) for more details on these standards.  By leveraging accessibility-optimized npm packages including USWDS and Bootstrap, issues were minimized.  Testing was performed with two tools, [Chrome Accessibility extension](https://chrome.google.com/webstore/detail/accessibility-developer-t/fpkknkljclfencbdbgkenhalefipecmb?hl=en) and (HTML_CodeSniffer)[http://squizlabs.github.io/HTML_CodeSniffer/].  All errors (and appropriate warnings) identified by these tools were promptly addressed.

### h. Created or used a design style guide and/or a pattern library;<br>
> Used a design style guide based on U.S. Web Design Standard, 18F Content Guide, and Usability.gov.  See [Design Links](https://github.com/kpmg-agile/ca-pqvp/wiki/Design-Links) for more details on these standards.  The USWDS npm package is heavily utilized in our implementation.

### i. Performed usability tests with people;
> Find more details in our [Design Plan](https://github.com/kpmg-agile/ca-pqvp/wiki/Design-Plan) and our [Usability Test Notes](https://github.com/kpmg-agile/ca-pqvp/wiki/Usability-Testing-Notes).

### j. Used an iterative approach, where feedback informed subsequent work or versions of the prototype;
> We started with initial wireframes and workflows, moved to a clickable high fidelity design, then to usability testing to source feedback for the next iteration in design/prototype. Find more details in our [Design Plan](https://github.com/kpmg-agile/ca-pqvp/wiki/Design-Plan).

### k. Created a prototype that works on multiple devices, and presents a responsive design;
> Our prototype employs a responsive design that gives a consistent experience between desktop, laptop, tablet, and smartphone devices.

### l. Used at least five (5) modern2 and open-source technologies, regardless of architectural layer (frontend, backend, etc.);
> Some are listed here, but consult the [Development Guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md) for details on all the technologies used.
* Jenkins 2.6.1 – 10/13/2016
* Nagios 4.2.4 – 12/7/2016
* Angular 2.4 – 12/20/2016
* NodeJS 7.5 – 1/31/2017
* Neo4j 3.0 - 4/26/2016
* Docker 1.13.1 – 2/8/2017

### m. Deployed the prototype on an Infrastructure as a Service (IaaS) or Platform as Service (PaaS) provider, and indicated which provider they used;
> Prototype is deployed on Microsoft Azure in an IaaS configuration.

### n. Developed automated unit tests for their code;
> Developed unit tests using Jasmine, Karma, Protractor, and ESLint.  Reports are made available (from Jenkins)[https://jenkins.calproc.website/job/SIT/job/4_Gather_Reports/lastSuccessfulBuild/artifact/reports/index.html].

### o. Setup or used a continuous integration system to automate the running of tests and continuously deployed their code to their IaaS or PaaS provider;
> We’ve setup a continuous integration system using Jenkins and Github to automatically run tests and deploy code to Azure ([Issue #70](https://github.com/kpmg-agile/ca-pqvp/issues/70))

### p. Setup or used configuration management;
> Github was used to track and control changes to the source code (Our [GitHub Repository](https://github.com/kpmg-agile/ca-pqvp)).

### q. Setup or used continuous monitoring;
> We are using Nagios, GoAccess, and Azure built-in tools for continuous monitoring.

### r. Deployed their software in an open source container, such as Docker (i.e., utilized operating-system-level virtualization);
> We are using Docker for operating system-level virtualization.

### s. Provided sufficient documentation to install and run their prototype on another machine; and
> We have provided this documentation in our [Development Guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md).

### t. Prototype and underlying platforms used to create and run the prototype are openly licensed and free of charge.
> Yes, consult the [Development Guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md) for more details.

##US Digital Services Playbook

Per "Attachment 1: PQVP DS-AD Working Prototype and Technical Approach Requirements (2) Technical Approach" we have followed the  US Digital Services Playbook, where applicable, to our approach to building the prototype.

Click the links below to see the different Plays from the US Digital Services Playbook, and how we used them.

* [Play 1 Understand what people need](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-1)
* [Play 2 Address the whole experience, from start to finish](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-2)
* [Play 3 Make it simple and intuitive](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-3)
* [Play 4 Build the service using agile and iterative practices](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-4)
* [Play 5 Structure budgets and contracts to support delivery](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-5)
* [Play 6 Assign one leader and hold that person accountable](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-6)
* [Play 7 Bring in experienced teams](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-7)
* [Play 8 Choose a modern technology stack](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-8)
* [Play 9 Deploy in  flexible hosting environment](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-9)
* [Play 10 Automate testing and deployments](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-10)
* [Play 11 Manage security and privacy through reusable processes](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-11)
* [Play 12 Use data to drive decisions](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-12)
* [Play 13 Default to open](https://github.com/kpmg-agile/ca-pqvp/wiki/US-Digital-Services-Playbook-Play-13)



# Technical approach narrative
This narrative describes how we approached the prototype development and provides links to appropriate wiki articles. We have also included additional supporting documentation to help describe what we developed.

Please refer to the following links:

1. [CalProc from start to finish]() - an in-depth look into what we did & how we did it 
2. [Compliance guide]() - how we complied with the US Digital Services Playbook
3. [CalProc User guide]() – a guide to the features and functionality

## Bring the right people to the team. 
The first question we ask when faced with a client issue, request or challenge is “what people do we need to help us understand and surround this?” At KPMG, we are able to draw on a deep bench and a global network of skilled professionals to help us tackle even the most complex of challenges.

After analyzing the prototype requirements, we identified the [roles](https://github.com/kpmg-agile/ca-pqvp/wiki/Roles-&-Responsibilities) and the best people to lead and develop the prototype. We assigned and empowered a product manager, a Scrum Master, architects, designers and developers. We mapped the product manager role to our Scrum “Product Owner” role. We also identified staff to act as “users” and “stakeholders” of the solution, to provide us with feedback throughout the project. 

## Create a product vision. Kick off!

![Logo](https://cloud.githubusercontent.com/assets/25646919/22888772/e0fa7550-f1d4-11e6-9952-ddd1cd54bfe1.png)

The product manager created a [product vision](https://github.com/kpmg-agile/ca-pqvp/wiki/Product-Vision) – developed in collaboration with the users - and discussed this with the team at a kick-off meeting.

The team introduced themselves, their roles and skill sets. The product manager held a Q&A session and an open discussion. We were all in agreement as to what the overall goal was for the product.

## Create an initial backlog. Base it on what users want.

Next, the product manager created an initial product backlog, in collaboration with stakeholders and the development team. This backlog consisted of a number of different types of work required – from user stories to DevOps tasks. It also represented the full list of features desired for the prototype.

We used GitHub to create and categorize the backlog as “issues”. In our experience, having everything in one place - such as code, backlogs, user stories, estimation and bug tracking – makes things simpler. It improves transparency and traceability and allows the team to focus on what’s important – building a great user experience. 

## Don’t re-invent the wheel. Accelerate then Estimate.

We believe in tried-and-tested software and methodology. We searched our library of existing assets and selected an accelerator called “webstart” that met a large number of technical requirements for the prototype. This accelerator would provide the “scaffolding” for the project, and meant we didn’t have to start from scratch.

Many of the development team have used webstart before. Using this framework, and their past experience, the team was able to produce estimates of the work. The team assigned points to each item in the backlog that allowed everyone to see how complex a piece of work was relative to others.

An initial [development guide](https://github.com/kpmg-agile/ca-pqvp/blob/master/DEVGUIDE.md) was created based on the webstart accelerator, and published on the GitHub wiki to help the development team get started.

## Plan the release and first sprint.

Armed with the product backlog, development estimates, stakeholder priorities and the required timeline, the entire team met to plan the production of the prototype. We assigned goals for each sprint, and populated the first sprint with work items from the backlog.

Given the short timeline, the team decided there would be one release that would cover the entire project. This release would consist of three sprints, each lasting one week – starting on Mondays - and each one with a specific goal. The table below summarizes the release plan and sprint goals.

### Release
| | Initiation | Sprint 1 | Sprint 2 | Sprint 3
| ------------ | ------------- | ------------- | ------------- | -------------
| Sprint Goal | Onboard the team and analyze the prototype requirements. Identify and consult with users to create an initial backlog. <br><br> Select an accelerator and determine the additional tech stack and architecture. | Deliver a shippable log in page for the auth user and admin user, complete designs and all mandatory DevOps/FrontEnd/BackEnd work. <br><br>This investment now will rapidly increase our velocity of user stories delivered for Sprint 2 & 3. | Incorporate user feedback and fix outstanding issues from Sprint 1.<br><br> Create a core shippable product from the bulk of the priority user stories. Refine DevOps processes as required. | Incorporate user feedback and fix outstanding issues from Sprint 2.<br><br> Develop remaining core stories and add as many additional value-adds and features as possible.

After each sprint planning meeting (held on the Monday of each sprint), a sprint backlog was created and managed within GitHub.
 

## Define done.

Before starting work on the first sprint, the team worked together to create an initial [definition of done](https://github.com/kpmg-agile/ca-pqvp/wiki/Definition-Of-Done-(DOD)). With this definition, the development team knew when to mark a backlog item as completed. 

## Development excellence by self-organizing teams.

The developers were empowered to pull work from the sprint backlog, assign issues to each other and work together to determine the best approach to complete the work.

Communication was key to making this approach successful. The entire team used Slack to stay in near constant contact throughout the day. With the product manager and Scrum Master on these Slack channels as well as the developers, the team was able to resolve impediments rapidly.

Also key to communication was the daily scrum. The daily scrum was a 15 minute meeting where developers shared what they worked on yesterday, what their plan is for the day and any of their impediments. In this way, everyone was informed about each other’s work and each of us had a clear picture of what needed to be done. The Scrum Master helped keep these meetings flowing, and made sure they finished on time.
 
## Invest in user-centric design before jumping in.

We committed to a small number of shippable end-user stories in the first sprint. We prioritized getting designs for the core product done. We did this to minimize the possibility of re-work in a later iteration.

At KPMG, we believe in getting as much user feedback as possible before coding to minimize waste.  We have the capability to show users the prototype screens and behavior before we invest in coding it.

Our development team included a highly experienced and skilled User Experience (UX) designer who performed and coordinated the following techniques:

**1. Identify the right “users”.** To get realistic feedback, we found realistic users. These included former state employees, managers, junior staff and staff with procurement software experience.

**2. Interviews.** Users were asked targeted questions to understand their needs and expectations for the product. A selection of interview transcripts are available on the project wiki.

**3. Research existing products.** We evaluated existing procurement products such as Amazon and SAP Ariba. We assessed their features, what they did well, what they could improve and incorporated these into our design. 

**4. Interactive wireframes and storyboards.** We built wireframes using Adobe Photoshop and created interactive storyboards in KPMG’s Cycle product. These allowed us to show users the screens and navigational journeys before we started coding. We collected feedback and used it to improve the designs.

## Invest in DevOps and Technical Architecture early.

Similar to our design approach, we believe that if there is an opportunity to do things “properly”, we should take it. Cutting corners and hardcoding will lead to a large amount of technical debt, little or no improvements, and low Sprint development velocity. This could ultimately be a project’s undoing further down the line.

Investing in DevOps infrastructure and carefully designing the technical architecture and backend services during Sprint 1 enabled us to run short (weekly) sprints with shippable products at the end. We were able to increase our development velocity significantly during Sprints 2 and 3 thanks to this architecture. We also minimized re-work.

We have listed the most significant of these investments, and their benefits below:

**1. GitHub integration with Jenkins and Slack.** Providing continuous integration and constant communication.

**2. Secure. Machine access is secured through a VPN.** Internet facing traffic on these machines is routed through WAF. Regions are segmented and secure from each other (unless specified).

**3. Containerization.** Packages software so it’s runnable on anything that is running Docker. We can ship the container and not the code.

**4. Technical architecture.** Load balanced with backend REST services. Nothing is hard coded in our prototype. We believe in producing quality products through agile. We do not consider poorly written or “hard-coded” code to be shippable.

## Review, improve, iterate.

After each sprint was over, the team conducted a Sprint Review. The users were our stakeholders, and were invited to these meetings. The development team presented a demo of their progress, and the product owner and users were invited to provide feedback. We noted this feedback and incorporated it into the next sprint. This helped us keep our product highly user-focused.

Before planning and starting the next sprint, the team also conducted a Sprint Retrospective. In this meeting, we discussed what worked well, what went wrong and what needs improving. We believe that continuous improvement is key to agile software development. We judge the success of our teams not just on the quality of their products, but by how much they are improving.
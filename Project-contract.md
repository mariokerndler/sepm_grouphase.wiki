<details>
<summary>Table of contents</summary>

[[_TOC_]]

</details>

# Project name and development team

We agreed on the name: **Artsperience**.
| Name | Rolle | Substitute role |
|------|-------|-----------------|
| Stefan Mente | Test manager | Technical architect |
| Daniel Nissan | Technical architect | Test manager |
| Leon Christöfl | UI-Designer | Documentation manager |
| Josef Rabmer | Teamcoordinator | Git manager |
| Miriam Brojatsch | Documentation manager | Teamcoordinator |
| Mario Kerndler | Git manager | UI-Designer |

# Initial situation

In the art world, the selling of art and the selling of an artist‘s services are essential to the upkeep of the profession as well as the industry.

There already exists a plethora of websites that focus on the business end of request-completion and even more websites that allow artists to take commissions. These services do not give the customer the opportunity to experience the process of creation or give valuable feedback thorughout the different stages of the artist's creation process. In the end the artist's and the customer's time, effort, and money might be wasted or customers might be left dissatisfied with the end product.

<!--
Furthermore, many of these websites are mainly focused on the customers and not the artists. They often do not allow for an appropriate representation of an artist’s work and style, which in turn makes it harder for artists to find their target audience.
-->

# Project description

The aim of this project is to create an art-platform, which allows the customer to have a collaborative creative experience and gain insights into the artist's creative process, while also giving feedback to the artist, to ensure a satisfiable endresult for all parties involved.

For this purpose a new web application will be created. The application should cover most of the important features of already existing platforms while also adding more customer-artist interaction and feedback. Naturally, artists and customers will be part of the target groups, see section [Target groups](#target-groups) for more.

In this project we will focus on digital art. This is because digital art is easier to display in a digital context and it will be easier for the artist to share their sketches and drawings. The platform can be used for physical art in just the same way but the experience for artists and customers alike may differ.

The platform will allow customers to browse artworks, search for and chat with artists as well as issue commissions. Artists use the platform to showcase their art and provide their services. These requirements can be found under [Iceberg List](#iceberg-list)

When first navigating onto the site, visitors are asked to create an account. Logged in to their account, they can view artworks in a feed. They can also navigate to the commissions board, where existing commission requests are displayed, and to the profile of customers and artists to view them.

Artists first need to upgrade their account to use additional role-specific features.

Customers can issue commissions by posting them to the commission board. They can chat with artists and provide feedback regarding their ongoing commissions. They can view their own commissions and review artists. When creating an account, customers can provide detailed information that might be necessary for future commissions.

Artists display their work on their profile. They can upload their past work or display completed commissions. They can accept commissions that have been posted on the board. During the creation process, they provide the customer with updates on their work (in the form of sketches, progress pictures, etc.). After receiving feedback from the customer, they can make adjustments based on this input and continue working. After completing the commission, the artist can then deliver the finished artwork.

The completed commission is then converted into a presentable format, enabling the customer to relive their creative collaboration and show the creation process to friends, family and colleagues. This format may contain a timelapse of the art, a video from sketch to finished artwork.

# Target groups

**Artists** use the system primarily to accept offered commissions for payment. Furthermore, images of artworks can be uploaded and edited for display on the artist's profile. The artists can choose from a variety of commissions and accept them. Commissions can be cancelled before the payment occurs. The artists are payed upfront for small commissions and after each review cycle for bigger collaborations. Artists and customers can chat and even agree to exchange ideas over external services like zoom. After completion of the order, it is possible for the user to review the artist.

**Users** can create their commissions on the platform and manage them. Furthermore, artworks that have been uploaded by the various artists can be viewed. If an artist has accepted a commission posted to the commission board, it is possible to communicate with the artist via chat. Commissions can be cancelled before the payment occurs.

In addition to the target groups described, a UML actor hierarchy was created, to which the iceberg list (extended feature list) in the following section refers.

![aktoren](https://user-images.githubusercontent.com/28046379/176009821-e84678d5-2280-4398-871c-378c5c2a6ecf.png)

| Actor | Rights in the system | Remarks |
|-------|----------------------|---------|
| User | User are able to manage their credentials, to issue commissions, looking at artwork and to chat with artists. | The commissions also includes an optional review and a receipt. |
| Artist | Artists are able to upload artwork, individualize their profile and search and take a commission. | Individualizing their profile includes editing and uploading of a description and pictures. The commission includes searching and taking one. |
| Admin | Unrestricted access to the database. Restricted access to services from the system. | Only admins are able to delete pictures and accounts from others. Admins can not accept or post commissions. |

# Functional requirements, use cases
| Id | Feature | Description | Customer priority | Effort |
|----|---------|-------------|-------------------|--------|
| 1 | Creating an account for user | A customer can register with username, name, surname, email and password. Confirmation via email, password saved as Hash. | M | 4 |
| 2 | Upgrading an account from user to artist | The account can fulfil commissions and has access to the commissions board. | M | 4 |
| 3 | Customer can issue commissions | A customer can issue new commissions. Either directly to an artist via chat or as a post to the commission site. | H | 5 |
| 4 | Artists can browse commissions | An artist can browse the commissions and accept orders. | H | 6 |
| 5 | Customer can browse artists | A customer can browse artists. | M | 3 |
| 6 | Chat and Feedback | A customer can chat with an artist and can give feedback during creation of their commission. | M | 3 |
| 7 | Customer can pay on-site | A customer can pay on-site and receives a receipt. | H | 8 |
| 8 | Search | A customer can search for artists and artworks. | M | 7 |
| 9 | Artists can reject/accept commissions | An artist can reject or accept a commission issued by a customer. | H | 5 |
| 10 | Customer can reject/accept artists | A customer can reject or accept an artist for an issued commission. | H | 5 |
| 11 | Artists can upload their work | An artist can upload their artwork and pictures of the creation process. | H | 6 |
| 12 | Artists can delete their work | An artist can delete their artwork and pictures of the creation process. | M | 4 |
| 13 | Artists can upload/edit a description | An artist can upload a description and individualize their account. | H | 8 |
| 14 | Customer reviewing | A customer can review their commissions. | M | 5 |
| 15 | Artists can edit their gallery | An artist can individualize their gallery. | M | 6 |

## Use case overview

The features of the project proposal were organized into the following packages. The packages will be prioritized into three categories: High, Medium, and Low.

1. Registration (H): absolutely necessary and critical
2. Commission Management (H): absolutely necessary and critical
3. Artist-Browsing and Search( M): only base-functionality is necessary
4. Chat and Feedback (M): only base-functionality is necessary
5. Payment System (M): absolutely necessary and critical
6. Art-Browsing and Search (M): only base-functionality is necessary
7. Content Moderation (M): only base-functionality is necessary
8. Reviewing (M): only base-functionality is necessary
9. Editing Artist Profile (M): only base-functionality is necessary

## Iceberg List
| Id | Feature, Actor | Use case | Customer-priority | Effort | Version | Responsible |
|----|----------------|----------|-------------------|--------|---------|-------------|
| 1.1 | Registration, User | Create account | H | 3 | 1 | Daniel |
| 1.2 | Registration, User | Upgrading an account from user to artist | H | 2 | 1 | Daniel |
| 1.3 | Registration, User | Change password | L | 1 | 1 | Daniel |
| 1.4 | Registration, Admin | Search for user | M | 1 | 1 | Daniel |
| 2.1 | Commission, User | Issue new commission | H | 3 | 2 | Miriam |
| 2.2 | Commission, Artist | See all commissions | H | 1 | 2 | Miriam |
| 2.3 | Commission, Artist | Search for commissions | M | 2 | 2 | Miriam |
| 2.4 | Commission, Artist | Take a commission | H | 3 | 2 | Miriam |
| 2.5 | Commission, User | See the process after project completion | H | 3 | 2 | Miriam |
| 2.6 | Commission, Artist | Upload timelapse of finished project | M | 1 | 3 | Miriam |
| 5.1 | Commission, User | Pay on-site | H | 6 | 3 | Josef |
| 5.2 | Commission, User | Get receipt | M | 2 | 3 | Josef |
| 5.3 | Commission, Artist | Upload sketch | M | 2 | 3 | Josef |
| 4.1 | Commission, User | Give feedback on sketch | M | 3 | 3 | Josef |
| 5.4 | Commission, User | Download artwork | M | 2 | 2 | Mario |
| 8.1 | Commission, User | Review artist's work | M | 4 | 3 | Mario |
| 2.7 | Commission, User | Cancel commission until payment | M | 2 | 2 | Mario |
| 2.8 | Commission, Artist | Cancel commission until payment | M | 2 | 2 | Mario |
| 3.1 | Browsing, User | See all artists | H | 1 | 2 | Leon |
| 3.2 | Browsing, User | Search for artists | M | 2 | 2 | Leon |
| 6.1 | Browsing, User | See all artwork | H | 1 | 2 | Leon |
| 6.2 | Browsing, User | Search for artwork | M | 2 | 2 | Leon |
| 4.2 | Communication, User | Chat with other user | M | 6 | 3 | Leon |
| 9.1 | Artist profile, Artist | Upload profile picture | L | 1 | 1 | Stefan |
| 9.2 | Artist profile, Artist | Edit profile picture | L | 1 | 1 | Stefan |
| 9.3 | Artist profile, Artist | Upload description | L | 1 | 1 | Stefan |
| 9.4 | Artist profile, Artist | Edit description | L | 1 | 1 | Stefan |
| 9.5 | Artist profile, Artist | Upload picture | H | 2 | 1 | Stefan |
| 9.6 | Artist profile, Artist | Add tags to picture | M | 1 | 3 | Stefan |
| 9.7 | Artist profile, Artist | Edit tags of picture | M | 1 | 3 | Stefan |
| 9.8 | Artist profile, Artist | Add tags to profile | M | 1 | 3 | Daniel |
| 9.9 | Artist profile, Artist | Edit tags of profile | M | 1 | 3 | Daniel |
| 9.10 | Artist profile, Artist | Reorder profile | H | 3 | 3 | Stefan |
| 9.11 | Artist profile, Artist | Delete picture | H | 2 | 1 | Stefan |
| 9.12 | Artist profile, Artist | Change background colour | L | 1 | 3 | Stefan |
| 7.1 | Artist profile, Admin | Delete picture | M | 2 | 1 | Stefan |
| 7.2 | Registration, Admin | Delete account of user | H | 2 | 1 | Daniel |

# Domain model

![artdom_2_remake_1 drawio](https://user-images.githubusercontent.com/28046379/176009855-3ce665f2-c1d2-4e28-a4e5-632febebc984.png)

# Work Structure & Rough Project Plan

The project team consists of 6 developers, expert roles and their associated horizontal responsibilities are defined as follows. SCRUM was choosen as the preferred software development method.

## Role distribution

See [project name and development team](#project-name-and-development-team).

## Horizontal responsibilities

### Team coordinator:

Represents the team in discourse with the stakeholders. The team coordinator's main responsibilities are project management and organisation.

- Representing the team towards stakeholders
- Organisation and planning: [risk assessment](Project-contract#risk-assessment), [WBS](Project-contract#Work-Breakdown-Structure-(WBS)-Subject-to-change), [iceberg list](Project-contract#iceberg-list)
- Overlooking workload distribution
- Organising internal and external meetings: JFX, IR's, MR's, internal meetings

### Test manager:

- Test infrastructure: test data, test libraries, test suites, ensure test code is separated from production code
- Test plan: planning test runs, what to test, test code, exception handling
- Integration-tests, system-tests, unit tests
- Monitoring of integration and system tests
- Regular review of all unit tests

### Technical architect:

The technical architect is responsible for managing dependencies, frameworks and architectural design.

- Design of program architecture and components
- Dependency management
- Special knowledge about utilised technologies

### UI-Designer:

- UI- & UX-Design
- Analyses frontend requirements
- Responsible for the appropriate communication between user and program
- Knowledge about common design patterns
- Special knowledge about utilised technologies

### Documentation manager:

- Guidelines for consistency: formatting, coding guidelines
- Ensuring that guidelines are adhered to
- Ensuring that documentation is complete and in english
- Writing reports to keep track of the subjects and results of meetings

### Git manager:

- Version control
- Managing issues and wiki
- Development Environment Infrastructure
  - Initialization, test and deploy scripts
  - SCM tagging per milestone
  - Build, Deploy target for Maven
- Expert knowledge about Gitlab, CI/CD, Issues and Wiki

## Project plan

Artifacts that arise from the project order and are tool-supported or continued as independent artifacts have already been scheduled in the Work Breakdown Structure. The distribution is based on the roles and horizontal responsibilities.
| Nr. | Work packages | Start | End | Work-days |
|-----|---------------|-------|-----|-----------|
| MS.0 | Kick-Off | 04.03.2022 | 05.03.2022 | 1 |
| 1.1 | Requirement analysis | 05.03.2022 | 25.03.2022 | 20 |
| 1.1.1 | Refine feature list: iceberg list | 26.04.2022 | 28.04.2022 | 2 |
| 1.1.2 | Specify initial situation & project description | 26.04.2022 | 28.04.2022 | 2 |
| 1.1.3 | Specify target groups, creator actor hierarchy | 26.04.2022 | 28.04.2022 | 2 |
| 1.1.4 | Use cases: User story for the 5 most important(customer priority) | 22.05.2022 | 24.05.2022 | 2 |
| MS.1 | Project definition, project contract | 23.04.2022 | 29.04.2022 | 6 |
| 1.2 | Complete requirement-analysis | 29.04.2022 | 03.05.2022 | 4 |
| MR-1 | Management Review 1 (Requirement-Review) | 29.04.2022 | 05.05.2022 | 6 |
| 1.2.1 | Use case description: all UCs & user stories | 05.05.2022 | 07.05.2022 | 2 |
| 1.2.2 | Integrate nonfunctional requirements into UCs | 05.05.2022 | 07.05.2022 | 2 |
| 1.2.3 | Refine project plan, working packages level | 07.05.2022 | 11.11.2022 | 4 |
| 2.1 | Draft and design | 07.05.2022 | 09.05.2022 | 2 |
| 2.1.1 | Finalize domain model, SCM check in | 09.05.2022 | 11.05.2022 | 2 |
| 2.1.1 | Update component diagram, SCM check in | 11.05.2022 | 14.05.2022 | 3 |
| 3.0 | Implementation of **Sprint 1** (Goal: 30%)| 06.05.2022 | 20.05.2022 | 14 |
| 3.0.1 | Database scheme & test data | 06.05.2022 | 20.05.2022 | 14 |
| 3.0.2 | Persistence layer, daos, model classes | 06.05.2022 | 20.05.2022 | 14 |
| 3.0.3 | Service Layer & first GUI Panel | 07.05.2022 | 20.05.2022 | 13 |
| 3.0.4 | SCM, tracker config | 07.05.2022 | 17.05.2022 | 10 |
| 3.0.5 | Product documentation, maven site | 07.05.2022 | 18.05.2022 | 11 |
| 3.0.6 | Maven configuration (pom.xml) | 08.05.2022 | 12.05.2022 | 4 |
| 3.0.7 | Test persistence layer (DAOs), Test-suites | 13.05.2022 | 17.05.2022 | 4 |
| MS.2 | First system test (Hello World) | 18.05.2022 | 19.05.2022 | 1 |
| IR-1 | Internal review 1 (Requirement review), Pre-release demo | 16.05.2022 | 20.05.2022 | 4 |
| 2.2 | Finalize draft and design | 20.05.2022 | 21.05.2022 | 2 |
| 3.1 | Implementation of **Sprint 2** - version 2, see Iceberglist (Goal: 50%)| 21.05.2022 | 03.06.2022 | 14 |
| MS.3 | GUI prototype and DAO tests, 40% of user stories implemented | 22.05.2022 | 27.05.2022 | 5 |
| MR-2 | Management Review 2 (Design Review), alpha release demo (Goal: 40%) | 30.05.2022 | 03.06.2022 | 1 |
| 3.2 | Implementation of **Sprint 3** - version 3, see Iceberglist (Goal: 90%) | 04.06.2022 | 18.06.2022 | 14 |
| MS.4 | 90% of user stories implemented, service-layer tests | 16.06.2022 | 21.06.2022 |  |
| IR-2 | Internal code review, beta version demo | 22.06.2022 | 24.06.2022 | 2 |
| 3.3 | Implementation of **Sprint 4** - version 5, see Iceberglist (Goal: 100%)| 19.06.2022 | 29.06.2022 | 10 |
| MS.5 | 100% of user stories implemented, acceptance tests | 25.06.2022 | 26.06.2022 |  |
| MR-3 | Management Review 3: project hand over, general availability (GA) version demo | 27.06.2022 | 30.06.2022 | 1 |

# Milestone description

1. Project contract
2. First system test

   At this point, a first prototype of the application should be available, i.e. all layers of the architecture should be connected and a first system test with the GUI and a real database connection should be carried out.

   This milestone could also be considered a so-called "pre-release", i.e. the software is running but there is no real functionality except for the tested CRUD methods.
3. GUI prototype with DAO tests, 40% of user stories implemented

   This milestone represents the first usable version (alpha version) of the software. 40% of the user stories mean that all use cases of the [Iceberg-list](#iceberg-list) are assigned to version 1.

   In addition, the persistence layer should already be relatively advanced (70%-80%) and integration tests for the Data Access Objects (DAOs) must be available.
4. 90% of user stories implemented, service layer testing

   The beta version of the software, i.e. the software product should be so far advanced that it can either be offered online for download/test or, for example, can already be installed at the customer's site. 90% of the user stories mean up to version 3 of the [Iceberg list](#iceberg-list).

   At this point, the service layer should also be fully tested, otherwise we will fall behind with milestone 5.
5. 100% of user stories implemented, acceptance testing

   All the use cases of the [Iceberg list](#iceberg-list) must be worked through and, of course, the acceptance tests must also work so that the product can be presented to the customer.

# Project limitations

The main aim of the project is a stable implementation of the requirements specified above. However, further development of the project should also be feasable, as not all possible features can be included in the project scope.

The following features are supported by similar existing platforms but will not be included in our project:

* Artists reviewing their clients after finishing a commission
* Visitor are able to navigate certain parts of the platform without creating an account
* Customers can request a commission directly from an artist
* A moderation system where users or artists can report a problem, which will then be cleared up by a moderator.

The last point about a moderation system will be substituted in part by an admin role, who has the power to change or delete content from the platform.

# Layer diagram

The layer diagram will be refined into a UML Component Diagram as the project progresses.

![Layer_diagram drawio](https://user-images.githubusercontent.com/28046379/176009912-8c5a3cbe-7d86-4306-9906-7b0b68942732.png)

# Delivery components

The following section specifies the software components and documentation that will be delivered after project completion.

## Software

After completion of the project, the following key components (production-level) of the software will be handed over to the customer:

* Apache Wicket Webapplikation (WAR File) containing Frontend, Backend and Database
* Initialisation scripts for project. (Database, ...)
* Configuration data for database and server, if necessary for maintenance and further development

## Artifacts & Project Documentation

- Domain model & component diagram
- Functional requirement
  - Use case description
  - Use case diagrams, packages & actor hierarchy
- UML [distribution diagram](http://bpse.ifs.tuwien.ac.at/medium/deployment.html) (Deployment diagramm)
- Test plan, functional test cases, test reports (as needed for maintenance and development)
- Data base description & ER diagram
- Presentation for the reviews (MRs)

## Milestones

Milestone 2: First Systemcheck (Hello World)

- Artifacts of ongoing project management (meeting protocols, time sheets, risk assessment, iceberg list, work breakdown structure (work breakdown structure at work package level))
- IR-1 status report
- Functional requirements (overview of all use cases, description of use cases, use case diagrams, list of actors, hierarchy of actors)
- Component diagram
- UI sketch and description
- Deployment diagram
- "Hello World" prototype with GUI: first system test
- Test artifacts (test plan)
- Database description (ER diagram, description of attributes)

Milestone 3: GUI prototype with DAO tests, 40% of user stories implemented

- Artifacts of ongoing project management + MR-2 status report with presentation
- Use case description revised and completed
- Test plan completed
- Database description completed
- "Alpha Version": Prototype with DAO tests and 40% of the functional requirements (user stories) implemented
- UI sketches/design completed
- Deployment diagram, component diagram revised and completed
- Test artifacts (functional test cases / acceptance tests)

Milestone 4: 90% of user stories implemented, service layer testing

- Artifacts of ongoing project management + IR-2 status report
- "Beta Version": 90% of user stories implemented with service layer tests

Milestone 5: 100% of user stories implemented, acceptance tests

- Artifacts of ongoing project management + MR-3 status report with presentation
- Test reports completed
- "General Availability Version": Working Product

## Delimitation of the scope of delivery

The following items are not included in the scope of delivery of the final product:

- Burn-Down charts, Iceberglist
- Artifacts of project-management (protocols, timetracking data, risk assessment)
- UI Sketches
- Plan of the project-structure

# Non-functional requirements

- **Availability** - The application can handle at least hundred requests in parallel and can serve requests within reasonable time (max 5 seconds).
- **Recovery** - It must be possible to completely recover the data in the event of a system failure (daily backups).
- **Browser Conformity** - The interface must at least be tested on the most commonly used browsers (Chrome/Chromium (version 98+), Firefox (version 96+)) and be sufficiently usable to use the features correctly.
- **Maintainability** - The application should be implemented in such a way that subsequent maintenance is as easy as possible. This includes meaningful comments of the program code and a clean programming style.
- **Feedback** - Meaningful error feedback should be used on both the user and developer side in order to be able to solve the causes quickly and easily.
- **Data security** - The data (e.g. chats) of the individual users (actors) may only be viewed by the designated users(customer/artist).

# Risk assessment
| Nr. | Name | Description | Likelihood of occurrence | Severity (1-5) | Risk | Countermeasures | Responsible | Type |
|-----|------|-------------|--------------------------|----------------|------|-----------------|-------------|------|
| 1 | Absence of a team member | A team member might not be able to participate for a while or at all for spontaneous reasons, e.g. illness. | 30% | 2 | 60 | Assess what work has been done and has to be done still, redestribute this workload to the remaining team members, assign the role of the absent team member to another team member | Mario | not project-dependent |
| 2 | Behind schedule | Team is behind schedule and may not meet a deadline due to insufficient planning, time-management absence of team members or other unforeseen events. | 40% | 4 | 160 | Leave out low priority features, reevaluate time-management | Josef | project-dependent |
| 3 | Loss of knowledge | Loss of project-relevant knowledge or data by exclusion of a team member or server-failure. | 20% | 2 | 40 | Keeping important documentation and data up-to-date for all team members to see (for example in GitLab Wiki), saving important data locally for backup | Miriam | not project-dependent |
| 4 | Faulty design decisions | During implementation designs turn out to be incompatible, unclear or inappropriate for use case. | 20% | 4 | 80 | Investing time in detailed planning beforehand, regular check-ups whether implementation is in accordance with plan, realizing interchangeability to limit damage | Daniel | project-dependent |
| 5 | End-product does not meet expectations | Stakeholders don't like the finished product. It does not fulfill its purpose as promised. | 20% | 5 | 100 | Investing time in detailed planning beforehand, defining requirements by collecting stakeholders' opinions, collecting feedback during development in order to find errors as early as possible | Leon | project-dependent |

# Information System

The information structure for this project will look like this:

- weekly internal meetings (internal-meetings)
- weekly meetings with our tutor (Jour-Fixe)
- 5 reviews (2 IRs, 3 MRs) for the 5 milestones with 5 status reports
- Electronic communication synchronously with Discord and WhatsApp, asynchronously via the tracker
- Communication with clients and tutor via e-mail

The infrastructure provided includes:

- Git Repository
- Gitlab
- External mailing list
- Root server with SSH access
- Application server
- Database server

# Special features

The application is a single-page Angular application that communicates through the distributed architecture over several layers using the HTTP protocol. The backend server is divided into the presentation, service and data access layers and interacts with the H2 database via JPA.

Interfaces and DAOs will be used and in order to achieve a clear separation between the relational world and the object-oriented world, object-relational mapping will be implemented.
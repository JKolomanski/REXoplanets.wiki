# Project Charter

## 1. Project Overview

### Project Name

REXoplanets

### Project Manager

- Mateusz Kołomański

### Developers

- Jakub Kołomański
- Mateusz Kołomański

### Start Date

2025-07-21

### End Date

2025-08-15

### Version

0.1

## 2. Purpose and Justification

### Background

Jakub Kołomański, the intern, is currently studying bioinformatics and is interested in learning R package and application development. The primary purpose of starting this project is to serve as an intern project focused on practical learning and skill development in software engineering and bioinformatics tools.

### Business Need / Problem Statement

Scientific APIs such as those provided by NASA, and other public data sources offer valuable information,
but their complexity and lack of user-friendly interfaces makes them difficult to access and utilize.
Especially to researchers and students with limited programming experience. 

The R ecosystem offers many useful, and relatively easy to use tools for data-science, 
but the lack of such interfaces for many public API provides a gap that could still be filled.

This project addresses that gap by creating an R package that abstracts the complexity of NASA's
Exoplanets API and provides a simple, intuitive interface for data retrieval and analysis.
It will be accompanied by an interactive Shiny application to demonstrate its capabilities and 
serve as a proof of concept for building practical tools on top of it.

The solution will not only improve access to real-world scientific data 
but also serve as a learning vehicle for software development, testing, documentation and data-analysis.

### Project Objectives

- Build an R package providing an interface to generally available API.
- Build an R/Shiny application showcasing the capabilities of said package.
- Build a dashboard for advanced data analysis and visualization, based on data available through the API of choice.
- Document the development process and key learnings for future reference.
- Above all, learn a lot through hands-on experience and experimentation.

## 3. Scope

### In Scope

- Development of an R package to interface with a publicly available API
- Creation of an R/Shiny application to demonstrate the package's features
- Building a dashboard for advanced data analysis and visualization using API data
- Creation of comprehensive testing suites for the package and application
- Preparation of user documentation (how to use the package and app)
- Preparation of developer documentation (installation, contribution guidelines, code structure)
- Documentation of the development process and key learnings
- Code review, collaboration, and use of version control (e.g., Git)
- Learning and applying best practices in R and software development
- Long-term maintenance or support after the internship period
- Development/test deployment for internal and user acceptance testing purposes
- Creation and maintenance of collaboration systems (e.g., GitHub boards, issues, project management tools)

### Out of Scope

- Development of APIs or backend services (using only existing APIs)
- Support for programming languages other than R (except for learning purposes)
- Production deployment or commercial release of the application/package
- Integration with proprietary or paid APIs
- Formal certification or external audits of testing/documentation

## 4. Means of Collaboration

### Ways of working
The project team will collaborate using the following methods and tools:

#### Methodology
- The team will follow SCRUM/agile principles, focusing on iterative development, regular feedback, and continuous improvement.

#### Meetings
- Daily stand-up meetings will be held Monday to Friday at 18:00 to discuss progress, blockers, and plans for the next day.
- Ad-hoc meetings can be scheduled as needed to resolve urgent issues or discuss specific topics.

#### Communication
- Direct, real-time communication will take place on WhatsApp for quick questions, discussions, and informal updates.

#### Project & Task Management
- The GitHub board will be used for project and task management, tracking progress, and visualizing workflow.
- All tasks should be created as GitHub issues, assigned, and tracked through the board.

### Definition of Done


#### Author Checklist

- Every change is linked to a clear, well-described task on the GitHub board.
- Task and pull request statuses are kept up to date, reflecting real project progress and blockers.
- Code is self-reviewed before requesting feedback from others.

#### Reviewer Checklist

- The change is tested (manually or with automated tests) and does not break existing features.
- User-facing elements (messages, plots, reports) are clear, actionable, and helpful to the end user.
- No new errors or warnings are introduced.
- Documentation, code comments, and README are updated to reflect the change.
- All code is reviewed before merging, and all requirements for the task are verified as satisfied.
- The change is merged only after all checks (CI, linter, tests) pass.
- Tests (unit, integration, end-to-end) are added or updated as needed.
- Data assumptions are explicit in code (e.g., assertions), and data sources are documented.
- The solution is reproducible and validated, and follows our style guide.

This approach ensures transparency, accountability, and efficient collaboration throughout the project lifecycle.

## 5. Roles and Responsibilities

### Project Manager / Technical Lead

- **Name:** Mateusz Kołomański
- **Contact Information:** m.kolomanski.biosoftware@gmail.com
- **Availability:** Mon-Fri 18:00-20:00
- **Skills/Expertise:** R, Python, JavaScript, Project Management
- **Responsibilities:**
  - Planning and organizing project work
  - Oversight of technical excellence and code quality
  - Mentoring and teaching junior team members
  - Setting coding standards and best practices
  - Conducting code reviews and providing constructive feedback
  - Facilitating communication within the team
  - Identifying and resolving technical challenges
  - Tracking progress and adjusting plans as needed

### Intern (Junior Programmer)

- **Name:** Jakub Kołomański
- **Contact Information:** xqubula@gmail.com
- **Availability:** 24/7
- **Reporting Line:** Reports to: Project Manager / Technical Lead
- **Skills/Expertise:** R, Python, Software Development, Initiative, Willingness to Learn
- **Responsibilities:**
  - Assisting in software development tasks
  - Learning and applying best practices under guidance
  - Collaborating with the team and seeking feedback
  - Contributing to project deliverables
  - Participating in code reviews and team meetings
  - Documenting work and progress for learning and reporting
  - Proactively asking questions and seeking clarification
  - Experimenting with new tools and technologies as assigned
  - Demonstrating growth and initiative throughout the project

## 6. Deliverables

### Major Deliverables

- R package providing an interface to a publicly available API
- R/Shiny application demonstrating the package’s features
- Dashboard for advanced data analysis and visualization
- Comprehensive testing suites for the package and application
- User documentation (guides, tutorials)
- Developer documentation (installation, contribution guidelines, code structure)
- Project management and collaboration setup (e.g., GitHub boards, issue templates)
- Documentation of the development process and key learnings

## 7. Milestones & Timeline


### Estimated Timeline

| Date Range       | Milestone/Event                                                                                  | Time Period |
|------------------|--------------------------------------------------------------------------------------------------|-------------|
|                  | Project charter preparation                                                                      |             |
|                  | Preparation of rules of cooperation                                                              |             |
|                  | API selection and initial research                                                               |             |
|                  | Requirements gathering                                                                           |             |
| 2025-07-21       | Project kickoff: collaboration setup (GitHub board), define task structure, assign initial tasks | 1 day       |
| 2025-07-22–07-27 | R package initial implementation                                                                 | 6 days      |
| 2025-07-28–07-30 | R package testing and documentation                                                              | 3 days      |
| 2025-07-31–08-02 | R/Shiny application development                                                                  | 3 days      |
| 2025-08-03–08-10 | Dashboard development and integration                                                            | 8 days      |
| 2025-08-11–08-12 | User and developer documentation finalization                                                    | 2 days      |
| 2025-08-13       | Internal testing and user acceptance testing                                                     | 1 day       |
| 2025-08-14–08-15 | Project review, wrap-up, and lessons learned                                                     | 2 days      |

## 8. Budget & Resources

### Budget Estimate

No financial budget allocated. All expenses paid in enthusiasm, gratitude, and the pursuit of knowledge.

### Resource Requirements

Time: 160 hours (give or take a few spontaneous learning detours)

## 9. Risks & Assumptions

### Key Risks

- The main developer is an intern with limited prior experience in R package and Shiny application development, which may lead to a steeper learning curve, slower progress, and a higher likelihood of mistakes or the need for rework
- Potential difficulties integrating with or understanding the chosen API
- Time constraints due to the fixed internship/project period
- Risk of scope creep as new ideas or features are discovered
- Limited resources (no financial budget, small team)
- Dependence on external API availability and stability
- Learning curve for best practices in version control, testing, and documentation

### Risk Mitigation & Response

- Regular check-ins and code reviews with the project manager/technical lead to provide guidance and catch issues early
- Use of online resources, tutorials, AI companions, and community forums to accelerate learning and problem-solving
- Early selection and testing of the API to identify integration challenges as soon as possible
- Clear definition of project scope and deliverables to avoid scope creep
- Prioritization of core features to ensure essential goals are met within the time frame
- Use of version control (Git) and issue tracking (GitHub boards) to organize work and facilitate collaboration
- Open communication and feedback culture within the team
- Buffer time included in the schedule for unexpected challenges or rework
- Documentation of lessons learned to improve future work and knowledge transfer

### Assumptions

- The intern is motivated and willing to learn quickly throughout the project
- The chosen API will remain available and stable for the duration of the project
- Sufficient documentation and community support exist for the tools and technologies used (R, Shiny, GitHub, etc.)
- The project manager/technical lead will be available for guidance and code review as planned
- The project scope will remain stable and not expand significantly during execution
- All team members will communicate openly and collaborate effectively
- The 160-hour time allocation will be sufficient to achieve the main objectives

## 10. Success Criteria

Success will be measured by the following criteria:

### Functional Deliverables
  - The R package successfully connects to and retrieves data from the chosen API.
  - The R/Shiny application demonstrates the package’s features and provides a working dashboard for data analysis and visualization.
  - All major deliverables (package, app, dashboard, documentation) are completed and meet the requirements outlined in the charter.

### Quality & Best Practices
  - Code is well-structured, documented, and follows best practices for R development.
  - Comprehensive testing suites are implemented, and all critical tests pass.
  - User and developer documentation is clear, complete, and accessible.

### Learning & Growth
  - The intern demonstrates increased proficiency in R, Shiny, and software development practices.
  - Key learnings and challenges are documented and reflected upon in a project summary or lessons-learned document.

### Collaboration & Process
  - Regular code reviews and check-ins are conducted, with feedback incorporated into the work.
  - GitHub boards and issue tracking are used to manage tasks and progress.
  - Open communication and a positive team culture are maintained throughout the project.

### Timeliness
  - Major milestones are achieved within the estimated timeline, or delays are documented and justified.

### Stakeholder Satisfaction
  - The project manager/mentor reviews and approves the final deliverables.
  - The intern feels confident in their new skills and satisfied with the project outcome.

## 11. Approval & Sign-off




**Mateusz Kołomański (Project Manager / Technical Lead)**

Signature:

      /\_/\
     ( o.o )
      > ^ <

**Jakub Kołomański (Intern / Junior Programmer)**

Signature:

      ／l、             
    （ﾟ､ ｡ ７         
      l  ~ヽ       
      じしf_,)ノ


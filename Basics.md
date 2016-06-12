`Kanban steps`

##### 1. Story telling & issue creation

The product owner (PO) comes up with stories that he/she writes as issues on the project's github repository.
Developers can also add issues for work to be done on bug fixes, necessary improvements and more.

`A note is created and put under 'To-Do'`

##### 2. Issue assignment
 
The developers assign themselves to the issues they will be working on as main pilot (MP). At this point they become responsible for the complete issue life cycle and their first task is to create a feature branch through [[Git Flow|Git Flow]].

`The note is moved under 'Work-In-Progress' and its color is changed based on the MP`

##### 3. Work in progress

The LIFTOFF crew prides itself for building maintainable and sustainable code bases. As such, while working on the issue at hand the MP will follow the guidelines written on this manual.
Collaboration is also a crucial element of ours: Throughout the process pilots are encouraged to ask questions to other crew members via Slack.
If pair programming, the MP and its copilot collaborate via [[Appear|Appear]].

##### 4. Pull request / Review

Once the work is considered done the MP opens a [[pull request|Pull Request]] (PR). 

`The note is moved under 'In Review'`

The PO will review the PR. 
If improvements are needed, comments are written and the MP goes back to step 3. 

`The note is moved back under 'Work In Progress'`

Once the PR is approved the branch is ready to be integrated.

`The note is moved under 'Accepted'`

##### 5. Merge / Issue completion 

Once the PO approves the PR, the MP has to merge the feature branch to develop. 
In case where there are conflicts, the feature branch should be rebased prior to merging.
Once the feature branch is fully merged to develop the issue is closed and the branch deleted from the repository.

`The note is moved under 'Merged'`
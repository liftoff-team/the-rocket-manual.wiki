`Kanban steps`

##### 1. Story telling & issue creation

The product owner comes up with stories that he/she writes as issues on the project's github repository.
Developers can also add issues for work to be done on bug fixes, necessary improvements and more.

`A note is created and put under 'To-Do'`

##### 2. Issue assignment
 
The developers assign themselves to the issues they will be working on as main pilot. At this point they become responsible for the complete issue life cycle and their first task is to create a feature branch through [[Git Flow|Git Flow]].

`The note is moved under 'Work-In-Progress' and its color is changed based on the main pilot`

##### 3. Work in progress

The LIFTOFF crew prides itself for building maintainable and sustainable code bases. As such, while working on the issue at hand the main pilot will follow the guidelines written on this manual.
Collaboration is also a crucial element of ours: Throughout the process pilots are encouraged to ask questions to other crew members via Slack.
If pair programming, the main pilot and its copilot collaborate via [[Appear|Appear]].

##### 4. Pull request / Review

Once the work is considered done the main pilot creates a [[pull request|Pull Request]]. 

`The note is moved under 'In Review'`

The product owner will review the pull request. 
If improvements are needed, comments are written and the main pilot goes back to step 3. 

`The note is moved back under 'Work In Progress'`

Once the PR is approved the branch is ready to be integrated.

`The note is moved under 'Accepted'`

##### 5. Merge / Issue completion 

Once the PO approves the PR, the main pilot has to merge the feature branch to develop. 
In case where there are conflicts, the feature branch should be rebased prior to merging.
Once the feature branch is fully merged to develop the issue is closed and the branch deleted from the repository.

`The note is moved under 'Merged'`
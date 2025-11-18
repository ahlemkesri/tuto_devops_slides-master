---
layout: section
---

# GitHub — collaboration platform

## Understanding the Git ↔ GitHub relationship

<!--
Presenter notes:
- Screenshot suggestion: GitHub homepage showing the social coding features
- Illustration idea: Side-by-side comparison of Git logo and GitHub logo
- Emphasize that this section will bridge local Git with cloud-based GitHub
-->

---
layout: two-cols-header
---

# Git vs GitHub

## What's the difference?

::left::

**Git** (Local)
- Distributed version control system
- Works offline on your machine
- Manages code history locally
- Created by Linus Torvalds (2005)

::right::

**GitHub** (Remote/Cloud)
- Web-based hosting platform for Git repositories
- Collaboration and social features
- Project management tools
- CI/CD integration

<!--
Presenter notes:
- Screenshot suggestion: Split screen showing Git terminal commands on left and GitHub web interface on right
- Illustration idea: Icons representing offline (Git) vs online (GitHub) with connecting arrows
- Key point: Git is the tool, GitHub is the platform that hosts Git repositories
- Mention alternatives like GitLab, Bitbucket for context
-->

---
# The Git ↔ GitHub workflow

```mermaid
flowchart LR
   A((Local Repository<br/>git init))
     -- "git push" --> B((GitHub Repository))
   B -- "git pull" --> A
   B -- "git clone" --> C((Team Member's<br/>Local Repository))
   C -- "git push" --> B

   style A fill:#ffdf7e,stroke:#856404,stroke-width:2px,color:#202020
   style B fill:#8fd19e,stroke:#155724,stroke-width:2px,color:#202020
   style C fill:#ffdf7e,stroke:#856404,stroke-width:2px,color:#202020
```

<!--
Presenter notes:
- Screenshot suggestion: Actual GitHub repository page showing clone button, branches, and commit history
- Illustration idea: Animated diagram showing the flow of commits from local to remote
- Walk through the diagram: init local repo → push to GitHub → colleague clones → colleague push
- Emphasize the bidirectional sync between local and remote
-->

---

# GitHub core concepts

## Repository

- Central storage for your project code
- Contains all files, history, and branches
- Can be public or private
- Includes README, license, .gitignore

**Types:**
- Personal repositories
- Organization repositories
- Forked repositories

<!--
Presenter notes:
- Screenshot suggestion: GitHub repository page showing README, file tree, and repository settings
- Show examples of: public repo (e.g., popular open source), private repo icon, and forked repo badge
- Illustration idea: Three cards showing different repository types with their icons
- Demonstrate creating a new repository live if time permits
-->

---

# GitHub core concepts

## Organization

- Shared workspace for teams
- Multiple repositories under one umbrella
- Centralized access control
- Billing management

**Benefits:**
- Team management
- Consistent permissions across repos
- Shared resources and settings

<!--
Presenter notes:
- Screenshot suggestion: GitHub organization page showing multiple repositories and team members
- Screenshot suggestion: Organization settings page showing team management interface
- Illustration idea: Organizational chart showing how teams fit under organizations
- Real example: Show a well-known organization (e.g., microsoft, google, facebook on GitHub)
-->

---

# GitHub core concepts

## Teams

- Groups of organization members
- Granular access control
- Hierarchical structure possible
- Permission levels: Read, Write, Admin

**Use cases:**
- Frontend team, Backend team
- Maintainers, Contributors
- Department-based groups

<!--
Presenter notes:
- Screenshot suggestion: Organization teams page showing team structure and members
- Screenshot suggestion: Repository access settings showing team permissions (Read/Write/Admin)
- Illustration idea: Hierarchical diagram showing parent team and nested teams
- Explain permission inheritance from organization to team to individual
-->

---

# GitHub core concepts

## Projects

- Visual project management
- Kanban boards, tables, roadmaps
- Tracks issues and PRs across repositories
- Automation with workflows

**Project views:**
- Board (Kanban)
- Table (Spreadsheet)
- Roadmap (Timeline)

<!--
Presenter notes:
- Screenshot suggestion: GitHub Projects board view with columns (Todo, In Progress, Done)
- Screenshot suggestion: Table view showing different metadata columns
- Screenshot suggestion: Roadmap view with timeline visualization
- Illustration idea: Side-by-side comparison of all three view types
- Mention this is similar to Jira but integrated with GitHub
-->

---
layout: two-cols-header
---

# Issues — track work and bugs

::left::

## What are Issues?

- Conversation about a task, bug, or feature
- Assigned to team members
- Labeled and organized
- Linked to PRs and commits

::right::

## Issue components

- **Title:** Clear, concise summary
- **Description:** Detailed explanation
- **Labels:** bug, enhancement, documentation
- **Assignees:** Responsible team members
- **Milestone:** Group related issues
- **Projects:** Track progress

<!--
Presenter notes:
- Screenshot suggestion: GitHub issue page showing all components (title, description, labels, assignees, milestone)
- Screenshot suggestion: Issue list with different colored labels
- Illustration idea: Annotated issue showing each component with arrows
- Demo creating a new issue live and show how labels work
- Emphasize issue templates if time permits
-->

---

# Pull Requests (PRs)

## Propose and review changes

**Workflow:**
1. Create a feature branch
2. Make changes and commit
3. Open a Pull Request
4. Team reviews the code
5. Address feedback
6. Merge to main branch

**PR = Quality Gate**
- Code review before merging
- Automated tests (CI)
- Discussion and collaboration

<!--
Presenter notes:
- Screenshot suggestion: Complete PR page showing conversation, commits, checks, and files changed tabs
- Screenshot suggestion: PR workflow diagram from branch creation to merge
- Illustration idea: Flow chart showing PR lifecycle with decision points
- Show a real PR with review comments and CI checks
- Explain the difference between Draft PR and Ready for Review
-->

---

# Code Review best practices

## Why review code?

- Catch bugs early
- Share knowledge
- Maintain code quality
- Enforce standards

## Review guidelines

✅ Be constructive and respectful
✅ Focus on code, not the person
✅ Explain the "why" behind suggestions
✅ Approve when satisfied
❌ Avoid nitpicking minor style issues

<!--
Presenter notes:
- Screenshot suggestion: PR review interface showing inline comments, suggestions, and approval buttons
- Screenshot suggestion: Example of good review comment vs poor review comment (side by side)
- Illustration idea: Do's and Don'ts of code review with emoji indicators
- Share real examples of constructive comments
- Mention GitHub's "suggestion" feature for proposing changes
-->

---

# Merge strategies

## Different ways to integrate changes

**Merge commit**
- Preserves full history
- Creates a merge commit
- All commits remain visible

**Squash and merge**
- Combines all commits into one
- Cleaner history
- Loses individual commit details

**Rebase and merge**
- Linear history
- No merge commit
- Rewrites commit history

<!--
Presenter notes:
- Screenshot suggestion: Git graph showing all three merge strategies side by side
- Illustration idea: Before/after diagrams for each merge type showing commit history
- Demo using git log --graph to show different outcomes
- Explain when to use each strategy (feature branches vs hotfixes)
- Show GitHub's merge button options
-->

---

# Branch protection rules

## Enforce quality standards

**Common protections:**
- Require pull request reviews (1, 2, or more)
- Require status checks to pass (CI/CD)
- Require branches to be up to date
- Restrict who can push to branch
- Require signed commits

**Benefits:**
- Prevent accidental deletions
- Ensure code quality
- Maintain stable main branch

<!--
Presenter notes:
- Screenshot suggestion: GitHub branch protection settings page with all options visible
- Screenshot suggestion: Example of blocked push due to protection rules
- Illustration idea: Shield icon with checkmarks showing protected vs unprotected branch
- Demo attempting to push directly to protected main (should fail)
- Explain how to configure protection rules for main/production branches
-->

---

# Branch protection — example

```yaml
Protected branch: main

✅ Require pull request before merging
   ✅ Require 2 approvals
   ✅ Dismiss stale reviews
   
✅ Require status checks to pass
   ✅ build
   ✅ test
   ✅ lint
   
✅ Require conversation resolution
✅ Require linear history
✅ Include administrators
```

<!--
Presenter notes:
- Screenshot suggestion: Actual GitHub branch protection configuration matching this example
- Screenshot suggestion: PR that fails to merge due to protection rules not met
- Illustration idea: Checklist visualization showing all requirements
- Walk through each setting and explain its purpose
- Explain "Include administrators" - why it's important even for admins to follow rules
-->

---
layout: section
---

# Hands-on exercises

## Let's practice GitHub collaboration

**Note:** In the following exercises, replace:
- `YOUR_USERNAME` with your GitHub username
- `INSTRUCTOR_USERNAME` with the instructor's GitHub username

<!--
Presenter notes:
- Before starting exercises, ensure all students have GitHub accounts
- Walk around to help students who get stuck
- Consider pairing students for collaborative exercises
- Have backup exercises ready for faster students
-->

---
layout: two-cols-header
---

# Exercise 1: Create and link repository

::left::

## Create a new repository on GitHub
   - Go to GitHub.com → New repository
   - Name: `devops-training-YOUR_USERNAME`
   - Add README.md
   - Choose .gitignore (Node)

::right::

## Clone and make changes

   ```sh
   git clone https://github.com/YOUR_USERNAME/devops-training-YOUR_USERNAME.git
   cd devops-training-YOUR_USERNAME
   echo "## Description" >> README.md
   echo "This is my DevOps training project" >> README.md
   git add README.md
   git commit -m "Add project description to README"
   git push origin main
   ```

<!--
Presenter notes:
- Screenshot suggestion: Step-by-step screenshots of repository creation flow
- Screenshot suggestion: GitHub clone button and clone URL options (HTTPS/SSH)
- Illustration idea: Flow diagram from GitHub.com → create repo → clone → modify → push
- Common issues: SSH vs HTTPS authentication, Git not installed
- Show students where to find their repository URL
- Verify students can see their commit on GitHub after pushing
-->

---
layout: two-cols-header
---

# Exercise 2: Fork and contribute

::left::

## Fork the training repository
   - Navigate to `github.com/jeanparpaillon/tuto_devops_github`
   - Click "Fork" button
   - Fork to your account

## Clone your fork

   ```sh
   git clone https://github.com/YOUR_USERNAME/tuto_devops_github.git
   cd tuto_devops_github
   ```

::right::

## Add upstream remote

   ```sh
   git remote add upstream https://github.com/jeanparpaillon/tuto_devops_github.git
   git fetch upstream
   ```

<!--
Presenter notes:
- Screenshot suggestion: Fork button on GitHub and the forking process
- Screenshot suggestion: Network graph showing fork relationship
- Screenshot suggestion: Output of 'git remote -v' showing origin and upstream
- Illustration idea: Diagram showing original repo, fork, and upstream relationship
- Explain the difference between origin (your fork) and upstream (original repo)
- Demonstrate syncing fork with upstream using 'git fetch upstream && git merge upstream/main'
- Common gotcha: forgetting to add upstream remote
-->

---
layout: two-cols-header
---

# Exercise 3: Issues and Pull Requests

::left::

## Create an issue
   - Go to your repository
   - Issues → New issue
   - Title: "Add feature: user authentication"
   - Add description, labels (enhancement)
   - Assign to yourself

::right::

## Create a branch for the issue

```sh
git checkout -b feature/user-auth
# Make changes to your code
git add .
git commit -m "Add user authentication #1"
git push origin feature/user-auth
```

<!--
Presenter notes:
- Screenshot suggestion: Issue creation form with all fields filled
- Screenshot suggestion: Issue number and how it links to commits (using #1)
- Illustration idea: Timeline showing issue → branch → commits → PR → merge
- Demonstrate how #1 in commit message creates automatic link to issue
- Show students the difference between issue number and PR number
- Common mistake: forgetting to create branch before making changes
-->

---
layout: two-cols-header
---

# Exercise 3: Issues and Pull Requests (cont.)

## Steps (continued)

::left::

## Create a Pull Request

   - Go to GitHub → Pull requests → New pull request
   - Base: main, Compare: feature/user-auth
   - Title: "Implement user authentication"
   - Link to issue: "Closes #1"
   - Request review from a team member

::right::

## Review process

   - Reviewer: Add comments, request changes
   - Author: Address feedback, push updates
   - Reviewer: Approve the PR
   - Author: Merge the PR

<!--
Presenter notes:
- Screenshot suggestion: PR creation page showing base and compare branches
- Screenshot suggestion: "Closes #1" in PR description and how it auto-links
- Screenshot suggestion: Review workflow showing requested changes, comments, and approval
- Illustration idea: PR lifecycle diagram with all states (Open → Review → Changes Requested → Approved → Merged)
- Demonstrate inline code comments and suggestions
- Show how issue automatically closes when PR is merged
- Pair students for this exercise so they can review each other's PRs
-->

---

# Exercise 4: Project board (Kanban)

## Create a project board
   - Projects → New project → Board
   - Name: "Sprint 1"
   - Columns: Todo, In Progress, Done

## Add issues to board
   - Create multiple issues
   - Add labels: bug, feature, documentation
   - Drag issues to appropriate columns

## Configure automation
   - Auto-move to "In Progress" when PR is opened
   - Auto-move to "Done" when PR is merged
   - Filter by labels

<!--
Presenter notes:
- Screenshot suggestion: New project creation screen with Board template selected
- Screenshot suggestion: Project board with issues in different columns
- Screenshot suggestion: Automation workflow configuration
- Illustration idea: Before/after showing manual vs automated card movement
- Demonstrate dragging cards between columns
- Show how to add issues from different repositories to same project
- Explain the difference between organization-level and repository-level projects
-->

---

# Exercise 4: Project board (cont.)

## Explore interactions

### Labels and filtering
- Create labels: priority:high, priority:low
- Filter board by label
- Group by assignee or milestone

### Integration with PRs
- Link PR to issue
- Watch status update automatically
- See PR reviews in project view

### Milestones
- Create milestone: "v1.0 Release"
- Add issues to milestone
- Track progress

<!--
Presenter notes:
- Screenshot suggestion: Project with filters applied showing only high priority items
- Screenshot suggestion: Project view showing issue linked to PR with status indicators
- Screenshot suggestion: Milestone view showing progress bar
- Illustration idea: Connected diagram showing issue ↔ PR ↔ project ↔ milestone relationships
- Demonstrate custom fields in Projects (status, priority, etc.)
- Show insights and charts if time permits
- Encourage students to experiment with different views (Table, Roadmap)
-->

---

# Exercise 5: Branch protection

## Steps (20 minutes)

1. **Enable branch protection**
   - Settings → Branches → Add rule
   - Branch name pattern: `main`
   - Check: "Require pull request before merging"
   - Require approvals: 1

2. **Test protection**
   - Try to push directly to main (should fail)
   - Create a PR instead
   - Get approval and merge

<!--
Presenter notes:
- Screenshot suggestion: Branch protection settings page with options checked
- Screenshot suggestion: Error message when trying to push to protected branch
- Screenshot suggestion: PR showing "1 approval required" status
- Illustration idea: Shield protecting the main branch with red X on direct push
- Live demo: attempt git push to main and show the rejection
- Explain why even repository owners should follow protection rules
- Show students how to override in emergencies (and why not to!)
- Discuss naming patterns like `main`, `develop`, `release/*`
-->

---
layout: two-cols-header
---

# GitHub best practices — summary

::left::

**Issues:**
- Use clear, descriptive titles
- Add appropriate labels
- Link related issues and PRs
- Keep discussions focused

**Pull Requests:**
- Small, focused changes
- Write descriptive PR descriptions
- Reference related issues
- Keep PRs up to date with main

::right::

**Code Review:**
- Review promptly
- Be constructive
- Test the changes locally
- Approve only when satisfied

<!--
Presenter notes:
- Screenshot suggestion: Collage of well-written issues and PRs as examples
- Illustration idea: Checklist infographic of all best practices
- Emphasize "small PRs" - show example of 500 line PR vs 50 line PR
- Mention resources: GitHub Docs, GitHub Skills learning paths
- Encourage students to create templates in their repositories
-->

---
layout: two-cols-header
---

# GitHub best practices — summary (cont.)

::left::

**Branch Protection:**
- Protect main/production branches
- Require reviews
- Require status checks
- Enable automatic deletions of merged branches

**Project Management:**
- Use projects for planning
- Regular triage of issues
- Keep projects up to date
- Archive completed projects

::right::

**Collaboration:**
- Use teams for access control
- Document processes in CONTRIBUTING.md
- Use templates for issues and PRs
- Leverage GitHub Actions for automation

<!--
Presenter notes:
- Screenshot suggestion: Example CONTRIBUTING.md file from popular open source project
- Screenshot suggestion: Issue and PR templates in action
- Illustration idea: GitHub collaboration workflow diagram showing full cycle
- Recap key takeaways from the 2.5 hour session
- Share resources for continued learning (GitHub Docs, GitHub Skills, GitHub Community)
- Encourage students to practice on real projects
- Q&A time - address any remaining questions
- Remind about exercises and encourage completing them for practice
-->

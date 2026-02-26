# Git and Gitlab practical assignment

## Part 1: GitHub Tasks

### Subtask 1: Repository Setup
 Create two repositories on GitHub:
- One public
- One private

![](Public-private-repo.png)

### Subtask 2: Local Development
- Clone both repos on your local machine using HTTPS.

![](clone-public-private.png)

- In the private repo:

  1 .Create a branch called dev .

2. Add a few files (e.g.index.html ,readme.md ) and make at least two commits.

3. Push the dev branch to GitHub.

![](dev-branch.png)

### Subtask 3: Collaboration Workflow
- On GitHub, create a Pull Request PR to merge dev branch
- Review and merge the PR.
- Verify that changes are reflected in the 
main branch after merging.

![](dev-Push.png)

![](dev-merge.png)

![](merge-verified.png)

## Part 2: GitLab Tasks
### Subtask 4: GitLab Repository Setup

- Create a private repository on GitLab.
- Clone it on your local machine using SSH (not HTTPS).
- Create a simple project structure (e.g., src/app.py ,docs/guide.md )

![](gitlab-private-repo.png)
![](clone-private-ssh.png)
![](project.png)


### Subtask 5: Repository Mirroring
Create a mirror setup:
- Set the GitHub private repo as the mirror of your GitLab repo.
- Push some changes to GitLab and verify if the changes reflect in GitHub 
automatically.
- (Optional: configure the mirror using Git remote push URL or GitLab CI if 
needed)

![](Screenshot%202026-02-26%20161116.png)
![](Screenshot%202026-02-26%20161102.png)

### Subtask 6: Access Control
- Invite your friend to the GitLab private repository:
- Assign them the Guest role initially, observe the access.
- Then change their role to Developer, and let them push one file.

![](Screenshot%202026-02-26%20161323.png)
![](SHUB.png)
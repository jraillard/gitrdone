# Collaboration Essentials

Collaboration is where Git really shines. Here, you’ll set up remote repositories, learn how to pull changes made by others, and master common workflows like merging and rebasing.

You’ll also practice pushing your own changes to share your work with the world.

## Git Remotely

As we previously mentioned, **Git is a distributed version control**.

Meaning this technology allows us to have a `Remote repository` and multiple `Local repositories`.

But how to store those remote repository ?

&rarr; That's where **Git providers** come in.

GitHub, GitLab, Bitbucket, Azure DevOps, there are plenty of them ; here we'll be using **GitHub**.

## From Local to Remote

We already have a local repository, let's try to push it on GitHub. :rocket:

Go on GitHub to create an empty private repository :

![GH Create Repo first step](../assets/gh_create_repo_1.png)
![GH Create Repo second step](../assets/gh_create_repo_2.png)

Now whether you use SSH (secure one) or HTTPS (default one) on your GitHub account, get the remote git repository URL.

![GH Get remote Git Repo url](../assets/gh_gitrepo_url.png)

Come back to Fork and right click on **Remotes**, a dialog should open :
- **Remote** indicate the label associated to the remote repository ; all branches in the remote repository will be prefixed by `remoteName/`

  :bulb: By convention it is labelled as `origin` or `<prefix>Origin` if we have multiple remote repositories associated (see [forks section](#forks)).

- **Repository URL** is where you should put the previously gathered URL
- **Test connection** is a Fork GUI feature allowing us to see whether we have access to the remote repository locally
- **Add New Remote** to add the remote repository reference &rarr; **Click on it**
    
    :bulb: Under the hood, Fork basically runs the command `git remote add origin <yourGitUrl>`. You can see it through the Fork GUI git commands history feature.

    ![Fork git commands history](../assets/fork_gitcmd_history.png)

Well ... a new line appears under **Remotes** with GitHub Logo but nothing changes on the repository commits graph. :worried:

Sure &rarr; The remote repository is empty for now; let's push our local one. :rocket:

- Checkout the **main** branch
- Click on the **Push** button on the left-top corner
- Look at the dialog 

    ![Fork git push dialog](../assets/fork_git_push_dialog.png)

- Click on push to push your local branch to the remote repository
    
    &rarr; Doing a `git push` command under the hood

- Now look at the updated repository commits graph; you should see the **GitHub Logo** in a card next to local main branch card
  
  :bulb: That means that **remote main branch (origin/main) is now sync with your local main branch**

Let's try to do the opposite now : doing a change on remote and sync our local environment.

Go back to GitHub on the **Code section**, edit the `file.txt` file adding whatever you want in it and commit the changes.

:warning: **Commit directly to the main branch for this example, dont create a new branch.**

Now return on Fork, you don't see your new commit right ? We need to `fetch it first`.

Click on the **Fetch button** on the left-top corner and select **Fetch** in the opened dialog.

**origin/main** is now ahead of your **main** branch. To make them sync you have two ways : 
- using the **Pull button** on the left-top corner 
  - that's the `git pull` command run under the hood
  - :warning: be careful to have your local main branch checked out
- simply double click on **origin/main**
  &rarr; On Fork GUI, double click on a commit is doing a git checkout or git pull + git checkout depending on whether you click on a local or remote branch

:bulb: Did you notice the `Create tracking reference` in the Push dialog previously ? That's what make Push / Pull / Fetch possible. Pushing a branch is basically sending the local branch commit reference to the remote repository and getting back the associated reference on the remote repository to make a binding.

## From Remote to Local

Imagine the following situation : you're being hired on a company with an existing project you should work on.

In that case you shouldn't create a local repository and push to the remote one (you'll not be allowed to).

Instead you'll `clone it`.

Come back to GitHub and create a new repository called `second-repo`.

&rarr; **Make it public**

&rarr; Check the option `Add a README file`

Then also add a file into it called **file.txt** with the following text : **spoiler alert : it's still a useless file**.

Now go on the **Code tab** and click on the blue **<> Code** button.

Select either HTTPS / SSH as you did previously and copy the URL.

At this point you have two options : 

:one: Clone the repo in the common way using git commands 
  
  &rarr; Open a terminal in a folder where you want to clone the repo and run the command `git clone <remoteUrl>`.

:two: Clone the repo using Fork GUI
  - On the left-top corner click on **File / Clone**
  - Paste the URL in the **Repository URL** field
  - Select the parent folder (where the repository directory will be created)
  - Fill the **Name** field which contains the repository directory on your computer
  
    &rarr; By default it's the name of your repository 

    :bulb: **That's why repository naming conventions advise using only lowercase letters, hyphens and numbers.**

Et voilà ! You're now able to either initiate or clone a remote repository. :sparkles:

## Pull / Merge Request

Previously we created branches and merged them into the main branch alone.

In real-world we don't do this : default branch and some special branches (we'll see it [later on](./step5_branching_strategies.md)) should be protected.

Meaning that we can't directly push changes to it, we must do a `pull request` (or `merge request`, both terms are used nowadays) containing our changes. Then when it's accepted, changes are merged into the targeted branch.

Protecting a branch and enforcing those requests allows several things such as : 
- Many persons cannot edit the same branch at the same time
- Some can review the changes before accepting it for merge
- Additional checks could be run automatically (security, unit tests, linting, building artifacts, etc.)

Ok so let's do it ! Create our first **GitHub ruleset**. :rocket:

Go back to GitHub and switch to the **Settings tab**.

Select **Rulesets** under the **Rules** dropdown list, click on the **New ruleset button** and fill the form as follows before clicking on **Create** button :

![GitHub create default ruleset - 1](../assets/gh_default_ruleset_1.png)
![GitHub create default ruleset - 2](../assets/gh_default_ruleset_2.png)
![GitHub create default ruleset - 3](../assets/gh_default_ruleset_3.png)

&rarr; The core work is done on the third capture when we set up both requiring pull request before merging and block force pushes (meaning we can't rewrite the targeted branch).

:bulb: Options are here to ensure a **manual approval is required** and every **change to the branch where we made a pull request triggers a new approval check**. Also **conversation**, the GitHub feature to make reviews on the code, **should always be resolved** before accepting a pull-request. **Allowed merge methods** is an option to tell how the repository graph (or history) should look like after pull-request resolve : we put **squash** in it ([others are also allowed](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)). It's a common way of doing it as it results in a single commit for every changes included in a pull-request ; keeping the history clean in medium to large size project.

Let's try then ! On your local machine :
- Edit `README.md` for instance
- Checkout main branch
- Commit changes
- Try to push ... :bomb:

  ![Fork push on protected branch](../assets/fork_push_on_protected_branch.png)

  &rarr; Error message is clear : you're violating repository rules and therefore are not allowed to push.

  :bulb: Note that if we hadn't checked the option **Block force pushes** on GitHub Ruleset, we could have bypassed this error message by checking **Force push** option on the Fork Push dialog.

Now do it properly by creating a branch called **feature/doc** on top of your main local branch ; so that it contains your previous commit.

Push it to GitHub and create a Pull-Request on the **Code tab** by clicking on **Compare & pull request** button.

&rarr; Here you're allowed to add title, description but moreover specify the targeted branch you want to make the pull-request into.

Look through the Pull Request tabs : **Conversation, Commits, Checks, Files Changed**. They allow you to add global reviews or specific to one piece of code.

> **TLDR :** On GitHub, for security concerns, even an owner isn't allowed to approve its own Pull-Request ; you should add other people to check your work. Therefore when you work alone on a repository, just skip the **Require a pull request before merging** option. You can still keep branch protection and check for status check if you add CI-CD pipelines though (one subject of the [next course](https://github.com/jraillard/parkndeploy)).

So update your previously created ruleset to remove the mentioned option before coming back to the pull request on GitHub. :broom:

On fork then, let's clean the repo : double click on the remote main branch (in order to make them sync as they don't have same commits now). Also delete the `feature/doc` and `origin/feature/doc` branches if you didn't do it while resolving pull-request.

## Forks

Little aside about what `Forks` are.

It's being used on almost all **open source projects** and sometimes in **big companies**.

A fork is a personal copy of someone else’s repository on a Git provider (GitHub for instance). It allows you to freely experiment and make changes without affecting the original project. You can later suggest your changes back to the original repository via a pull request.

Optionally you can follow the official [Github Fork practice](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) in order to test this feature. :eyes:

Keep in mind that in most companies, it's not being used as it adds another level of complexity.

## Conflict management

Here's the **most important git feature**. 

Remember what we saw at first hand about **distributed version control** tool ?

> :bomb: **Conflict management is their main issue.** :bomb:

Why is it ? Let's see it with a sample : 

- Create a branch **feature1** from **main**
- Add the following text at the end of **file.txt** : **The pen is red.**
- Checkout **main** again and create another branch **feature2** from it
- Add the following text at the end of **file.txt** : **The pen is blue.**
- Push both branches to origin
- Create a pull-request only from **feature1** to main and merge it
- Then create a pull-request from **feature2** to main and ... **boom !** :bomb:

    &rarr; Your gitgraph should now look like this : 

    ```mermaid
    gitGraph
    commit id: "commitA" tag: "main"
    branch feature1
    commit id: "commitB" tag: "feature1"
    checkout main
    branch feature2
    commit id: "commitC" tag: "feature2"
    checkout main
    merge feature1
    merge feature2 id: "conflict" type: HIGHLIGHT
    ```

To solve this conflict you'll have two ways : 
- `merge` **main** into **feature2**
- `rebase` **feature2** to the last commit from **main**

&rarr; We already saw the difference between those but I'll put **my personal opinion** on it :

> Prefer `rebase` when you make a pull-request on protected branch ; prefer `merge` when you make a pull-request on unprotected branch. 

:one: **Rebase makes sure every change is applied commit by commit** instead of ignoring branch history and computing one big changes between branches (which might be critical for protected branches).

:two: In terms of **git graph visual** : unprotected branches come from and go into protected branches; protected branches are never "injected" into others.

:three: Rules :one: and :two: are fair enough no ? :innocent:

So practice it : **rebase** **feature2** on the last main branch commit and push it to origin.

&rarr; Here a **conflict** banner should appear on top of Fork GUI, just click on `Resolve` to be redirected to the **Conflict management tab**

![Fork rebase editor](../assets/fork_rebase_editor.png)

![Fork file conflict editor](../assets/fork_file_conflict_editor.png)

Finally push **feature2** to remote ... **Wait what** ?! :neutral_face:

![Fork push rebased branch error](../assets/fork_push_rebasedbranch_error.png)

Did you understand the displayed error ? :confused:

&rarr; What the remote repository is telling us is that you're trying to push **feature2** branch that has now for **parent commit** the commit created on **main** by the **feature1 pull-request** you just resolved whereas on the remote, the parent commit is still the first commit you initially pushed.

> In other words : your **local feature2 reference is different from the origin/feature2 reference**.

:bulb: That's where `force push` option comes in handy !

When your local branch history has diverged from the remote (for example, after resolving conflicts or rewriting commits), a force push (`git push --force`) lets you overwrite the remote branch with your local changes, syncing them up.

***Just be careful force pushing can overwrite others' work if you're collaborating, so use it thoughtfully!***

Retry to push by checking the `Force push` in the dialog and you should now be allowed to resolve your pull-request without error conflicts. :star2:

## Git next level

With collaboration down, it’s time to expand your toolkit with advanced Git commands and features. :eyes: 

➡️ Explore the next step [here](./step4_advanced_git.md).
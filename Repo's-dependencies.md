# What is git submodules

A git submodule is a record within a host git repository that points to a specific commit in another external repository. Submodules are very static and only track specific commits. Submodules do not track git refs or branches and are not automatically updated when the host repository is updated. When adding a submodule to a repository a new .gitmodules file will be created. The .gitmodules file contains meta data about the mapping between the submodule project's URL and local directory. If the host repository has multiple submodules, the .gitmodules file will have an entry  for each submodule.

# How to work with submodules

Git submodules allow you to keep, as a subdirectory of your repository, another repository at a particular snapshot in time, in this way incorporating and tracking version history of the external code. A git submodule points to a specific commit in an external repository. It is static and only tracks specific commits, but it does not track git refs or branches and is not automatically updated when that repository is updated.

Currently the firmware repos have only one depndent submodule: **'DirectForceDeps'** repo located in the **'Deps'** folder. We can consider it as a repo inside a repo, but with some restrictions that were already metioned. So, if we want to get some info abuot submodule repo we can go to the 'Deps' folder and use common git commands.

When we call a 'git status' or 'git log' command in the directory of the submodule, we will see that the submodule repo is in the detached HEAD state. It's normal because the parent repo updates only a specific git revision for its submodules and does not track submodules git refs or branches, as it was said above:

    slayer@SergeysPC MINGW64 /d/work/Tests/TestRepo/Deps ((0ab24e4...))
    $ git log
    commit 0ab24e401ef65990d06baea16d380f7ac3f2c3f2 (HEAD, origin/master, origin/HEAD)
    Author: Sergey Krasilnikov <sergey.krasilnikov@promwad.com>
    Date:   Tue Feb 13 16:19:34 2024 -0300
        
        Commit message

But what we need to do if we want to add some changes to the particular branch of the submodule? First of all we should go to the submodule folder and checkout a branch we want to work with. In case of VRS repos the main working branch for submodules is 'development'.

    cd ./Deps
    git checkout development
    git pull

These commands update our local 'development' branch from the server. Now we are ready to fork from 'development', make our changes in a new local branch, commit them, merge to the 'development' branch, and push to the server:

    git checkout -b dev/my_dev_branch
    git add ./my_new_file
    git add ./my_changed_file
    git commit -m "My test changes for local dev branch"
    git checkout development
    git merge dev/my_dev_branch -m "My changes for development branch"
    git push origin development

After that **'DirectForceDeps'** repo's pipelines will start and commit these new changes into all repos that have **'DirectForceDeps'** as a dependent submodule. Then you just need to pull you changes in other parent repos to get them updated with the latest submodules commits.

# Recomendations
For better working approach one can use these recomendations:
* Push only the 'development' branch of the **'Deps'** submodules to the server;
* Use local branches forked from 'development' for testing working changes;
* Don't forget to pull submodule's branches (e.g. 'development'), because as a rule the submodule repo remains in detached HEAD state, and local branches are not up to date;
* Push commits to the 'origin/development' branch one by one, because a commit message of the head commit will be used to send changes to all other parent repos, if one pushes several commits at once, all messages except the last one will be lost in the parent repo commit history;
* Also one can clone the **'DirectForceDeps'** not as a submodule, but as a standalone repo to spectate and watch its changes in a more convinient way or use it as a regular repo to make, commit, and push changes.
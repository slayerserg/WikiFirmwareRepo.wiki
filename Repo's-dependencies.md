# What is git submodules?

A git submodule is a record within a host git repository that points to a specific commit in another external repository. Submodules are very static and only track specific commits. Submodules do not track git refs or branches and are not automatically updated when the host repository is updated. When adding a submodule to a repository a new .gitmodules file will be created. The .gitmodules file contains meta data about the mapping between the submodule project's URL and local directory. If the host repository has multiple submodules, the .gitmodules file will have an entry  for each submodule.

# How to work with submodules

Git submodules allow you to keep, as a subdirectory of your repository, another repository at a particular snapshot in time, in this way incorporating and tracking version history of the external code.

A git submodule points to a specific commit in an external repository. It is static and only tracks specific commits, but it does not track git refs or branches and is not automatically updated when that repository is updated.
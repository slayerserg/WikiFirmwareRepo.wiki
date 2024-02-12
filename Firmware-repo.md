# Branches

The firmware repo has 3 main branches:
* development
* release
* hotfix

## The 'development' branch
	Common properties:
		Delete: **no**
		Force push: **yes**
		Direct merge or push commits without a pull request: **yes**

	Pull requests into this branch:
		From what branches: **all**
		Require conversation resolution before merging: **yes**
		Require approve form the number of reviewers: **0**
			
This branch should be used for everyday work, developers can fork form it prepare their changes and merge commits to this branch or push directly
The development branch has its own pipelune build that creates artifatcs indicating current date and sequential build number.
Build artifacts created from the development branch could be used for internal purposes like testing or self-running, but it's depricated to use them for public releases
	
## The 'release' branch
	Common properties:
		Delete: **no**
		Force push: **no**
		Direct merge or push commits without a pull request: **no**

	Pull requests into this branch:
		From what branches: **'development' or 'hotfix' only**
		Require conversation resolution before merging: **yes**
		Require approve form the number of reviewers: **1**

The release branch is used for preparing and creating release builds from the development branch. When some ammount of work is ready to be build as a release, a pull request should be created from development to the release branch
Pull requests to the release branch are possible only from the development ot hotfix branches. In case of creating the pull request from the development branch, its title should include "RELEASE" text. For example: "[RELEASE] Implement recent changes for profile settings"
If one use wrong branch for pulling into release or wrong commit message, a pull request pipeline will failed witn an error. Additionally pull requests into the release branch could contain as chackings as: approval from reviewers, resolving all comments, and so on
After passing all checks the pull request could be merged into release, and then a new pipeline starts. During this build will be prepared build artifacts with indicating current date and release version number. These artifacts can be used fo public releases
The release branch could not be deleted or force pushed

## The 'hotfix' branch
	Common properties:
		Delete: **no**
		Force push: **no**
		Direct merge or push commits without a pull request: **yes**

	Pull requests into this branch:
		From what branches: **all**
		Require conversation resolution before merging: **yes**
		Require approve form the number of reviewers: **0**
			
This branch is used only for quick fixes and the following pull request into the release branch. The hotfix branch doesn't have its own pipelines

***

# Pipelines

Firmware repos have 3 pipelines:
		
- on push into the development branch
> Starts when one push to the development branch o merge their branch into development
- on pull request into the release branch
> Starts when a pull request into the release branch is created, edited or modified (also when anything was pushed into the branch we want to merge, while the pull request is already created)
- on push into the release branch
> Starts when one applies and merge the pull request from 'development' o 'hotfix' branches

		On push to development:
			1. Prepare and populate environment variables
			2. Checkout firmware repo ('development' branch)
				2.a. Checkout ble repo in case of FW ('development branch')
			3. Checkout Encryption repo  ('development' branch)
			4. Install Cube IDE
				4.a. Install Atollic Studio in case of FW
			5. Build firmware project (Production build configuration)
				5.a. Build ble project in case of FW (Production build configuration)
			6. Encrypt and copy binaries (without a version number) to the output folder
			7. Publich artifacts with the particular date and build number
			
		On pull request to release:
			1. Check if source branches are 'development' or 'hotfix'
			2. Check that a PR name contains a 'RELEASE' (from 'development') or 'HOTFIX' (from 'hotfix') sign
			3. Prepare and populate environment variables
			4. Checkout firmware repo (source PR branch)
				3.a. Checkout ble repo in case of FW ('release' branch)
			4. Install Cube IDE
				4.a. Install Atollic Studio in case of FW
			5. Build firmware project (Production build configuration)
				5.a. Build ble project in case of FW (Production build configuration)
			
		On push to release
			1. Check a build type (could be 'RELEASE' or 'HOTFIX') according to a pull request title
			2. Prepare and populate environment variables including a version number
			3. Checkout firmware repo ('release' branch)
				3.a. Checkout ble repo in case of FW ('release' branch)
			4. Checkout Encryption repo ('release' branch)
			5. Install Cube IDE
				5.a. Install Atollic Studio in case of FW
			6. Build firmware project (Production build configuration)
				6.a. Build ble project in case of FW (Production build configuration)
			7. Encrypt and copy binaries (with a version number) to the output folder
                        8. Put a version tag on the commit
			8. Push all merged changes to 'hotfix' in order to make it updated
			9. Publich artifacts with the particular date and version> 
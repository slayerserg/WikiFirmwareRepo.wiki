Firmware repos have 3 pipelines:
		
1. on **push** into the **'development'** branch
> Starts when one pushes to the 'development' branch o merges their branch into 'development'
2. on **pull request** into the **'release'** branch
> Starts when a pull request into the 'release' branch is created, edited or modified (also when anything was pushed into the branch one wants to merge, while the pull request is already created)
3. on **push** into the **'release'** branch
> Starts when one applies and merge the pull request from 'development' or 'hotfix' branches

## On push to 'development'
1. Prepare and populate environment variables
2. Checkout firmware repo (**'development'** branch)  
    a. Checkout ble repo in case of FW (**'development'** branch)
3. Checkout Encryption repo (**'development'** branch)
4. Install Cube IDE  
    a. Install Atollic Studio in case of FW  
5. Build firmware project (Production build configuration)
    a. Build ble project in case of FW (Production build configuration)
6. Encrypt and copy binaries (without a version number) to the output folder
7. Publich artifacts with the particular date and build number
			
## On pull request to 'release'
1. Check if source branches are **'development'** or **'hotfix'**
2. Check that a PR name contains a **'RELEASE'** (from **'development'**) or **'HOTFIX'** (from **'hotfix'**) sign
3. Prepare and populate environment variables
4. Checkout firmware repo (source PR branch)  
    a. Checkout ble repo in case of FW (**'release'** branch)
5. Install Cube IDE  
    a. Install Atollic Studio in case of FW
6. Build firmware project (Production build configuration)  
    a. Build ble project in case of FW (Production build configuration)
			
## On push to 'release'
1. Check a build type (could be **'RELEASE'** or **'HOTFIX'**) according to a pull request title
2. Prepare and populate environment variables including a version number
3. Checkout firmware repo (**'release'** branch)  
    a. Checkout ble repo in case of FW (**'release'** branch)
4. Checkout Encryption repo (**'release'** branch)
5. Install Cube IDE  
    a. Install Atollic Studio in case of FW
6. Build firmware project (Production build configuration)  
    a. Build ble project in case of FW (Production build configuration)
7. Encrypt and copy binaries (with a version number) to the output folder
8. Put a version tag on the commit
9. Push all merged changes to **'hotfix'** in order to make it updated
10. Publich artifacts with the particular date and version> 
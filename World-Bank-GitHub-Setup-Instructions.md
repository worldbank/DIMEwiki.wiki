DIME team members can join the World Bank GitHub group, which allows the creation of private repositories. Here's how it's done:

#### 1. Create a GitHub account

- If you do not already have a GitHub account, open one at [this link](https://github.com/join?source=header-home). You don't need to use you World Bank e-mail and you can use an account you already have as a member of this group.

#### 2. Set up [GitHub Desktop](https://desktop.github.com/)

- GitHub Desktop is approved for use on Bank-issued laptops. Feel free to use any GUI software you like (such as [GitKraken](https://www.gitkraken.com/), which is also approved for connection to Bank team repos) or stick to the command line.

#### 3. Join the World Bank GitHub group

- Complete the [GitHub pilot MOU](https://www.dropbox.com/s/l4b7rrd2s6540m1/Request%20to%20join%20World%20Bank%20GitHub%20group.msg?dl=0?dl=0) and send it to the GitHub team (github@worldbank.org). They will add you to the group.

#### 4. Create your repositories

- To create a repo in the World Bank GitHub group, send the following email to your manager and to `github@worldbank.org` with the subject line "Approval Required: Create GitHub Repository [NAME]".

```
Hi [MANAGER], can you please approve the following request for GitHub repository creation:
 
Repository Name:

Repository Description/Purpose: 

Team Name: 

Team Maintainer: 

I am aware that my employee named above as "Team Maintainer" is requesting creation of a code repository in the World Bank Group's Github.com site, for the purpose described above. This site allows for the publishing and public consumption of reproducible research and code. I agree that I have read the rules applicable to such access and agree to assist in upholding them to the best of my ability.

Manager's Name: 
```

- The manager should reply to the email with a confirmation of approval and the GitHub team will then notify you when the repository is open.

- Repositories are private by default. If your repository will contain research code that is not ready to be shared with the world (e.g. data cleaning, exploratory analysis), you'll probably want to keep it that way.

- If the content of the repository can be public, it's occasionally easier to create it using your personal account. However, if you are creating a repo to share commands, or templates, or apps created as part of your project, or the replication folder for a paper, you may want it to be linked to the World Bank group so people can find it without having to look for your username.

#### 5. Clone the GitHub repo to your computer

- Click `Clone or download` on your repo's main page, then `Open in Desktop` and `Allow`. It's best practice to have your GitHub folder on your local computer, not in Dropbox, and sync changes using GitHub. If you insist on having this folder on Dropbox, please get in touch with the Data Coordinators to discuss the details on how to do it.

- [This presentation](https://www.dropbox.com/s/mvf895eofw0ok3o/Git.pdf?raw=1) gives full details on how to sync a Git repo for the first time. 

#### 6. Configure .gitignore

- .gitignore tells GitHub desktop which files in your local computer should be pushed to the cloud. You can find a template .gitignore [here](https://github.com/worldbank/DIMEwiki/blob/master/Topics/GitHub/gitignore_template.txt). Download it and save it in your repository's folder under the name `.gitignore`, _not_ gitignore.txt. This template assumes your repository has the folder structure created by `iefolder`, but you can adapt it.

- As a general rule, only text files should be stored in GitHub. That includes, for example, `.do`, `.csv`, `.txt` `.tex` and `.R`. Binary files such as `.pdf`, `.xls` and `.png` don't have support for the version control feature, so it's best to keep them only in your Dropbox folder. They are ignored by our template .gitignore, and if you need to upload _final_ versions of images and other ignored formats, for example for a replication folder, you should upload them manually using the browser.

- Please note that _no personally identifiable information should ever be uploaded to GitHub_. That includes codes saying "Jone Doe wasn't present for the interview", so check your codes for that sort of comment and make sure to _never_ upload any identified data set.

#### 7. Copy your folder from Dropbox to GitHub

- Copy only your DataWork folder, or equivalent, to the local GitHub folder and commit it to GitHub. This is the only time you will make a commit directly to the master branch.

- Your entire folder structure should be visible on GitHub, even if the files inside a folder are not on the cloud. This will allow collaborators to replicate your code without getting errors for non-existing paths. To make sure all folders are loaded, you can use [ietoolkit](https://github.com/worldbank/ietoolkit)'s `iegitaddmd`.

#### You're all set. Write an awesome code!
World Bank staff can access the World Bank GitHub group, which allows the creation of private repositories. Here's how it's done:

#### 1. Create a GitHub account

You can do it in [this link](https://github.com/join?source=header-home). You don't need to use you World Bank e-mail.

#### 2. Set up [GitHub desktop](https://desktop.github.com/)

You can also use any other Git software of your preference that can be connected to GitHub. GitHub desktop can be installed in Bank computers without admin privileges.

#### 3. Join the World Bank GitHub group

Fill the [GitHub pilot MOU](https://www.dropbox.com/s/l4b7rrd2s6540m1/Request%20to%20join%20World%20Bank%20GitHub%20group.msg?dl=0?dl=0) and send it to the GitHub team (github@worldbank.org). They will add you to the group.

#### 4. Create your repositories

To create a repo in the World Bank GitHub group, fill [this form](https://www.dropbox.com/s/af8mq4bhftusdef/Request%20to%20create%20new%20repository.msg?dl=0) and send it to Arianna and the GitHub team. The GitHub team will contact you with details about the repository creation. 

You should be ready to tell them if you want a public or private repository. If your repository will contain research code that is not ready to be shared with the world (e.g. data cleaning, exploratory analysis), you'll probably want to make it a private repository. If the content of the repository can be public, it's usually easier to create it using your personal account. However, if you are creating a repo to share commands, or templates, or apps created as part of your project, or the replication folder for a paper, you may want it to be linked to the World Bank group so people can find it without having to look for your username.

#### 5. Clone the GitHub repo to your computer

Click `Clone or download` on your repo's main page, then `Open in Desktop` and `Allow`. It's best practice to have your GitHub folder on your local computer, not in Dropbox, and sync changes using GitHub. If you insist on having this folder on Dropbox, please get in touch with the Data Coordinators to discuss the details on how to do it.

#### 6. Configure .gitignore

.gitignore tells GitHub desktop which files in your local computer should be pushed to the cloud. You can find a template .gitignore [here](https://github.com/worldbank/DIMEwiki/blob/master/Topics/GitHub/gitignore_template.txt). Download it and save it in your repository's folder under the name `.gitignore`, _not_ gitignore.txt. This template assumes your repository has the folder structure created by `iefolder`, but you can adapt it.

As a general rule, only text files should be stored in GitHub. That includes, for example, `.do`, `.csv`, `.txt` `.tex` and `.R`. Binary files such as `.pdf`, `.xls` and `.png` don't have support for the version control feature, so it's best to keep them only in your Dropbox folder. They are ignored by our template .gitignore, and if you need to upload _final_ versions of images and other ignored formats, for example for a replication folder, you should upload them manually using the browser.

Please note that _no personally identifiable information should ever be uploaded to GitHub_. That includes codes saying "Jone Doe wasn't present for the interview", so check your codes for that sort of comment and make sure to _never_ upload any identified data set.

#### 7. Copy your folder from Dropbox to GitHub

Copy only your DataWork folder, or equivalent, to the local GitHub folder and commit it to GitHub. This is the only time you will make a commit directly to the master branch.

Your entire folder structure should be visible on GitHub, even if the files inside a folder are not on the cloud. This will allow collaborators to replicate your code without getting errors for non-existing paths. To make sure all folders are loaded, you can use [ietoolkit](https://github.com/worldbank/ietoolkit)'s `iegitaddmd`.

#### You're all set. Write an awesome code!
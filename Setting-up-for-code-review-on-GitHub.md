1. Create a repo
1. Open the repo folder on GitHub desktop and copy your DataWork folder to it. **Don’t sync it to the cloud just yet!**
1. Save the [template gitignore](https://github.com/worldbank/DIMEwiki/tree/master/Topics/GitHub) in that repo and edit it to match your folder structure and file format needs. Remember it must be saved as .gitignore, not as a .txt file. Otherwise, GitHub won’t identify it.
1. Use [iegitaddmd[(https://github.com/worldbank/ietoolkit/blob/master/src/ado_files/iegitaddmd.ado) command to create a markdown file in all of your local folders. Otherwise, it's possible some empty folders that are necessary for the code to run won't be loaded to GitHub.
1. Open the GitHub desktop app and make sure that only the codes (do-files, R files, txt, tex, etc) and **de-identified raw data files** are loaded to GitHub. 
- Load only the data files that are used as primary inputs for your codes, ignore the ones that are created by your scripts. 
- Check that all the folders in DataWork were loaded, even if they are empty. 
- Check that no personally identifiable information was loaded.
1. Use the read me and wiki features of GitHub to create an overview of your project and a data-map explaining data sources, final data sets, and main outputs. This is supposed to allow your reviewer to understand the project enough to usefully review the code.
- Here are examples of how to this for [data cleaning structure](https://user-images.githubusercontent.com/15252541/35160627-b174770c-fd0b-11e7-8966-d0af3d8b376a.png) and [folder structure](https://user-images.githubusercontent.com/15252541/35160668-d3e1e180-fd0b-11e7-9d5a-3e2bc9380261.png)
1. Create a code review branch on your repo. This way, the reviewer can make changes to your code while you keep working on your project.
1. Create an issue on the issues page called “Code review — month/year” and list the things you’d like your reviewer to pay particular attention to. Use this issue to tell your reviewer (1) the path and name of the cleaned data set to be published on the Microdata Catalog (2) the path and name to the data set used for analyses (3) the path and name of the file with the results that will be shared
1. Go to the GitHub website and manually upload outputs that you want your reviewer to be able reproduce, but whose formats (.png, .pdf, .xls, etc) are ignored by GitHub, to their respective folders on the code review branch
1. Add your reviewer to the repo
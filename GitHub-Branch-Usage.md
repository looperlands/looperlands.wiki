Looperlands (LL) uses Git as its versioning control system and GitHub as its git repository host.

All contributors are expected to create a branch from main and frequently merge their branch into main when they have
made substantial changes. It is far better to merge once a day than once a month because your branch will get out of 
sync with main and merge conflicts will arise. 

The following is a useful configuration that will create a remote branch automatically for new branches:
```
git config --global push.autoSetupRemote true
```

### 1) Creating a Branch

Checkout main and pull to get the latest from main.
Replace the `mapId`, and the date `mapId_map_8_18_2023` (branch name) with your mapId and whatever the current date is.
Note that the name of the branch doesn't really matter, it just needs to be descriptive and unique. 

```bash
git checkout main
git pull
git checkout -b mapId_map_8_18_2023
```

### 2) Pushing to a Branch
The following command should only be run once per development environment (like a computer).
```bash
git config --global push.default current
```
Add and commit your changes to Git. Finally, push your branch to the LooperLands Github Repository.
```bash
git status # check for things in red that need to be commmited
git add newFileNameHere # new files need to be explicitly added
git add . # this will add all the files already tracked by git in the current directory
git commit -m "Put a descriptive commit message here describing what you added or changed"
git push
```

For users unfamiliar with git, this is the equivalent of saving your changes to the cloud because Github is online.

### 3) Merging into main
![image](https://github.com/looperlands/looperlands/assets/128100383/594a497f-453b-4dd7-86c1-e3a613604cd4)

The output of the push command above will show the following every time a new branch is pushed to Github. It allows 
you to open a pull request. 

Pull requests are required to merge into main. They must be approved by BalksHamster or Smileyphase.

Click the link highlighted in Red to make a pull request. 

On the next page click "Create pull request".
![image](https://github.com/looperlands/looperlands/assets/128100383/4a971ffd-c684-4ee8-b931-7054ed5c18f1)

BalksHamster usually merges pull request every day.

Note, you could use the Github.com platform to create a pull request after pushing as well. This [link](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) shows how.

### 4) Go to step 1
After you've merged your branch, you can go back to step one to make a new branch for your newest changes.



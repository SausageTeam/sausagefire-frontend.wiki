1. Clone this project (only clone once)
```
git clone https://github.com/BaconFireTeam/OnboardWebApp-Frontend.git
```
2. I will create a new release_DATE branch every day. Follow those steps: 
```bash
git checkout master
git pull origin master
git checkout -b release_DATE
git pull origin release_DATE
git checkout -b yourname_feature
```
3. After you pull everything from the daily release branch. Start Code.
```bash
# add whatever you code (locally)
git add .
# commit (locally)
git commit -m "say what you do for this commit"
# push to GitHub (remote)
git push origin yourname_feature
```
4. Raise Pull Request

Reference from [BaconFireTeam wiki page](https://github.com/BaconFireTeam/OnboardWebApp-Frontend/wiki/Git)
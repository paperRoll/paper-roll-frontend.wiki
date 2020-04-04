###### ***Do not just copy, paste and run the comment line below directly, please read the description first. As well, please change the placeholder when it needs. Do things after you think clearly. If you don't understand, check online see how the other people did first.***

## Getting Started

### 1. Clone this project
Before you actually start woking on this project, you should clone the **remote** repository to your **local** using the following command:
```
git clone https://github.com/paperRoll/paper-roll-frontend.git
```
###### Notice: Please only do this once.

### 2. Checkout develop branch
After you finish the **Step 1**, you should get the codebase on `master` branch, which we use only for releasing a version of the application. We will use `develop` branch to merge all of our daily work. Therefore, you should checkout and pull the actually codebase we are working on from `develop` branch. Please run the following command:

```bash
# checkout a new develop branch on your local
git checkout -b develop.

# pull codebase from remote develop branch
git pull origin develop
```
###### Notice: Please only do this once.

### 3. Install the dependencies
Install all the required dependencies on your local machine. Otherwise, you won't be able to run the application.

```bash
npm install
```

## Development Life Cycle
The following section provided a simple instruction that what you should do in your daily work. Please notice that it won't 100% match the actually case. If you find another output, please try to read the output carefully and figure it out by yourself first. If you really feel you are stucking, then please let the team lead know.

### 1. Before Work
In the normal case, when you developed a new feature, you should checkout the lastest codebases from `develop` branch, then checkout your only branch.

```bash
# find out which branch you are on, make sure yor switch to develop branch
git branch

# (Optional) If you are not on the develop branch, checkout out to it
git checkout develop

# pull the lastest update code
git pull origin develop

# checkout a new branch (i.e. martin/navbar)
git checkout -b your_name/feature_name
```
### 2. On Work
Please commit your code as soon as you finish a feature. Try not cover everything within one commit before you push. To commit your code, please run the following command:

```bash
# add files you have edited (not recommend this way, if possible, do it individually)
git add .

# commit your change
git commit -m "explain what you are doing"
```

### 3. After Work
After you finish your feature, you should commit your code first, then resolved the conflict, then raise a PR to the `develop` branch. You should push your code to your remote branch first, then resolved the conflict locally, just in case you mess up on the resolving.

```bash
# make sure you are on the correct branch
git branch

# add files you have edited (not recommended, if possible, do it individually)
git add .

# commit your change
git commit -m "explain what you are doing"

# check if everything is all set
git status

# push your code to your remote branch
git push origin yourname/feature_name

# pull the develop branch
git pull origin develop

# resolve the conflict (if they have)

# push the code with the resolving to your remote branch again
git push origin yourname/feature_name

# raise a PR to the develop branch
```
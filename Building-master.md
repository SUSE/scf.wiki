IN PROGRESS

## From `develop`

git clone https://github.com/SUSE/scf
cd scf
git fetch -p
  OR
cd scf
git fetch —-all
  THEN
git checkout master
git pull
git merge --no-ff origin/develop ** ONLY FOR NON-CHERRY PICKED DEVELOP
vim CHANGELOG.md 
use git log —-graph to evaluate changes
git add CHANGELOG.md 
git commit -m 'Update changelog'
git tag 2.7.0
git checkout develop
git pull
git merge --ff-only master ** ONLY FOR NON-CHERRY PICKED DEVELOP
git push --tags origin master develop
create PR in Github that merges master to develop
get someone to review & approve
(figure out the release note process in Git)

## From cherry-picked PRs
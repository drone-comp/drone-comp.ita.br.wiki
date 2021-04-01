git clone https://github.com/verri/drone-comp.git 

cd drone-comp 

git branch seunome

git checkout seunome

mkdir content/authors/seunome

cd content/authors/seunome

vim _index.md

cp ~/avatar.jpg content/authors/seunome

git add *

git status

git commit -am "seunome bio"

git push --set-upstream origin seunome
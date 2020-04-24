Welcome to the smark wiki!

This repository is generated from [ModernCppStarter](https://github.com/TheLartians/ModernCppStarter/tree/master)

## Pull changes from template repository.

Quote: [Daniel Doblado: github-pull-changes-from-a-template-repository](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository)

```shell
git remote add template https://github.com/TheLartians/ModernCppStarter/tree/master
git fetch --all
git merge template/master --allow-unrelated-histories
```
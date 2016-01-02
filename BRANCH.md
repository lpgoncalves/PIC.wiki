Branches ("ramos") são utilizados para desenvolver funcionalidades isoladas umas das outras, o famoso desenvolvimento paralelo. O branch master é o branch "padrão" quando você cria um repositório. Use outros branches para desenvolver e mescle-os (merge) ao branch master após a conclusão.

![Image Alt](http://rogerdudler.github.io/git-guide/img/branches.png)

###CRIAR BRANCH
- Criar um novo branch chamado "exemplo" e selecione-o usando:
```sh
git checkout -b exemplo
```


###RETORNAR/TROCAR DE BRANCH
- Retorne para o ** branch "master" ** usando:
```sh
git checkout master
```


###DELETAR BRANCH
- Remova o branch da seguinte forma:
```sh
git branch -d exemplo
```
Um branch não está disponível a outros a menos que você envie o branch para seu repositório remoto com o comando:
```sh
git push origin <exemplo>
```
![Alt Image](https://blog.openshift.com/wp-content/uploads/imported/Progress.png)

Importante efetuar o push para poder atualizar o repositório remoto com as alterações corretas e recentes.

###ENVIANDO ALTERAÇÕES PARA REPOSITÓRIO REMOTO.
Para enviar estas alterações que estão no HEAD da sua cópia de trabalho local ao seu repositório remoto, faça:
- Abra o Cmder.
- Vá até seu repositório local.
- Digite o comando de push:
```sh
git push origin master
```

Altere "master" para qualquer branch desejado, enviando suas alterações para ele. 

Agora você é capaz de enviar suas alterações para o servidor remoto selecionado.

**OBS:** É sempre bom efetuar um comando [PULL](https://github.com/lpgoncalves/PIC/wiki/PULL,-MERGE-&-CONFLITOS) antes de efetuar um "PUSH", para atualizar o repositório local com a última versão do repositório remoto, assim evitando conflitos de versão.
No caso de você ter feito algo errado, você pode sobrescrever as alterações locais.

**CHECKOUT**:
- Abra o Cmder.
- Vá até seu repositório local.
- Checkout:
```sh
git checkout -- <arquivo>
```
Isto substitui as alterações na sua árvore de trabalho com o conteúdo mais recente no HEAD. Alterações já adicionadas ao index, bem como novos arquivos serão mantidos.


**HARD RESET**:

Se ao invés disso você deseja remover todas as alterações e commits locais, recupere o histórico mais recente do servidor e aponte para seu branch master local desta forma:
- Abra o Cmder.
- Vá até seu repositório local.
- Checkout:
```sh
git fetch origin
```
```sh
git reset --hard origin/master
```
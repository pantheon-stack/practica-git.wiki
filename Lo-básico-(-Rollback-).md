# Algunas palabras
Lo más importante para usar Git, es perder el miedo a modificar cosas, pero esto va de la mano con saber qué hacer cuando se comete un error. Para esto, generalmente, basta con volver a una etapa previa, o deshacer un _commit_ para "re-hacerlo".

# Revertir un cambio
## Revertir un cambio en una rama local previo a realizar un _commit_ (Stage)
git restore
## Revertir un cambio en una rama local una vez realizado un _commit_
```
git reset --soft HEAD^1 = git reset --soft HEAD~1

git reset --soft HEAD~2
```
## Revertir un cambio en la rama remota
git revert HEAD~3
git revert master~5..master~2

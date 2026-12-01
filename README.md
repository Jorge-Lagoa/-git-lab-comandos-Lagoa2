# -git-lab-comandos-Lagoa2
```bash
mkdir git-lab-comandos-Lagoa
cd git-lab-comandos-Lagoa
git init
git config user.name "Jorge Lagoa"
git config user.email "jorge@ejemplo.com"

echo "# Proyecto Git Lab" > notas.txt
git add notas.txt
git commit -m "Primer commit: archivo inicial"

echo "Segunda línea de prueba" >> notas.txt
git status
git diff
git add notas.txt
git commit -m "Añadida segunda línea a notas.txt"
git log --oneline

git switch -c feature/nueva-funcion
echo "Código de la nueva función" > funcion.txt
git add funcion.txt
git commit -m "Implementada nueva función"


git switch main


echo "Versión desde main" > conflicto.txt
git add conflicto.txt
git commit -m "Cambio en main"


git switch -c rama-conflicto
echo "Versión desde rama-conflicto" > conflicto.txt
git add conflicto.txt
git commit -m "Cambio en rama-conflicto"


git switch main

git merge rama-conflicto


echo "Versión final combinada" > conflicto.txt
git add conflicto.txt
git commit -m "Resuelto conflicto de merge en conflicto.txt"

git rebase echo "Trabajo a medias..." >> notas.txt
git stash save "Cambios temporales en notas"


git switch feature/nueva-funcion
git switch main

git stash pop-i HEAD~3

git switch -c rama-desechable
echo "Error 1" > test.txt && git add . && git commit -m "Commit erróneo 1"
echo "Error 2" >> test.txt && git add . && git commit -m "Commit erróneo 2"

# Revert: anula el último commit creando uno nuevo inverso
git revert HEAD --no-edit

# Reset --hard: elimina por completo el último commit y sus cambios del historial
git reset --hard HEAD~1

git reflog

git reset --hard a1b2c3d
git switch main

git remote add origin [https://github.com/Jorge-Lagoa/-git-lab-comandos-Lagoa2.git](https://github.com/Jorge-Lagoa/-git-lab-comandos-Lagoa2.git)
git branch -M main
git push -u origin main


git pull --rebase origin main

git cherry-pick 9f8e7d6

# Bisect: búsqueda binaria para detectar qué commit introdujo un fallo
git bisect start
git bisect bad                
git bisect good HEAD~4       

git bisect reset

touch archivo_basura.tmp
git clean -n     
git clean -fd

git tag -a v1.0.0 -m "Versión estable 1.0.0 del laboratorio"
git show v1.0.0
git push origin v1.0.0

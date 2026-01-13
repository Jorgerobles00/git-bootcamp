# Clase 05 - git

## Para crear un repositorio de GIT

```sh
git init
```

## Ver en estado estan los archivos y en que area

```sh
git status
```
## Areas del repositorio de GIT

3 Areas

* Working Directory (WD): Directorio de trabajo donde se van a agregando o quitando los archivos durante el desarrollo
* Staging Area (SA): (Area de control de cambios. Area temporal/intermedia)
* Local Repo (LR): (Una caja donde voy a ir teniendo todas las fotos que vaya sacando)

## El estado de los archivos

* Untracked: (Archivos que estan en el WD pero GIT no les esta dando seguimiento)
* unmodified: (archivos que GIT esta siguiendo con respecto al WD, no fueron modificados)
* modified: Archivos que se encuentran en el repositorio (estan siendo seguidos por GIT) pero difieren con lo que se encuentra actualmente en el WD
* staged: Archivos que estan en el area temporal/intermedia

# Agrego al area de confirmacion el archivo/archivos

```sh
git add <nombre-archivo> 
git add <nombre-archivo> <nombre-archivo> <nombre-archivo> 
git add . #Agrega todos los archivos.
```

# Persistimos los cambios agregados al area de confirmacion en un commit

```sh
git commit -m "mensaje descriptivo de lo que tiene el commit"
```

# Corregir el mensaje del commit

```sh
git commit --amend -m "el mensaje corregido"
```
# Como ver el timeline de commits
```sh
git log # version larga
git log --oneline #version corta
```
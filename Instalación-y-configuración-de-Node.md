Lo que normalmente se haría para instalar Node JS sería visitar su [página oficial](https://nodejs.org/), seleccionar el sistema operativo y proceder a instalar, esto funcionaría siempre y cuando fueramos a utilizar una sola versión de Node JS para todos los proyectos, pero puede existir la posibilidad de tener diferentes proyectos que necesiten diferentes versiones de Node JS, por lo cual se recomienda instalar un administrador de versiones de Node JS.

## Instalar y administrar diferentes versiones de Node

nvm (Node Version Manager) es una utilidad que nos permite instalar diferentes versiones de Node en la misma máquina, brindando así la facilidad de intercambiar entre diferentes versiones para trabajar con la versión que cada proyecto necesite y a su vez tener instalados diferentes versiones de paquetes asociados a cada versión de Node. Existen diferentes formas de instalar nvm, mas información en la página oficial del proyecto de [nvm](https://github.com/creationix/nvm).  

### Requerimientos en Mac OS

#### Homebrew
La manera más fácil de instalar nvm en Mac OS es a través de la utilidad Homebrew mediante el siguiente comando:

Abrir la Terminal y pegar el siguiente comando:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Durante el proceso de instalación si es necesario el sistema preguntará por la contraseña para establecer los permisos necesarios para la instalación.

Una vez termine la instalación podemos comprobarla con el siguiente comando:
```
brew -v
```

#### nvm
Procedemos a instalar nvm con el siguiente comando
```
brew install nvm
```

Una vez termine la instalación podemos comprobarla con el siguiente comando:
```
nvm -v
```

### Instalar Node JS

Una vez instalado nvm ejecutamos el siguiente comando:
```
nvm install stable
```

*stable* significa la versión estable de Node JS

### Using npm

### Manage dependencies with package.json 

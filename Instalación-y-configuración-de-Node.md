El procedimiento normal para instalar _Node JS_ es visitar su [página oficial](https://nodejs.org/), seleccionar el sistema operativo y seguir las instrucciones de instalación, esto funcionaría siempre y cuando fueramos a utilizar una sola versión de _Node JS_ para todos los proyectos, pero lo mas probable es no sea el caso, por lo cual se recomienda instalar un administrador de versiones de _Node JS_.

> No es necesario desinstalar la versión de _Node JS_ instalada en el sistema para utilizar el administrador de versiones.
> Los comandos pueden ejecutarse en cualquier directorio ya que las utilidades se instalarán en el sistema

## Instalar administrador de versiones de _Node JS_

_nvm_ (Node Version Manager) es una utilidad que nos permite instalar diferentes versiones de _Node JS_ en el sistema, brindando así la facilidad de intercambiar entre diferentes versiones para trabajar con la versión que cada proyecto necesite y a su vez tener instalados diferentes versiones de paquetes asociados a cada versión de _Node JS_. Existen diferentes formas de instalar _nvm_, mas información en la página oficial del proyecto de [nvm](https://github.com/creationix/nvm).  

### Mac OS y Homebrew
Una manera sencilla de instalar _nvm_ en Mac OS es a través de la utilidad Homebrew.

Abrir la terminal y pegar el siguiente comando:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

> Durante el proceso de instalación si es necesario el sistema preguntará por la contraseña para establecer los permisos necesarios para la instalación.

Terminada la instalación podemos comprobar la versión instalada:
```
brew -v
```

Mas información sobre el proceso y problemas asociados a la instalación:
* [Homebrew](http://brew.sh/)

### nvm
Una vez instalado _brew_ procedemos a instalar _nvm_:
```
brew install nvm
```

Terminada la instalación podemos comprobar la versión instalada:
```
nvm -v
```

> Lo más probable es que nvm requiera realizar una configuración adicional, seguir las recomendaciones indicadas una vez finaliza la instalación

> Adicionalmente se recomienda reiniciar la Terminal

Mas información sobre el proceso  y problemas asociados a la instalación:
* [nvm](https://github.com/creationix/nvm).

## Instalar versión estable, anterior y por defecto de _Node JS_

Una vez instalado _nvm_ ejecutamos el siguiente comando para instalar la versión estable de _Node JS_:
```
nvm install stable
```

Terminada la instalación verificamos la versión instalada o la versión que se encuentra activa en el sistema:
```
node -v
```

En la página de [Node LTS](https://github.com/nodejs/LTS) se puede verificar cual es la versión *estable* al igual que la duración de soporte y hasta cuando se actualizará por cuestiones de mantenimiento.

A continuación se instalará la versión 6 (anterior):
```
nvm install 6
```

Terminada la instalación verificamos la versión instalada:
```
node -v
```

Para listar todas las versiones instaladas localmente:
```
nvm ls
```

> El símbolo de -> indica que versión está seleccionada actualmente en el sistema

Para listar todas las versiones que se pueden instalar en el sistema:
```
nvm ls-remote
```

Una vez instalada diferentes versiones mediante _nvm_, se puede intercambiar de versión con el siguiente comando:
```
nvm use stable
```

El parámetro después del comando use es la versión que se desea seleccionar

> Se puede utilizar como argumento el número de la versión como acceso directo, por ejemplo ```nvm use 7```

> Es posible seleccionar la versión instalada en el sistema con ```nvm use system```

Para seleccionar una versión como predeterminada cada vez que se inicie la terminal, por ejemplo la versión 6:
```
nvm use 6
```

Inclusive es posible definir una versión de _Node JS_ para cada proyecto, creando en la raíz del directorio un archivo llamado ```.nvmrc``` y su contenido es el número de la versión de _Node JS_ que se desea utilizar, así mediante la terminal se ingrese al directorio _nvm_ automáticamente seleccionará la versión requerida para el proyecto.

***
Siguiente: [Instalación y administrador de paquetes con npm](Instalación-y-administrador-de-paquetes-con-npm)

Inicio: [Tabla de contenido](Home)
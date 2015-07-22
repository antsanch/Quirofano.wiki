**Para correr el proyecto**

1. Clonar el repositorio  
`git clone https://github.com/antsanch/Quirofano`

2. Navegar hasta la carpeta    
`cd Quirofano`

3. Cambiar de rama (elegir dependiendo de en cual se desea trabajar)  
`git checkout remotes/origin/metronic-3.1.2` 

4. Navegar hasta los archivos de configuración  
`cd config`

5. Utilizar ajustes por default (se pueden modificar los archivos)   
`cp databases.yml.base databases.yml && cp propel.ini.base propel.ini`

6. Regresar un nivel  
`cd ..`

7. Satisfacer dependencias  
`git submodule update --init --recursive`

8. Generar el código para las bases de datos basándose en el esquema  
`php symfony propel:build-all`

9. Crear usuario  
`php symfony guard:create-user nombre contraseña`

**Tips**

1. Si hay problemas con que fronend_dev.php no puede abrir el archivo para hacer logs entonces hay que darle un `chmod 777` a la carpeta log.

2. Hay veces que limpiar la cache con `php symfony cc` soluciona el error 500.

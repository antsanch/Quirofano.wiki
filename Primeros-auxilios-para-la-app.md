**Tips**

1. Si hay problemas con que fronend_dev.php no puede abrir el archivo para hacer logs entonces hay que darle un `chmod 777` a la carpeta `log`.  

2. Hay veces que limpiar la cache con `php symfony cc` soluciona el error 500.  

3. Para que los reportes puedan ser generados, necesitamos tener la librería tcpdf en `lib/vendor`.  

4. Una de las dependencias de tcpdf es la extensión `gd.so`. Es necesaria para generar los reportes con imágenes.

5. Los componentes de Metronic pueden causar dolor de cabeza.  


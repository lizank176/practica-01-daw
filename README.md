# practica-01-daw
# Instalación de Apache, PHP y MySQL (LAMP)
1. Instalamos todas las actualizaciones de paquetes disponibles en el sistema:
 `sudo apt update && sudo apt -y upgrade
sudo reboot`
## Apache HTTP Server
2. Instalamos el servidor web Apache2 : `apt install -y apache2` 

    Habilitamos y arrancamos inmediatamente: `systemctl enable --now apache2`

    Verifica su estado para confirmar que está activo: `systemctl status apache2`

    Comprobamos:
    ![apache](/imagenes/apache.png)
## PHP (módulo para Apache)
3. Instalamos php: `apt install php libapache2-mod-php php-mysql -y`

Copiamos el archivo de configuracion de apache
cp ../conf/000-default.conf /etc/apache2/sites-available

Reiniciamos apache
systemctl restart apache2

cp ../php/index.php /var/www/html


Comprobamos: 
![alt text](/imagenes/php.png)

##  MySQL Server
4. Instalamos mysql server: `sudo apt install -y mysql-server
mysql --version`
## Instalación de phpMyAdmin

5. Instalamos phpMyAdmin, habilitamos su configuración dentro del servidor web Apache y recargamos Apache para que la interfaz de administración de bases de datos esté lista para ser utilizada:  
    `sudo apt install -y phpmyadmin
sudo a2enconf phpmyadmin
sudo systemctl reload apache2`

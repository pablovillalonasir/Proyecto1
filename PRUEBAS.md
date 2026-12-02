# Informe de pruebas

Todas las órdenes se ejecutan desde el directorio `ansible/` de mi equipo, con el escenario ya levantado y el playbook aplicado. El nombre `www.pablo.org` resuelve a la IP NAT de `lb` (la misma entrada de `/etc/hosts` que se usa para probar la aplicación).

## Modificación 1: dos servidores web con HAProxy y backends en red interna

Qué demuestra: las peticiones llegan a `lb` y se reparten entre `web1` y `web2`, y la aplicación sigue funcionando aunque se caiga una de ellas.

### 1.1. HAProxy reparte entre las dos webs

* Dónde: en mi equipo
* Orden:

  ```
  for i in 1 2 3 4; do curl -sI http://www.pablo.org | grep -i x-servidor; done
  ```

* Resultado esperado: cuatro líneas que alternan entre `x-servidor: web1` y `x-servidor: web2` (dos de cada una). HAProxy escribe los nombres de las cabeceras en minúsculas.

### 1.2. Si se cae una web, la aplicación sigue

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web2 -b -a "systemctl stop apache2"
  for i in 1 2 3 4; do curl -sI http://www.pablo.org | grep -iE "^HTTP|x-servidor"; done
  ansible web2 -b -a "systemctl start apache2"
  ```

* Resultado esperado: las cuatro respuestas son `HTTP/1.1 200 OK` con `x-servidor: web1`; ninguna es un `502` ni un `503`. La última orden vuelve a arrancar Apache en `web2` y termina con `CHANGED`.

## Modificación 2: servidor NAS con NFS para los ficheros de la aplicación

Qué demuestra: las dos webs montan el mismo directorio exportado por `nas`, de modo que un fichero creado en una es servido también por la otra.

### 2.1. El directorio de la aplicación está montado por NFS desde el NAS

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible servidores_web -b -a "findmnt -n -o SOURCE /var/www/pablo"
  ```

* Resultado esperado: tanto para `web1` como para `web2` aparece `10.0.77.21:/srv/nfs/app`.

### 2.2. Un fichero creado en una web lo sirve también la otra

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web1 -b -m shell -a "echo prueba-nfs > /var/www/pablo/prueba_nfs.txt"
  ansible servidores_web -a "curl -s http://localhost/prueba_nfs.txt"
  ansible web1 -b -a "rm /var/www/pablo/prueba_nfs.txt"
  ```

* Resultado esperado: el fichero se crea solo en `web1`, pero la segunda orden imprime `prueba-nfs` tanto en la salida de `web1` como en la de `web2`. La tercera orden borra el fichero de prueba.

## Modificación 3: copias de seguridad de la base de datos en el NAS

Qué demuestra: la copia de la base de datos se genera y se guarda en otra máquina (`nas`), y sirve para recuperar datos borrados.

### 3.1. La copia automática existe y se guarda en el NAS

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible bd -b -a "systemctl is-enabled backup-db.timer"
  ansible bd -b -a "systemctl start backup-db.service"
  ansible nas -b -m shell -a "ls -t /srv/nfs/backups | head -n 1"
  ```

* Resultado esperado: la primera orden imprime `enabled` (el temporizador diario está activo); la segunda lanza la copia a mano y termina con `CHANGED` sin errores; la tercera imprime el nombre de un fichero `db_base_AAAA-MM-DD_HHMMSS.sql.gz` con la fecha de hoy y la hora actual, ya en `nas`.

### 3.2. La copia sirve para restaurar datos borrados

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible bd -b -m shell -a "mariadb db_base -e \"INSERT INTO messages (name, message, created_at) VALUES ('prueba', 'mensaje-de-prueba', NOW());\""
  ansible bd -b -a "systemctl start backup-db.service"
  ansible bd -b -m shell -a "mariadb db_base -e \"DELETE FROM messages WHERE name='prueba'; SELECT COUNT(*) FROM messages WHERE name='prueba';\""
  ansible bd -b -a "/usr/local/sbin/restore-db.sh"
  ansible bd -b -m shell -a "mariadb db_base -e \"SELECT name, message FROM messages WHERE name='prueba';\""
  ```

* Resultado esperado: la tercera orden (tras borrar el registro) muestra `COUNT(*)` con valor `0`; la cuarta imprime `Restaurando /var/backups/mariadb/db_base_...sql.gz en la base de datos db_base` y `Restauración terminada`; la quinta devuelve una fila con `prueba` y `mensaje-de-prueba`, es decir, el registro borrado ha vuelto desde la copia.

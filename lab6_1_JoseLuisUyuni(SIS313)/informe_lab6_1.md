# Informe de Laboratorio 6.1: Automatización de Tareas Administrativas con Bash

**Universidad San Francisco Xavier de Chuquisaca**  
**Asignatura:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)  
**Docente:** Ing. Marcelo Quispe Ortega  
**Semestre:** 1/2026  
**Estudiante(s):** [Apellidos y Nombres]  
**Fecha:** [Fecha de entrega]

---

## Índice

1. [Introducción](#introducción)
2. [Entorno de Trabajo](#entorno-de-trabajo)
3. [Práctica Individual](#práctica-individual)
   - [Ejercicio 1 – Configuración de Red Estática](#ejercicio-1--configuración-de-red-estática)
   - [Ejercicio 2 – Script de Bienvenida y Log](#ejercicio-2--script-de-bienvenida-y-log)
   - [Ejercicio 3 – Verificación de Archivos y Directorios](#ejercicio-3--verificación-de-archivos-y-directorios)
   - [Ejercicio 4 – Procesamiento de Puertos con Pipes](#ejercicio-4--procesamiento-de-puertos-con-pipes)
   - [Ejercicio 5 – Análisis de Logs con Bucles](#ejercicio-5--análisis-de-logs-con-bucles)
   - [Ejercicio 6 – Gestión Masiva de Usuarios desde CSV](#ejercicio-6--gestión-masiva-de-usuarios-desde-csv)
   - [Ejercicio 7 – Despliegue Desatendido de Nginx](#ejercicio-7--despliegue-desatendido-de-nginx)
   - [Ejercicio 8 – Limpieza Automatizada de Logs](#ejercicio-8--limpieza-automatizada-de-logs)
   - [Ejercicio 9 – Rollback de Usuarios](#ejercicio-9--rollback-de-usuarios)
   - [Ejercicio 10 – Health Check de Servicios y Disco](#ejercicio-10--health-check-de-servicios-y-disco)
   - [Ejercicio 11 – Menú Interactivo de Administración](#ejercicio-11--menú-interactivo-de-administración)
4. [Práctica Grupal](#práctica-grupal)
   - [Deploy Cruzado](#deploy-cruzado)
   - [Health Check Remoto](#health-check-remoto)
   - [Script de Inventario](#script-de-inventario)
5. [Análisis y Conclusiones](#análisis-y-conclusiones)

---

## Introducción

Este informe documenta el desarrollo completo del Laboratorio 6.1 de la asignatura SIS313, cuyo objetivo es adquirir habilidades prácticas en automatización de tareas administrativas mediante Bash scripting sobre servidores Ubuntu Server 24.04 LTS.

A lo largo del laboratorio se implementaron scripts para gestión de usuarios, monitoreo de servicios, análisis de logs, despliegue automatizado de software y construcción de interfaces CLI. Además, se realizó una práctica colaborativa de administración remota entre pares.

---

## Entorno de Trabajo

### Arquitectura de Red

El entorno se configura con **2 Máquinas Virtuales** en VirtualBox sobre el segmento `192.168.40.0/29`:

| VM | Hostname | Rol | IP Interna |
|---|---|---|---|
| `Lab6.1-Admin` | `admin` | Servidor de Administración | `192.168.40.2` |
| `Lab6.1-Target` | `target` | Servidor Objetivo | `192.168.40.3` |

- La VM Admin dispone de dos adaptadores: **NAT** (acceso a Internet) y **Red Interna**.
![alt text](image.png)
![alt text](image-1.png)
- La VM Target usa únicamente **Red Interna**, con la VM Admin como gateway.
- Se configuró **Port Forwarding** en el Adaptador NAT de Admin: puerto host `2222` → puerto invitado `22` (SSH).

### Preparación de Directorios

```bash
sudo mkdir -p /opt/admin_scripts
sudo mkdir -p /var/backups/data_center
sudo chmod 755 /opt/admin_scripts
```

![alt text](image-2.png)
> 📸 **[Captura 01]** *Directorios creados correctamente en `/opt/admin_scripts`.*

---

## Práctica Individual

### Ejercicio 1 – Configuración de Red Estática

#### Comandos utilizados

**VM Admin** (`/etc/netplan/50-cloud-init.yaml`):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.40.2/29
      nameservers:
        addresses:
          - 8.8.8.8
```
![alt text](image-4.png)
![alt text](image-3.png)

**VM Target** (`/etc/netplan/50-cloud-init.yaml`):

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.40.3/29
      nameservers:
        addresses:
          - 192.168.40.2
      routes:
        - to: default
          via: 192.168.40.2
```
![alt text](image-6.png)
![alt text](image-5.png)
**Aplicar configuración y habilitar reenvío de paquetes:**

```bash
sudo netplan apply
sudo nano /etc/sysctl.conf          # net.ipv4.ip_forward=1
sudo sysctl -p
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
sudo apt install iptables-persistent
sudo netfilter-persistent save
```
![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-7.png)
**Configurar acceso SSH por clave:**

```bash
ssh-keygen -t ed25519 -C "admin@lab61" -f ~/.ssh/id_lab61
ssh-copy-id -i ~/.ssh/id_lab61.pub jmgl2@192.168.40.3
ssh -i ~/.ssh/id_lab61 jmgl2@192.168.40.3
```
![alt text](image-10.png)
![alt text](image-11.png)

#### Análisis

La configuración de red estática garantiza que los servidores mantengan IPs fijas, condición necesaria para la automatización remota. El reenvío de paquetes convierte a la VM Admin en un router/gateway para la VM Target. La autenticación SSH por par de claves elimina la necesidad de contraseña en operaciones automatizadas, lo cual es fundamental para los scripts de administración remota.

> 📸 **[Captura 02]** *Salida de `ip a` en ambas VMs mostrando las IPs asignadas.*  
> 📸 **[Captura 03]** *Conexión SSH exitosa sin contraseña desde Admin a Target.*

---

### Ejercicio 2 – Script de Bienvenida y Log

#### Código: `01_intro.sh`

```bash
#!/bin/bash
# Script de bienvenida y registro de acceso

LOG_FILE="/tmp/admin_access.log"
NOMBRE=$1
ROL=$2

echo "========================================="
echo "¡Bienvenido, $NOMBRE! Su rol es $ROL."
echo "========================================="

echo "$(date '+%Y-%m-%d %H:%M:%S') - Usuario del sistema: $USER. Nombre: $NOMBRE, Rol: $ROL." >> $LOG_FILE

echo "Último registro añadido a $LOG_FILE:"
tail -n 1 $LOG_FILE
```
![alt text](image-12.png)
#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/01_intro.sh
/opt/admin_scripts/01_intro.sh "Juan Perez" "Administrador"
/opt/admin_scripts/01_intro.sh "Ana Lopez" "Soporte"
cat /tmp/admin_access.log
```
![alt text](image-13.png)
#### Análisis

Este script introduce los conceptos de argumentos posicionales (`$1`, `$2`), variables de entorno del sistema (`$USER`), y redireccionamiento en modo append (`>>`). El uso de `>>` es clave para construir logs acumulativos sin sobrescribir registros anteriores.

> 📸 **[Captura 04]** *Ejecución del script con diferentes argumentos y contenido del log resultante.*

---

### Ejercicio 3 – Verificación de Archivos y Directorios

#### Código: `02_check.sh`

```bash
#!/bin/bash
# Verificación rápida de archivos y directorios críticos

LOG_FILE="/tmp/admin_access.log"
DIR_WEB="/var/www/html"

if [ -f "$LOG_FILE" ]; then
    echo "[OK] El archivo de log $LOG_FILE existe."
else
    echo "[ALERTA] El archivo de log NO fue encontrado."
fi

if [ -d "$DIR_WEB" ]; then
    echo "[OK] El directorio web $DIR_WEB existe."
else
    echo "[ERROR] El directorio web $DIR_WEB no existe. Creándolo..."
    sudo mkdir -p "$DIR_WEB"
    echo "[OK] Directorio creado."
fi

USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//g')
if [ "$USAGE" -gt 85 ]; then
    echo "[CRITICO] Uso de disco: $USAGE%. Limpieza requerida."
else
    echo "[OK] Uso de disco: $USAGE%."
fi
```

![alt text](image-14.png)
#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/02_check.sh
/opt/admin_scripts/02_check.sh
```
![alt text](image-15.png)
#### Análisis

El uso de operadores `-f` (archivo) y `-d` (directorio) en expresiones condicionales permite verificar la existencia de recursos del sistema de forma programática. La extracción del uso de disco con `awk` y `sed` demuestra el potencial del procesamiento de texto en Bash para monitoreo del sistema.

> 📸 **[Captura 05]** *Salida del script mostrando estado del log, directorio web y uso de disco.*

---

### Ejercicio 4 – Procesamiento de Puertos con Pipes

#### Código: `03_pipes.sh`

```bash
#!/bin/bash
# Top 5 puertos TCP en escucha

echo "Top 5 puertos TCP más utilizados:"
sudo ss -tuln | grep 'tcp ' | awk '{print $5}' | cut -d':' -f2 | sort | uniq -c | sort -nr | head -n 5
```
![alt text](image-16.png)
#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/03_pipes.sh
/opt/admin_scripts/03_pipes.sh
```
![alt text](image-17.png)
#### Análisis

Este ejercicio demuestra el poder de los **pipes** (`|`) para encadenar herramientas Unix. Cada comando procesa la salida del anterior: `ss` lista sockets, `grep` filtra TCP, `awk` extrae la columna de dirección/puerto, `cut` aísla el número de puerto, y `sort | uniq -c | sort -nr | head` produce un ranking de los más frecuentes.

> 📸 **[Captura 06]** *Listado de los 5 puertos TCP más utilizados en el sistema.*

---

### Ejercicio 5 – Análisis de Logs con Bucles

#### Código: `04_summarize_logs.sh`

```bash
#!/bin/bash
# Análisis de logs de Nginx con bucles

LOG_DIR="/var/log/nginx/"
ACCESS_LOG="/var/log/nginx/access.log"
STATUS_COUNT=0

echo "--- 1. Conteo de archivos log (bucle FOR) ---"
for LOG_FILE in $LOG_DIR*.log; do
    if [ -f "$LOG_FILE" ]; then
        LINE_COUNT=$(wc -l < "$LOG_FILE")
        echo "  [FOR] $(basename $LOG_FILE): $LINE_COUNT líneas"
    fi
done

echo -e "\n--- 2. Análisis de peticiones 200 (bucle WHILE) ---"
if [ -f "$ACCESS_LOG" ]; then
    while read LINE; do
        if echo "$LINE" | grep -q " 200 "; then
            STATUS_COUNT=$((STATUS_COUNT + 1))
        fi
    done < "$ACCESS_LOG"
    echo "  [WHILE] Total peticiones HTTP 200: $STATUS_COUNT"
else
    echo "  [ERROR] $ACCESS_LOG no encontrado"
fi
```

![alt text](image-18.png)
#### Comandos utilizados


```bash
sudo chmod +x /opt/admin_scripts/04_summarize_logs.sh
sudo /opt/admin_scripts/04_summarize_logs.sh
```
![alt text](image-19.png)
#### Análisis

Se combinan dos tipos de bucle: `for` para iterar sobre un conjunto de archivos por patrón glob, y `while read` para procesar línea a línea sin cargar todo el archivo en memoria, lo que es eficiente para logs de gran tamaño. La aritmética en Bash se realiza con la sintaxis `$(( expresión ))`.

> 📸 **[Captura 07]** *Salida del análisis de logs mostrando conteo por archivo y peticiones HTTP 200.*

---

### Ejercicio 6 – Gestión Masiva de Usuarios desde CSV

#### Archivo `usuarios.csv`

```bash
sudo bash -c 'echo "ana_sistemas,sistemas" > /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "luis_soporte,soporte" >> /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "eva_sistemas,sistemas" >> /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "carlos_redes,redes" >> /opt/admin_scripts/usuarios.csv'
```

#### Código: `05_user_manager.sh`

```bash
#!/bin/bash
# Gestión masiva de usuarios y grupos desde CSV

CSV_FILE="/opt/admin_scripts/usuarios.csv"

if [ ! -f "$CSV_FILE" ]; then
    echo "[ERROR] Archivo $CSV_FILE no encontrado."
    exit 1
fi

cat "$CSV_FILE" | while IFS=',' read -r USERNAME GROUPNAME; do
    GROUPNAME=$(echo "$GROUPNAME" | tr -d '[:space:]')
    USERNAME=$(echo "$USERNAME" | tr -d '[:space:]')

    if ! grep -q "^$GROUPNAME:" /etc/group; then
        sudo groupadd "$GROUPNAME"
        echo "[OK] Grupo '$GROUPNAME' creado."
    fi

    if ! id "$USERNAME" &>/dev/null; then
        sudo useradd -m -g "$GROUPNAME" -s /bin/bash "$USERNAME"
        echo "[OK] Usuario '$USERNAME' creado (grupo: $GROUPNAME)."
    else
        echo "[INFO] Usuario '$USERNAME' ya existe."
    fi
done
```

![alt text](image-20.png)

#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/05_user_manager.sh
sudo /opt/admin_scripts/05_user_manager.sh

# Verificación
grep -E "sistemas|soporte|redes" /etc/group
id ana_sistemas
id luis_soporte

```

![alt text](image-21.png)

```bash
# Replicar en VM Target vía SSH
scp -i ~/.ssh/id_lab61 /opt/admin_scripts/usuarios.csv \
    /opt/admin_scripts/05_user_manager.sh usuario@192.168.40.3:/tmp/
ssh -t -i ~/.ssh/id_lab61 usuario@192.168.40.3 "sudo bash /tmp/05_user_manager.sh"
```
![alt text](image-22.png)
![alt text](image-23.png)
#### Análisis

La gestión masiva de usuarios desde un CSV automatiza una tarea que manualmente requeriría ejecutar decenas de comandos. El uso de `IFS=','` como separador interno de campos permite parsear CSV directamente en Bash. La verificación previa con `id` e `grep` sobre `/etc/group` evita errores por usuarios o grupos duplicados.

> 📸 **[Captura 08]** *Creación de usuarios y grupos desde el CSV en VM Admin.*  
> 📸 **[Captura 09]** *Ejecución remota del script en VM Target y verificación con `id`.*

---

### Ejercicio 7 – Despliegue Desatendido de Nginx

#### Código: `deploy_nginx.sh`

```bash
#!/bin/bash
# Despliegue desatendido de Nginx y configuración base

echo "[INFO] Iniciando despliegue de Nginx..."

sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx

if systemctl is-active --quiet nginx; then
    echo "[OK] Nginx instalado y activo."
else
    echo "[ERROR] Nginx no pudo iniciarse."
    exit 1
fi

sudo bash -c 'echo "<h1>Servidor desplegado automaticamente</h1>" > /var/www/html/index.html'
sudo bash -c 'echo "<p>Fecha de despliegue: '"$(date)'"</p>" >> /var/www/html/index.html'

echo "[OK] Despliegue completado."
```

![alt text](image-24.png)

#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/deploy_nginx.sh
scp -i ~/.ssh/id_lab61 /opt/admin_scripts/deploy_nginx.sh usuario@192.168.40.3:/tmp/
ssh -t -i ~/.ssh/id_lab61 usuario@192.168.40.3 "sudo bash /tmp/deploy_nginx.sh"

# Verificación desde VM Admin
curl http://192.168.40.3
```
![alt text](image-25.png)
![alt text](image-27.png)
![alt text](image-26.png)
#### Análisis

El patrón `apt install -y` con verificación posterior mediante `systemctl is-active --quiet` es una práctica estándar en scripts de despliegue: instalar y validar. La opción `--now` en `systemctl enable` combina habilitación e inicio inmediato en un solo comando. El uso de `scp` + `ssh` demuestra administración remota desatendida.

> 📸 **[Captura 10]** *Despliegue de Nginx en VM Target y respuesta de `curl` desde VM Admin.*

---

### Ejercicio 8 – Limpieza Automatizada de Logs

#### Código: `log_cleanup.sh`

```bash
#!/bin/bash
# Limpieza automatizada de logs antiguos del sistema

DIAS=30
LOG_DIRS="/var/log /var/log/nginx /var/log/apache2"
REPORTE="/tmp/cleanup_report.log"

echo "[INFO] Iniciando limpieza de logs mayores a $DIAS dias..." | sudo tee "$REPORTE"

for DIR in $LOG_DIRS; do
    if [ -d "$DIR" ]; then
        COUNT=$(find "$DIR" -type f -name "*.log*" -mtime +$DIAS | wc -l)
        if [ "$COUNT" -gt 0 ]; then
            find "$DIR" -type f -name "*.log*" -mtime +$DIAS -delete
            echo "[OK] $DIR: $COUNT logs eliminados." | sudo tee -a "$REPORTE"
        else
            echo "[INFO] $DIR: No hay logs antiguos para eliminar." | sudo tee -a "$REPORTE"
        fi
    fi
done

echo "[INFO] Limpieza finalizada. Reporte: $REPORTE" | sudo tee -a "$REPORTE"
```
![alt text](image-28.png)
#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/log_cleanup.sh
sudo /opt/admin_scripts/log_cleanup.sh
cat /tmp/cleanup_report.log
```
![alt text](image-29.png)
#### Análisis

El comando `find` con `-mtime +30` localiza archivos con más de 30 días de antigüedad. La combinación de `find ... | wc -l` permite contar antes de eliminar, generando información útil para el reporte de auditoría. La opción `tee` permite escribir simultáneamente en pantalla y en el archivo de reporte.

> 📸 **[Captura 11]** *Reporte de limpieza mostrando logs procesados por directorio.*

---

### Ejercicio 9 – Rollback de Usuarios

#### Código: `user_cleanup.sh`

```bash
#!/bin/bash
# Rollback: eliminar usuarios y grupos creados desde el CSV

CSV_FILE="/opt/admin_scripts/usuarios.csv"

if [ ! -f "$CSV_FILE" ]; then
    echo "[ERROR] Archivo $CSV_FILE no encontrado."
    exit 1
fi

echo "⚠️  Este script eliminará los usuarios y grupos definidos en $CSV_FILE"
read -p "¿Continuar? (si/no): " CONFIRM

if [ "$CONFIRM" != "si" ]; then
    echo "Cancelado."
    exit 0
fi

cat "$CSV_FILE" | while IFS=',' read -r USERNAME GROUPNAME; do
    USERNAME=$(echo "$USERNAME" | tr -d '[:space:]')
    GROUPNAME=$(echo "$GROUPNAME" | tr -d '[:space:]')

    if id "$USERNAME" &>/dev/null; then
        sudo userdel -r "$USERNAME"
        echo "[OK] Usuario '$USERNAME' eliminado."
    else
        echo "[INFO] Usuario '$USERNAME' no existe."
    fi

    if grep -q "^$GROUPNAME:" /etc/group; then
        MEMBERS=$(grep "^$GROUPNAME:" /etc/group | cut -d':' -f4)
        if [ -z "$MEMBERS" ]; then
            sudo groupdel "$GROUPNAME"
            echo "[OK] Grupo '$GROUPNAME' eliminado."
        else
            echo "[INFO] Grupo '$GROUPNAME' tiene miembros, no se elimina."
        fi
    fi
done
```

![alt text](image-30.png)

#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/user_cleanup.sh
sudo /opt/admin_scripts/user_cleanup.sh

# Verificación
id ana_sistemas      # Debe indicar que no existe
grep "sistemas" /etc/group
```
![alt text](image-31.png)
#### Análisis

El script implementa una confirmación interactiva con `read -p` antes de ejecutar operaciones destructivas, lo que es una buena práctica de seguridad. La opción `-r` en `userdel` elimina también el directorio home del usuario. La verificación de miembros antes de `groupdel` evita errores si el grupo aún tiene usuarios asignados.

> 📸 **[Captura 12]** *Ejecución del rollback y verificación de que usuarios fueron eliminados.*

---

### Ejercicio 10 – Health Check de Servicios y Disco

#### Código: `06_check_system.sh`

```bash
#!/bin/bash
# Health check de servicios críticos y recursos

LOGFILE="/var/log/system_check.log"
sudo touch $LOGFILE

# 1. Verificar estado de Nginx
if ! systemctl is-active --quiet nginx; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') - ALERTA: Nginx inactivo. Reiniciando..." | sudo tee -a $LOGFILE > /dev/null
    sudo systemctl restart nginx
else
    echo "$(date '+%Y-%m-%d %H:%M:%S') - OK: Nginx activo." | sudo tee -a $LOGFILE > /dev/null
fi

# 2. Verificar uso de disco
USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//g')
THRESHOLD=85

if [ "$USAGE" -gt "$THRESHOLD" ]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') - CRITICO: Disco al $USAGE%." | sudo tee -a $LOGFILE > /dev/null
else
    echo "$(date '+%Y-%m-%d %H:%M:%S') - OK: Disco al $USAGE%." | sudo tee -a $LOGFILE > /dev/null
fi

# 3. Verificar memoria disponible
MEM_AVAILABLE=$(free | grep Mem | awk '{print $7}')
echo "$(date '+%Y-%m-%d %H:%M:%S') - INFO: Memoria disponible: ${MEM_AVAILABLE}KB." | sudo tee -a $LOGFILE > /dev/null

echo "----------------------------------------"
echo "Últimas entradas del log:"
sudo tail -n 5 $LOGFILE
```

![alt text](image-32.png)

#### Comandos utilizados

```bash
sudo chmod +x /opt/admin_scripts/06_check_system.sh
sudo /opt/admin_scripts/06_check_system.sh
```

![alt text](image-33.png)

#### Análisis

Este script implementa un sistema de monitoreo básico pero funcional. La negación `!` antes de `systemctl is-active` permite actuar directamente cuando el servicio está caído. El redireccionamiento `> /dev/null` suprime la salida estándar de `tee` hacia consola mientras sigue escribiendo en el log. Este script es candidato ideal para ser ejecutado periódicamente via cron.

> 📸 **[Captura 13]** *Salida del health check mostrando estado de Nginx, disco y memoria.*

---

### Ejercicio 11 – Menú Interactivo de Administración

#### Código: `07_admin_menu.sh`

```bash
#!/bin/bash
# Menú interactivo de administración

CHECK_SCRIPT="/opt/admin_scripts/06_check_system.sh"
USER_SCRIPT="/opt/admin_scripts/05_user_manager.sh"

while true; do
    clear
    echo "=========================================="
    echo "  M E N Ú   D E   A D M I N I S T R A C I Ó N"
    echo "=========================================="
    echo "1) Health Check (Servicios y Disco)"
    echo "2) Gestión Masiva de Usuarios (CSV)"
    echo "3) Ver Logs de Acceso"
    echo "4) Salir"
    echo "=========================================="
    read -p "Ingrese una opción [1-4]: " opcion

    case $opcion in
        1)
            echo "Ejecutando health check..."
            sudo bash "$CHECK_SCRIPT"
            read -p "Presione Enter para continuar..."
            ;;
        2)
            echo "Ejecutando gestión de usuarios..."
            sudo bash "$USER_SCRIPT"
            read -p "Presione Enter para continuar..."
            ;;
        3)
            echo "Mostrando últimos registros..."
            if [ -f /tmp/admin_access.log ]; then
                tail -n 10 /tmp/admin_access.log
            else
                echo "No hay registros aún."
            fi
            read -p "Presione Enter para continuar..."
            ;;
        4)
            echo "Saliendo del menú. ¡Hasta pronto!"
            break
            ;;
        *)
            echo "Opción inválida. Intente de nuevo."
            read -p "Presione Enter para continuar..."
            ;;
    esac
done
```

![alt text](image-34.png)
![alt text](image-35.png)
#### Comandos utilizados



```bash
# Crear usuario menu
sudo useradd -m -s /bin/bash menu
sudo passwd menu
sudo usermod -aG sudo menu
# Crear script
sudo chmod +x /opt/admin_scripts/07_admin_menu.sh

# Configurar ejecución automática
sudo nano /home/menu/.bashrc
# Agregar al final:
# if [ -f "/opt/admin_scripts/07_admin_menu.sh" ]; then
#     bash /opt/admin_scripts/07_admin_menu.sh
# fi

# Probar
su - menu
```
![alt text](image-36.png)
![alt text](image-37.png)
![alt text](image-38.png)
![alt text](image-39.png)
#### Análisis

El menú interactivo integra todos los scripts anteriores en una interfaz unificada. El patrón `while true` con `case` es la estructura estándar para menús en Bash. La integración con `.bashrc` del usuario `menu` demuestra cómo automatizar la presentación de la interfaz al iniciar sesión, simulando una CLI dedicada para operadores sin acceso root directo.

> 📸 **[Captura 14]** *Menú interactivo al iniciar sesión con usuario `menu`.*  
> 📸 **[Captura 15]** *Ejecución de la opción 1 (Health Check) desde el menú.*

---

## Práctica Grupal

### Roles del Grupo

| Integrante | Rol | VM | IP (Bridge) |
|---|---|---|---|
| [Integrante 1] | Administrador Principal | VM Admin | [IP asignada] |
| [Integrante 2] | Administrador Secundario | VM Target | [IP asignada] |

### Deploy Cruzado

El Integrante 1 creó el script `grupoX_deploy.sh` y lo compartió con el Integrante 2 via `scp`:

#### Código: `grupoX_deploy.sh`

```bash
#!/bin/bash
GRUPO=$1
INTEGRANTE1=$2
INTEGRANTE2=$3
DIR="/var/www/$GRUPO"

if [ -z "$GRUPO" ]; then
    echo "Uso: $0 <nombre_grupo> <integrante1> <integrante2>"
    exit 1
fi

sudo mkdir -p "$DIR"
sudo bash -c "echo '<h1>Grupo $GRUPO</h1><p>$INTEGRANTE1 y $INTEGRANTE2</p>' > $DIR/index.html"
echo "$(date): Deploy de $GRUPO completado." | sudo tee -a /tmp/deploy.log
```

#### Comandos utilizados

```bash
# Compartir script vía SCP
scp grupoX_deploy.sh usuario@[IP_COMPAÑERO]:/tmp/

# Ejecutar en VM del compañero
sudo bash /tmp/grupoX_deploy.sh "grupoX" "Nombre1" "Nombre2"

# Validar
ls -la /var/www/grupoX/
cat /var/www/grupoX/index.html
```

> 📸 **[Captura 16]** *Transferencia del script con `scp` y ejecución en la VM del compañero.*  
> 📸 **[Captura 17]** *Contenido del archivo `index.html` generado por el deploy.*

---

### Health Check Remoto

El Integrante 2 creó un script para verificar que el servidor web del Integrante 1 responde correctamente:

#### Código: `health_check_remote.sh`

```bash
#!/bin/bash
IP_COMPAÑERO="[IP_INTEGRANTE1]"
if curl -s -o /dev/null -w "%{http_code}" http://$IP_COMPAÑERO | grep -q "200"; then
    echo "[OK] Servidor web del compañero responde correctamente."
else
    echo "[ALERTA] Servidor web del compañero NO responde."
fi
```

#### Comandos utilizados

```bash
sudo chmod +x health_check_remote.sh
./health_check_remote.sh
```

#### Análisis

El flag `-s` de `curl` suprime la barra de progreso, `-o /dev/null` descarta el cuerpo de la respuesta, y `-w "%{http_code}"` imprime únicamente el código HTTP. Esta técnica es eficiente para verificaciones automatizadas donde solo importa el estado del servicio, no su contenido.

> 📸 **[Captura 18]** *Health check remoto mostrando respuesta exitosa del servidor del compañero.*

---

### Script de Inventario

Script combinado que audita ambas VMs del grupo:

#### Archivo `servers.txt`

```
192.168.40.2
192.168.40.3
[IP_COMPAÑERO]
```

#### Código: `inventory.sh`

```bash
#!/bin/bash
REPORT="/tmp/inventory_report.txt"
echo "=== Reporte de Inventario - $(date) ===" | tee "$REPORT"

while read IP; do
    echo "" | tee -a "$REPORT"
    echo "Servidor: $IP" | tee -a "$REPORT"

    ping -c 1 -W 2 "$IP" > /dev/null \
        && echo "  [OK] Ping" | tee -a "$REPORT" \
        || echo "  [FAIL] Ping" | tee -a "$REPORT"

    nc -z -w 2 "$IP" 22 \
        && echo "  [OK] SSH (puerto 22)" | tee -a "$REPORT" \
        || echo "  [FAIL] SSH (puerto 22)" | tee -a "$REPORT"

    ssh -i ~/.ssh/id_lab61 -o ConnectTimeout=3 -o BatchMode=yes usuario@"$IP" \
        "systemctl is-active nginx" 2>/dev/null \
        && echo "  [OK] Nginx activo" | tee -a "$REPORT" \
        || echo "  [INFO] Nginx inactivo o sin acceso SSH" | tee -a "$REPORT"

done < servers.txt

echo "" | tee -a "$REPORT"
echo "=== Reporte generado en $REPORT ===" | tee -a "$REPORT"
cat "$REPORT"
```

#### Comandos utilizados

```bash
sudo chmod +x inventory.sh
./inventory.sh
cat /tmp/inventory_report.txt
```

#### Análisis

El script de inventario combina tres herramientas de diagnóstico: `ping` para conectividad de red, `nc` (netcat) para verificación de puertos, y `ssh` para comprobación remota de servicios. La opción `-o BatchMode=yes` en SSH evita prompts interactivos, esencial para scripts no supervisados. El reporte dual (pantalla + archivo) facilita la auditoría posterior.

> 📸 **[Captura 19]** *Reporte de inventario mostrando estado de todas las VMs del grupo.*

---

## Análisis y Conclusiones

### Conceptos Clave Aplicados

| Concepto | Scripts que lo aplican |
|---|---|
| Variables y argumentos posicionales | `01_intro.sh`, `grupoX_deploy.sh` |
| Condicionales `if/elif/else` | `02_check.sh`, `06_check_system.sh` |
| Bucles `for` y `while` | `04_summarize_logs.sh`, `log_cleanup.sh`, `inventory.sh` |
| Pipes y filtros (`awk`, `sed`, `grep`, `cut`) | `03_pipes.sh`, `05_user_manager.sh` |
| Gestión de usuarios (`useradd`, `groupadd`) | `05_user_manager.sh`, `user_cleanup.sh` |
| Administración remota SSH/SCP | Ejercicios 6, 7 y práctica grupal |
| Menú interactivo (`case`, `read`) | `07_admin_menu.sh` |
| Logs y redireccionamiento | Todos los scripts |

### Conclusiones

1. **Automatización efectiva:** Los scripts Bash permiten reducir a segundos tareas administrativas que manualmente tomarían minutos, con la ventaja de ser reproducibles y auditables.

2. **SSH sin contraseña:** La autenticación por par de claves es el fundamento de la administración remota escalable; sin ella, la automatización entre servidores requeriría intervención manual para cada conexión.

3. **Buenas prácticas:** La verificación previa antes de crear o eliminar recursos (usuarios, directorios, grupos) hace los scripts idempotentes y seguros para ejecuciones repetidas.

4. **Menú como interfaz de operación:** Integrar scripts en un menú interactivo democratiza el acceso a tareas administrativas complejas para operadores que no requieren conocimiento profundo de los comandos subyacentes.

5. **Monitoreo automatizado:** El patrón de health check con logging y umbral de alerta es la base de sistemas de monitoreo más sofisticados; entender su implementación manual facilita el uso de herramientas como Nagios o Prometheus.

---

*Informe elaborado para el Laboratorio 6.1 – SIS313 – USFX – Semestre 1/2026*

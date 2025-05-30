# Instalación de MongoDB Community Edition - Ubuntu 24.04 LTS

## Consideraciones:

Primero hay que tener en cuenta que paquete hay que instalar, ya que podemos instalar el paquete que ofrece Ubuntu, pero este no es oficial de los paquetes de MongoDB y tiene ciertos conflictos con el oficial.
Y el paquete que vamos a instalar es el paquete oficial de MongoDB el cuál es mantenido y tiene soporte de MongoDB Inc. Y el paquete de `mongodb-org` siempre tiene la última versión disponible.

## Proceso de Instalación

### 1. Importar public key

> Primero instalar `gnupg` y `curl` si no están ya instalados.

```
sudo apt-get install gnupg curl
```

Para importar MongoDB GPG public key, ejecutar el siguiente comando:

```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
   --dearmor
```

### 2. Crear el archivo de lista

Para crear este archivo ejecutar:

```
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

![image](https://github.com/user-attachments/assets/9bcce292-797e-4e21-a466-e974e3efc98c)


### 3. Hacer un Update

```
sudo apt-get update
```

![image](https://github.com/user-attachments/assets/4f0a2c16-e2a7-4952-ae62-c2332b5f92be)


### 4. Instalar MongoDB Community Server

Para la última versión ejecutar:

```
sudo apt-get install -y mongodb-org
```

![image](https://github.com/user-attachments/assets/db6949ed-1188-4e69-8d44-57f6e964c281)


Para una versión específica:

```
sudo apt-get install -y \
   mongodb-org=8.0.9 \
   mongodb-org-database=8.0.9 \
   mongodb-org-server=8.0.9 \
   mongodb-mongosh \
   mongodb-org-shell=8.0.9 \
   mongodb-org-mongos=8.0.9 \
   mongodb-org-tools=8.0.9 \
   mongodb-org-database-tools-extra=8.0.9
```

# Ejecutar MongoDB Community Edition

### 1. Ejecutar MongoDB

Usando el siguiente comando iniciamos el servicio de mongog:

```
sudo systemctl start mongod
```

Si tenemos el siguiente error:

`Failed to start mongod.service: Unit mongod.service not found.`

Ejecutamos el siguiente comando y después volvemos a ejecutar el primer comando:

```
sudo systemctl daemon-reload
```

### 2. Para verificar si MongoDB se ha iniciado correctamente ejecutamos

```
sudo systemctl status mongod
```

![image](https://github.com/user-attachments/assets/56a406f4-60d5-4aa9-a936-bb0d505fa7a1)


### 3. Detener MongoDB

```
sudo systemctl stop mongod
```

![image](https://github.com/user-attachments/assets/b3de01ea-7c23-4a00-9637-24a23dc2cca4)


### 4. Reiniciar MongoDB

```
sudo systemctl restart mongod
```

### 5. Empezar a usar MongoDB

```
mongosh
```

![image](https://github.com/user-attachments/assets/76eca678-3cb1-4569-a59d-f01f57d1cce2)


# Creación de la base de datos - Tournaments

![image](https://github.com/user-attachments/assets/38584ebc-9b14-4c59-82d3-c5e0868a4244)


# Bibliografía

Install MongoDB community edition on Ubuntu. (n.d.). Mongodb.com. Retrieved May 30, 2025, from https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/


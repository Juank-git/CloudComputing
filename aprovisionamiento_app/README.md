# Aprovisionamiento App — Tienda con Microservicios

Aplicación de demostración de una tienda en línea construida con una **arquitectura de microservicios**, aprovisionada automáticamente sobre una máquina virtual usando **Vagrant** y orquestada con **Docker Compose**.

El proyecto sirve como ejemplo práctico de computación en la nube, donde cada funcionalidad del dominio (usuarios, productos, órdenes) se despliega como un servicio independiente.

---

## 🏛️ Arquitectura

```
┌─────────────────────────────────────────────────────┐
│                  VM Vagrant (Ubuntu 22.04)           │
│                   IP: 192.168.80.3                   │
│                                                     │
│  ┌───────────┐   ┌────────────┐  ┌──────────────┐  │
│  │ Frontend  │──▶│ microusers │  │microproducts │  │
│  │ :5001     │   │   :5002    │  │    :5003     │  │
│  └─────┬─────┘   └─────┬──────┘  └──────┬───────┘  │
│        │               │                │           │
│        │        ┌──────▼────────────────▼──────┐   │
│        └───────▶│        microorders :5004      │   │
│                 └──────────────┬────────────────┘   │
│                                │                    │
│                         ┌──────▼──────┐             │
│                         │   MySQL DB  │             │
│                         │   :32000    │             │
│                         └─────────────┘             │
└─────────────────────────────────────────────────────┘
```

### Servicios

| Servicio        | Puerto | Descripción                                                |
|-----------------|--------|------------------------------------------------------------|
| `frontend`      | 5001   | Interfaz web Flask que sirve las vistas HTML               |
| `microusers`    | 5002   | API REST para gestión de usuarios y autenticación          |
| `microproducts` | 5003   | API REST para gestión del catálogo de productos            |
| `microorders`   | 5004   | API REST para gestión de órdenes (interactúa con productos)|
| `db` (MySQL)    | 32000  | Base de datos relacional compartida                        |

---

## 🛠️ Tecnologías

- **Vagrant** — Aprovisionamiento y gestión de la VM
- **VirtualBox** — Proveedor de virtualización (requerido por Vagrant)
- **Docker & Docker Compose** — Contenerización y orquestación de servicios
- **Python / Flask** — Framework web para cada microservicio y el frontend
- **MySQL 8.0** — Base de datos relacional
- **Flask-SQLAlchemy** — ORM para interacción con la base de datos
- **Flask-CORS** — Habilitación de peticiones cross-origin entre servicios

---

## ✅ Requisitos previos

Instala las siguientes herramientas en tu máquina host antes de comenzar:

1. [Vagrant](https://www.vagrantup.com/downloads)
2. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

---

## 🚀 Uso

### 1. Levantar y conectarse a la VM

```bash
vagrant up
vagrant ssh
```

> El comando `vagrant up` provisiona la VM automáticamente: instala Docker, construye las imágenes de los microservicios y configura la base de datos.

### 2. Agregar el usuario al grupo Docker

Solo es necesario la **primera vez** después de crear la VM:

```bash
sudo usermod -aG docker $USER
exit
vagrant ssh
```

### 3. Iniciar los microservicios

```bash
docker compose up
```

La aplicación estará disponible en: **http://192.168.80.3:5001**

---

## 🛑 Detener la aplicación

### Detener los contenedores

```bash
Ctrl + C
```

### Apagar la VM

Desde la máquina host (fuera de la VM):

```bash
vagrant halt
```

### Eliminar la VM completamente

```bash
vagrant destroy
```

---

## 📡 Endpoints de la API

### Usuarios (`microusers` — puerto 5002)

| Método | Ruta                    | Descripción               |
|--------|-------------------------|---------------------------|
| GET    | `/api/users`            | Listar todos los usuarios |
| GET    | `/api/users/<id>`       | Obtener un usuario por ID |
| POST   | `/api/users`            | Crear un nuevo usuario    |
| PUT    | `/api/users/<id>`       | Actualizar un usuario     |
| DELETE | `/api/users/<id>`       | Eliminar un usuario       |
| POST   | `/api/login`            | Autenticar usuario        |

### Productos (`microproducts` — puerto 5003)

| Método | Ruta                        | Descripción                   |
|--------|-----------------------------|-------------------------------|
| GET    | `/api/products`             | Listar todos los productos    |
| GET    | `/api/products/<id>`        | Obtener un producto por ID    |
| POST   | `/api/products`             | Crear un nuevo producto       |
| PUT    | `/api/products/<id>`        | Actualizar un producto        |
| PUT    | `/api/products/update_quantity` | Actualizar cantidades en lote |
| DELETE | `/api/products/<id>`        | Eliminar un producto          |

### Órdenes (`microorders` — puerto 5004)

| Método | Ruta                    | Descripción                                              |
|--------|-------------------------|----------------------------------------------------------|
| GET    | `/api/orders`           | Listar todas las órdenes                                 |
| GET    | `/api/orders/<id>`      | Obtener una orden por ID                                 |
| POST   | `/api/orders`           | Crear una orden (descuenta inventario automáticamente)   |
| DELETE | `/api/orders/<id>`      | Eliminar una orden (revierte inventario automáticamente) |

---

## 🗄️ Base de datos

La base de datos `myflaskapp` se inicializa automáticamente con el archivo `db/init.sql` e incluye datos de prueba:

**Usuarios iniciales:**
| username | password |
|----------|----------|
| juan     | 123      |
| maria    | 456      |

**Productos iniciales:**
| Nombre | Precio | Cantidad |
|--------|--------|----------|
| pc     | $150   | 10       |
| phone  | $100   | 20       |

---

## 📁 Estructura del proyecto

```
aprovisionamiento_app/
├── Vagrantfile            # Configuración de la VM y aprovisionamiento
├── script.sh              # Script de instalación ejecutado por Vagrant
├── docker-compose.yml     # Definición y orquestación de los contenedores
├── db/
│   └── init.sql           # Script de inicialización de la base de datos
├── frontend/              # Microservicio frontend (vistas HTML)
├── microusers/            # Microservicio de gestión de usuarios
├── microproducts/         # Microservicio de gestión de productos
└── microorders/           # Microservicio de gestión de órdenes
```
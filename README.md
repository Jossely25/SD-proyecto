# Distributed Vtiger CRM Platform 🚀

Proyecto desarrollado para la asignatura de **Sistemas Distribuidos**, implementando una arquitectura distribuida de alta disponibilidad para **Vtiger CRM** mediante contenedores Docker.

La solución integra múltiples instancias del CRM, balanceadores de carga, un proxy inverso, un servidor DNS y un clúster de bases de datos MariaDB, permitiendo distribuir las solicitudes y garantizar la disponibilidad del servicio.

---

# Arquitectura

![Arquitectura](Arquitectura.png)

La plataforma está conformada por diferentes componentes que trabajan de forma conjunta para ofrecer una infraestructura distribuida, escalable y tolerante a fallos.

---

# Características

- Arquitectura distribuida.
- Alta disponibilidad.
- Balanceo de carga.
- Reverse Proxy.
- Servidor DNS propio.
- Cluster MariaDB.
- Contenedores Docker independientes.
- Comunicación entre servicios mediante Docker Network.
- Escalabilidad horizontal.

---

# Tecnologías utilizadas

- Docker
- Docker Compose
- Nginx
- MariaDB
- Bind9 (DNS)
- Linux
- Vtiger CRM

---

# Arquitectura del proyecto

```
Cliente
    │
    ▼
Reverse Proxy (Nginx)
    │
    ├──────────────┐
    ▼              ▼
Balancer A     Balancer B
    │              │
 ┌──┴──┐        ┌──┴──┐
 ▼     ▼        ▼     ▼
Vtiger A1   Vtiger A2
Vtiger B1   Vtiger B2
      │
      ▼
MariaDB Cluster
      │
      ▼
Servidor DNS
```

---

# Estructura del proyecto

```text
distributed-vtiger-cluster/
│
├── Arquitectura.png
├── README.md
│
├── reverse-proxy/
│
├── balancerA/
├── balancerB/
│
├── vtigerA1/
├── vtigerA2/
├── vtigerB1/
├── vtigerB2/
│
├── mariadb-cluster/
│
└── dns/
```

---

# Componentes

## Reverse Proxy

Ubicado en:

```
reverse-proxy/
```

Funciones:

- Punto de entrada del sistema.
- Redirección de solicitudes.
- Gestión del tráfico HTTP.

---

## Balanceadores

Se encuentran en:

```
balancerA/

balancerB/
```

Funciones:

- Distribuir solicitudes.
- Balanceo Round Robin.
- Alta disponibilidad.

Cada balanceador posee su propio archivo:

```
nginx.conf
```

donde se define la distribución de tráfico.

---

## Instancias Vtiger

La plataforma utiliza cuatro servidores independientes.

```
vtigerA1

vtigerA2

vtigerB1

vtigerB2
```

Cada uno contiene:

- Dockerfile
- docker-compose.yml

Estas instancias pueden atender solicitudes simultáneamente y permiten escalar horizontalmente la aplicación.

---

## MariaDB Cluster

Ubicación

```
mariadb-cluster/
```

Contiene:

- docker-compose.yml
- init.sql

Funciones:

- Persistencia de datos.
- Base de datos compartida.
- Inicialización automática.

---

## DNS

Ubicación

```
dns/
```

Archivos principales

```
named.conf

db.clientes.local
```

Funciones

- Resolución de nombres.
- Configuración de la zona local.
- Comunicación entre servicios.

---

# Requisitos

Antes de ejecutar el proyecto se requiere:

- Docker
- Docker Compose
- Linux o WSL
- Git

---

# Instalación

## Clonar el repositorio

```bash
git clone https://github.com/USUARIO/distributed-vtiger-cluster.git
```

Ingresar al proyecto

```bash
cd distributed-vtiger-cluster
```

---

# Ejecución

Cada componente puede iniciarse de forma independiente.

Ejemplo:

```bash
cd reverse-proxy

docker compose up -d
```

Posteriormente levantar:

```bash
dns/

mariadb-cluster/

balancerA/

balancerB/

vtigerA1/

vtigerA2/

vtigerB1/

vtigerB2/
```

Cada carpeta posee su propio archivo:

```
docker-compose.yml
```

que permite desplegar el servicio correspondiente.

---

# Flujo de funcionamiento

1. El cliente envía una solicitud.
2. El Reverse Proxy recibe la petición.
3. El Proxy la redirige al balanceador correspondiente.
4. El balanceador selecciona una instancia de Vtiger.
5. La aplicación consulta la base de datos MariaDB.
6. El DNS resuelve los nombres internos entre servicios.
7. La respuesta es enviada nuevamente al cliente.

---

# Ventajas de la arquitectura

- Alta disponibilidad.
- Distribución eficiente de carga.
- Escalabilidad horizontal.
- Menor punto único de falla.
- Fácil mantenimiento mediante Docker.
- Separación clara entre servicios.
- Facilidad para agregar nuevas instancias.

---

# Organización del proyecto

| Carpeta | Descripción |
|----------|-------------|
| `reverse-proxy/` | Proxy inverso principal basado en Nginx. |
| `balancerA/` | Balanceador de carga del grupo A. |
| `balancerB/` | Balanceador de carga del grupo B. |
| `vtigerA1/` | Primera instancia del CRM. |
| `vtigerA2/` | Segunda instancia del CRM. |
| `vtigerB1/` | Tercera instancia del CRM. |
| `vtigerB2/` | Cuarta instancia del CRM. |
| `mariadb-cluster/` | Clúster de base de datos MariaDB. |
| `dns/` | Servidor DNS y configuración de zonas. |

---

# Autor

**Jossely Elena Aguirre Acuña**

---

# Licencia

Proyecto desarrollado con fines académicos para la asignatura de **Sistemas Distribuidos**.

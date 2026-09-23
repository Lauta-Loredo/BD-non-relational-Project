# Sistema de Gestión y Recomendación de Viajes

Sistema de gestión y recomendación de viajes con arquitectura híbrida de bases de datos no relacionales, que combina almacenamiento documental, un grafo de relaciones sociales y una capa de datos en memoria de baja latencia.

## Contexto

Proyecto individual desarrollado por Lautaro Loredo para la materia **Bases de Datos (Bases No Relacionales)**.

## Arquitectura

El sistema utiliza tres motores de bases de datos, cada uno elegido según el tipo de dato y de consulta que resuelve:

### MongoDB
Almacena los datos principales del dominio en las colecciones `usuarios`, `destinos`, `hoteles` y `reservas`. Se usa una base documental porque estas entidades tienen estructura anidada y variable (por ejemplo, cada destino guarda sus actividades agrupadas por tipo, y cada hotel su lista de servicios), lo que se adapta mejor a documentos que a un esquema relacional rígido.

### Neo4j
Modela usuarios como nodos (`Usuario`) y destinos (`Destino`), junto con las relaciones `VISITO`, `AMIGO_DE` y `FAMILIAR_DE`. Se usa una base de grafos porque las consultas del proyecto (destinos compartidos entre amigos, recomendaciones basadas en qué visitaron los amigos de un usuario, etc.) son recorridos de relaciones, algo costoso de expresar en SQL o en documentos pero natural en Cypher.

### Redis
Guarda datos efímeros y de acceso rápido: reservas temporales en curso (claves `temp_reserva:*`, con expiración de 15 minutos), el conjunto de usuarios actualmente conectados (`usuarios_activos`) y el historial de búsquedas recientes por usuario (`user:searches:{id}`). Se usa una base en memoria porque son datos de corta vida que no necesitan persistencia a largo plazo, con soporte nativo de expiración (TTL).

## Cómo correrlo

### 1. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 2. Configurar variables de entorno

Copiar `.env.example` a `.env` y completar los valores reales de conexión:

```bash
cp .env.example .env
```

```
MONGO_URI=mongodb://usuario:contraseña@localhost:27017/
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=tu_contraseña
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=tu_contraseña
```

### 3. Levantar las bases de datos

El repositorio no incluye un `docker-compose.yml`, por lo que hace falta tener corriendo por tu cuenta una instancia de **MongoDB**, **Neo4j** y **Redis**, alcanzables con los datos configurados en `.env` (host, puerto, usuario y contraseña).

## Notebooks

- **`data_loading_mongoDB.ipynb`**: limpia las colecciones `usuarios`, `destinos`, `hoteles` y `reservas`, y las carga con datos generados (50 usuarios, destinos con actividades por tipo, hoteles por ciudad con sus servicios, y 150 reservas).
- **`data_loading_neo4j.ipynb`**: limpia la base de Neo4j y carga los nodos `Usuario` y `Destino` a partir de los datos ya insertados en MongoDB, junto con las relaciones `VISITO` (según las reservas), `AMIGO_DE` y `FAMILIAR_DE`.
- **`data_loading_redis.ipynb`**: limpia Redis y genera datos simulados de usuarios activos, historiales de búsqueda recientes por usuario y reservas temporales con expiración de 15 minutos.
- **`data_modification.ipynb`**: aplica modificaciones sobre los datos cargados: aumento de precio de actividades en un destino, agregado de un servicio a un hotel, eliminación de un destino, eliminación de un usuario (en Neo4j y MongoDB, incluidas sus reservas) y eliminación de las amistades de un usuario en Neo4j.
- **`querys.ipynb`**: ejecuta las consultas del trabajo sobre las tres bases combinadas (usuarios por destino visitado, amigos con destinos compartidos, sugerencia de destinos no visitados, hoteles en destinos recomendados, reservas en proceso, usuarios conectados, filtros de precio, conteos y estadísticas con gráficos).

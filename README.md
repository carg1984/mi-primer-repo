# Hola mundo en Python con Docker

Construye la imagen:

```bash
docker build -t hola-mundo-python .
```

Ejecuta el contenedor y publica el puerto 8000:

```bash
docker run --rm -p 8000:8000 hola-mundo-python
```

Envía una solicitud GET a `http://localhost:8000/` (por ejemplo, abre la URL
en un navegador o ejecuta `curl http://localhost:8000/`). La respuesta será
`Hola mundo con Python`.

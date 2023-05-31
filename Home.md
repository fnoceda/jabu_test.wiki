# Arquitectura

```
app
data
    models
    repository
    services
    sources
domain
    blocs
    models
    repository
presentation
    cubit
    pages
    widgets
utils
    etensions
```

### app
```
app: llamada principal al programa
locator: Inyección de dependencias
router_handler: handler de las rutas
router: Rutas de la app
```

### data
```
models: modelos necesarios para las respuestas
repository: Abstraccion de Origenes de datos 
services: Servicios adicionales
sources: Implementaciones de los origenes de datos
```
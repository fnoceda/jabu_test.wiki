
1. Se utiliza Bloc como gestor de estados.
2. GetIt como inyector de dependencias.
3. Patrón repositorio para el origen de datos ya sea local y/o remoto.
4. Se utiliza un paquete local para el CustomListView con su modelos y dependencias.
5. Fluro para la navegación, previendo que el proyecto deba ser migrado a Web se implementa navegación por Query String.
6. Se utiliza Isar como base de datos local.
7. Para el origen de datos remoto se utiliza graphql_flutter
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
    extensions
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
repository: Abstracción de Orígenes de datos 
services: Servicios adicionales
sources: Implementaciones de los orígenes de datos
```

### domain
```
blocs: contiene la logica de la aplicacion 
models: Contiene a las entidades de la aplicacion 
repository: Contiene al repositorio de datos que la aplicación utiliza 
```

### presentation
```
cubit: contiene los gestores de estado para las paginas
pages: contiene a las paginas o vistas de la aplicación
widgets: contiene los widgets propios de a aplicación
```
### utils
```
extensions: contiene extensiones que se utilizan en la aplicación
```
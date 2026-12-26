# Catálogo de canciones

Práctica de Estructura de Datos con dos partes: una comparación de métodos de ordenación y un catálogo web de canciones hecho con **Spring Boot** y **Vaadin**.

## Parte 1: ordenación y estructuras

- [`Ordenacion`](unl-sing/src/main/java/unl/sing/base/controller/Ordenacion.java) implementa y cronometra **quicksort** y **shell sort**. Quicksort ordena un arreglo de 20 000 posiciones y shell sort uno de 200 000, así que sus tiempos no se comparan en igualdad de condiciones.
- [`Practica`](unl-sing/src/main/java/unl/sing/base/controller/Practica.java) busca los números repetidos de [`data.txt`](unl-sing/data.txt) con arreglos y con una [lista enlazada](unl-sing/src/main/java/unl/sing/base/controller/dataStruct/list/LinkedList.java) propia, y mide cuánto tarda cada opción.

## Parte 2: catálogo

La [vista de canciones](unl-sing/src/main/frontend/views/cancion-lista.tsx) permite:

- registrar canciones con su álbum, género, duración, enlace y tipo de archivo (físico o virtual)
- buscar por canción, álbum, género o tipo de archivo
- ordenar la tabla por sus columnas

Los datos se guardan en archivos JSON dentro de [`unl-sing/data`](unl-sing/data).

| Capa | Archivos |
|---|---|
| Modelos | [Cancion](unl-sing/src/main/java/unl/sing/base/models/Cancion.java), [Album](unl-sing/src/main/java/unl/sing/base/models/Album.java), [Genero](unl-sing/src/main/java/unl/sing/base/models/Genero.java), [TipoArchivoEnum](unl-sing/src/main/java/unl/sing/base/models/TipoArchivoEnum.java) |
| Acceso a datos | [DaoCancion](unl-sing/src/main/java/unl/sing/base/controller/dao/dao_models/DaoCancion.java), [DaoAlbum](unl-sing/src/main/java/unl/sing/base/controller/dao/dao_models/DaoAlbum.java), [DaoGenero](unl-sing/src/main/java/unl/sing/base/controller/dao/dao_models/DaoGenero.java) |
| Servicios | [CancionService](unl-sing/src/main/java/unl/sing/base/controller/services/CancionService.java), [AlbumService](unl-sing/src/main/java/unl/sing/base/controller/services/AlbumService.java) |

## Ejecución

Necesitas un JDK 17.

```bash
git clone https://github.com/Aree17/Practica-2.git
cd Practica-2/unl-sing
./mvnw
```

En Windows, usa `.\mvnw.cmd` en lugar de `./mvnw`. La aplicación se abre en <http://localhost:8080>.

# Fundamentos, Arquitectura y el Modelo Documental Moderno

## MongoDB y las bases de datos NoSQL orientadas a documentos

| Dato | Información |
|---|---|
| Institución | Instituto Tecnológico Superior de Chicontepec — Ingeniería en Sistemas Computacionales |
| Materia | Base de Datos NoSQL (TED-2303) |
| Docente | Said Jair Guerra Escudero |
| Alumno | Jose Alfredo Hernandez Solis |
| Número de control | 2317V0091 |
| Actividad | Fundamentos, Arquitectura y el Modelo Documental Moderno (10 puntos) |
| Fecha de entrega en Classroom | Sin fecha de entrega indicada; publicada el 26 de septiembre |
| Elaborado | Diciembre de 2026 |

> **Nota sobre el formato solicitado:** en las instrucciones de Classroom el nombre exacto del archivo principal aparecía vacío, igual que algunos comandos y versiones. Por ello se usa un nombre claro para el archivo Markdown y se sigue la estructura temática indicada: fundamentos NoSQL, arquitectura, modelo documental BSON, CRUD, índices, agregaciones, replicación, sharding y casos de uso, con ejemplos de código y diagramas. El documento sigue además el enfoque del material del docente «Manual Mongo No 1», en particular su Tema 1.1, del modelo relacional al modelo orientado a documentos, con la tabla de equivalencias entre RDBMS y MongoDB.

> **Nota de honestidad:** los diagramas de este documento son elaborados para esta entrega y se declaran como tales; no son capturas de pantalla. Los ejemplos usan datos genéricos e ilustrativos de una tienda en línea y una biblioteca. Los fragmentos de código mongosh/JavaScript se validaron por sintaxis; en el entorno de elaboración no había un servidor mongosh disponible para ejecutarlos contra una base real, por lo que no se presentan salidas como si fueran capturas de una ejecución.

**[ ESPACIO MARCADO — LOGOS INSTITUCIONALES: pegar aquí los logos SEP / TecNM / ITSChicontepec ]**

## Índice

- 1. Fundamentos de las bases de datos NoSQL
  - 1.1 Qué significa NoSQL y qué no significa
  - 1.2 Origen: por qué aparecieron
  - 1.3 El teorema CAP y el equilibrio de diseño
  - 1.4 Las familias NoSQL
  - 1.5 Cuándo usar NoSQL y cuándo no
- 2. Del modelo relacional al modelo orientado a documentos
  - 2.1 Contexto histórico: el dominio del modelo relacional
  - 2.2 El desajuste de impedancia objeto-relacional
  - 2.3 Escalabilidad vertical frente a escalabilidad horizontal
  - 2.4 Datos estructurados, semiestructurados y no estructurados
  - 2.5 Equivalencias entre el modelo relacional y MongoDB
  - 2.6 Ejemplo comparado: un pedido en cuatro tablas y en un documento
- 3. MongoDB: origen y evolución
  - 3.1 De 10gen a un estándar de facto
  - 3.2 El motor WiredTiger (versiones 3.0 y 3.2, 2015)
  - 3.3 Transacciones ACID multidocumento (versiones 4.0 y 4.2, 2018-2019)
  - 3.4 Series de tiempo y mejoras analíticas (versiones 5 y 6)
  - 3.5 Búsqueda vectorial e inteligencia artificial (versiones 7 y 8)
  - 3.6 Ediciones y formas de despliegue
- 4. JSON, BSON y tipos de datos
  - 4.1 JSON: el lenguaje común de los datos
  - 4.2 BSON: JSON binario para almacenar y consultar
  - 4.3 Tipos de datos de BSON
  - 4.4 ObjectId por dentro
  - 4.5 Fechas, horas y zonas horarias
- 5. Arquitectura interna y topologías de despliegue
  - 5.1 Componentes del ecosistema MongoDB
  - 5.2 WiredTiger por dentro: caché, journal y puntos de control
  - 5.3 Topología standalone
  - 5.4 Replica set: alta disponibilidad
  - 5.5 Clúster fragmentado: escalabilidad horizontal
  - 5.6 Controladores y cadena de conexión
- 6. El modelo documental: cómo diseñar colecciones
  - 6.1. Embeber o referenciar: el criterio central
  - 6.2. Relaciones uno a uno, uno a muchos y muchos a muchos
  - 6.3. Denormalización controlada
  - 6.4. Esquema flexible con validación
  - 6.5. El límite de 16 MB y los patrones de diseño
  - 6.6. Nombrado de colecciones y campos
- 7. Operaciones CRUD con mongosh
  - 7.1. Insertar documentos
  - 7.2. Leer con find, filtros y proyección
  - 7.3. Actualizar con operadores
  - 7.4. Eliminar y baja lógica
  - 7.5. Operaciones por lotes y findOneAndUpdate
- 8. Consultas avanzadas e índices
  - 8.1. Índices: la diferencia entre buscar y escanear
  - 8.2. Verificar con explain y mantener los índices
- 9. Framework de agregación
- 10. Replicación y alta disponibilidad
  - 10.1. Write concern y read concern
  - 10.2. Change streams y respaldo
- 11. Sharding: fragmentación horizontal
  - 11.1 El problema que resuelve
  - 11.2 La shard key
  - 11.3 Chunks y balanceo
  - 11.4 Config servers y mongos
  - 11.5 Consultas dirigidas y dispersas
  - 11.6 Sharding frente a replicación
- 12. Transacciones y consistencia
  - 12.1 Atomicidad de un documento
  - 12.2 Transacciones ACID multidocumento
  - 12.3 Costo y límites
  - 12.4 Consistencia eventual
  - 12.5 Integridad sin claves foráneas
- 13. Seguridad en MongoDB
  - 13.1 Principios
  - 13.2 Autenticación SCRAM
  - 13.3 Roles y autorización
  - 13.4 Cifrado en tránsito y en reposo
  - 13.5 Datos personales
  - 13.6 Auditoría
  - 13.7 Lista de verificación
- 14. Respaldo, monitoreo y rendimiento
  - 14.1 Por qué respaldar
  - 14.2 mongodump y mongorestore
- Restaurar siempre primero en un entorno de pruebas
  - 14.3 Respaldo en Atlas
  - 14.4 Monitoreo y métricas
  - 14.5 Profiler y consultas lentas
  - 14.6 Rendimiento como disciplina continua
- 15. Casos de uso del modelo documental
  - 15.1 Cómo reconocer un buen caso de uso
  - 15.2 Catálogo de comercio electrónico heterogéneo
  - 15.3 Gestión de contenido
  - 15.4 IoT y series temporales
  - 15.5 Perfiles de usuario y sesiones
  - 15.6 Analítica en tiempo real
  - 15.7 Cuándo no usar MongoDB
  - 15.8 Comparativa SQL frente a MongoDB
- 16. Errores comunes y buenas prácticas
- 17. Conclusiones
  - 17.1 Síntesis
  - 17.2 Trabajo futuro
- Glosario
- Referencias
- Enlace al repositorio de GitHub (espacio marcado)

---

# 1. Fundamentos de las bases de datos NoSQL

## 1.1 Qué significa NoSQL y qué no significa

El término **NoSQL** suele interpretarse de dos maneras que, en la práctica, se complementan: en su lectura literal significa «no SQL», y en su lectura moderna significa *Not Only SQL*, es decir, «no solamente SQL». Esta segunda interpretación es la más útil para un estudiante de ingeniería, porque describe con precisión lo que ocurrió en la industria: no se abandonó el lenguaje SQL ni el modelo relacional, sino que aparecieron motores de almacenamiento pensados para problemas que el modelo relacional resolvía con dificultad o con un costo operativo muy alto.

Conviene aclarar desde el principio qué **no** es NoSQL, porque alrededor del término circulan varios malentendidos. NoSQL no es una base de datos concreta, sino una familia de tecnologías con modelos de datos distintos entre sí: no se programa igual una base documental que una de grafos o una de clave-valor. Tampoco es sinónimo de «sin esquema»: que el motor no imponga un esquema rígido no significa que la aplicación pueda guardar cualquier cosa sin criterio; significa que el esquema pasa a ser responsabilidad del diseño y del código, y que puede evolucionar documento a documento.

Una definición de trabajo, suficiente para esta asignatura, es la siguiente: **una base de datos NoSQL es un sistema de almacenamiento que adopta un modelo de datos distinto al relacional clásico (documentos, clave-valor, columnas anchas o grafos), que privilegia la escalabilidad horizontal y la flexibilidad del esquema, y que permite ajustar el equilibrio entre consistencia, disponibilidad y tolerancia a particiones según las necesidades de la aplicación**.

## 1.2 Origen: por qué aparecieron

Las bases de datos NoSQL no nacieron de una moda, sino de una presión concreta: el crecimiento de la web. A mediados de la década de 2000, empresas como Google, Amazon y Facebook operaban servicios con cientos de millones de usuarios, volúmenes de datos que se medían en petabytes y picos de tráfico que un único servidor —por potente que fuera— no podía absorber.

La respuesta de la industria fue doble. Por un lado, las grandes compañías publicaron sus propios sistemas: Google describió Bigtable en 2006 y Amazon presentó Dynamo en 2007, dos trabajos que demostraron que era posible sacrificar parte de la consistencia inmediata a cambio de disponibilidad y escala casi ilimitada.

Su adopción posterior se explica por el **volumen y la variedad de los datos** —sensores, catálogos con atributos variables, contenido de usuarios—, por el ritmo de cambio del software, que castiga las migraciones de esquema, y por la economía de agregar servidores comunes en lugar de uno gigante.

## 1.3 El teorema CAP y el equilibrio de diseño

Para entender las decisiones de diseño de cualquier sistema distribuido es indispensable conocer el **teorema CAP**, formulado por Eric Brewer en el año 2000 y demostrado formalmente por Gilbert y Lynch en 2002. El teorema afirma que un sistema de datos distribuido no puede garantizar simultáneamente, ante una partición de red, las tres propiedades siguientes:

- **Consistencia (C):** todos los nodos ven los mismos datos al mismo tiempo; una lectura posterior a una escritura devuelve siempre el valor más reciente.
- **Disponibilidad (A):** toda petición recibe una respuesta, aunque algunos nodos estén caídos o incomunicados.
- **Tolerancia a particiones (P):** el sistema sigue funcionando aunque la red se divida y algunos nodos no puedan comunicarse con otros.

La lectura correcta del teorema es más sutil de lo que sugiere la frase «elige dos de tres». En un sistema distribuido real, las particiones de red no son una opción: ocurren. Por eso la tolerancia a particiones es obligatoria y la decisión real, durante la partición, es priorizar consistencia (sistemas CP, que dejan de responder en la parte incomunicada) o disponibilidad (sistemas AP, que responden con datos quizá desactualizados).

De esta idea deriva el concepto de **consistencia eventual**, propio de muchos sistemas AP: si no se realizan nuevas escrituras, todas las réplicas terminarán convergiendo al mismo valor, aunque durante un tiempo breve puedan diferir. Es el modelo que tolera, por ejemplo, una red social: no es grave que un contador de «me gusta» tarde unos segundos en reflejarse igual en todos los servidores. En cambio, un sistema bancario no puede aceptar que dos nodos autoricen retiros contra el mismo saldo sin coordinarse.

## 1.4 Las familias NoSQL

La literatura clasifica las bases NoSQL en cuatro familias según su modelo de datos; elegir mal la familia es más grave que elegir mal el producto.

![Figura 1. Familias de bases de datos NoSQL según su modelo de datos](imagenes/01-familias-nosql.png)

*Figura 1. Familias de bases de datos NoSQL según su modelo de datos (diagrama elaborado).*

| Familia | Modelo de datos | Ejemplos | Caso de uso típico |
|---|---|---|---|
| Clave-valor | Pares clave → valor opaco | Redis, DynamoDB, Riak | Caché, sesiones, contadores |
| Documental | Documentos tipo JSON/BSON | MongoDB, CouchDB, Firestore | Catálogos, perfiles, pedidos |
| Columnas anchas | Filas con columnas dinámicas por familia | Cassandra, HBase, ScyllaDB | Series de tiempo, escritura masiva |
| Grafos | Nodos y aristas con propiedades | Neo4j, Amazon Neptune | Redes sociales, recomendaciones, rutas |

Las bases **clave-valor** son las más simples: guardan un valor asociado a una clave y solo permiten recuperar por esa clave. Su simplicidad las hace rapidísimas y fáciles de distribuir, pero obligan a la aplicación a resolver cualquier consulta compleja. Las de **columnas anchas** (Cassandra, HBase) brillan con escritura masiva y consultas predecibles por clave, y las de **grafos** (Neo4j) cuando la pregunta central es sobre conexiones entre entidades.

Las bases **documentales**, que son el objeto de esta asignatura, almacenan documentos con estructura interna: campos, valores, arreglos y subdocumentos anidados, muy parecidos a los objetos de los lenguajes de programación modernos. MongoDB es su representante más extendido.

```javascript
db.clientes.insertOne({
  _id: ObjectId("665f1a2b3c4d5e6f7a8b9c01"),
  cliente: "Mariana Torres",
  correo: "mariana.torres@correo.com",
  direccion: { ciudad: "Tuxpan", estado: "Veracruz", cp: "92800" },
  pedidos: [
    { folio: "P-1001", total: 1250.50, estado: "entregado" }
  ],
  activo: true
})
```

En un solo documento conviven datos simples, un subdocumento y un arreglo de subdocumentos: esa es, en síntesis, la propuesta del modelo documental que se desarrolla en el capítulo 2.

## 1.5 Cuándo usar NoSQL y cuándo no

La decisión entre un sistema relacional y uno NoSQL no debería tomarse por preferencia personal, sino a partir de las características del problema. NoSQL —y en particular el modelo documental— conviene cuando los datos son **semiestructurados o cambiantes** (un catálogo donde cada producto tiene atributos distintos), cuando el **volumen o la tasa de escritura** supera lo que un solo servidor maneja con comodidad, cuando la aplicación necesita **crecer horizontalmente** agregando nodos, cuando el acceso dominante es por **agregados completos** (recuperar todo un pedido con sus partidas de una sola vez) y cuando el equipo desarrolla con objetos y JSON, de modo que el documento reduce el código de conversión.

En cambio, un sistema relacional sigue siendo la mejor herramienta cuando el problema es esencialmente **relacional y transaccional**: contabilidad, nómina, inventarios con reglas estrictas de integridad entre muchas entidades, o reportes analíticos con uniones complejas y ad hoc sobre datos muy normalizados. También conviene cuando el volumen es modesto y no se prevé crecimiento distribuido, porque en ese caso la flexibilidad de NoSQL no aporta nada y sí exige disciplina adicional de diseño.

# 2. Del modelo relacional al modelo orientado a documentos

## 2.1 Contexto histórico: el dominio del modelo relacional

El *Manual Mongo No 1* del docente, en su Tema 1.1, parte de una constatación histórica que conviene interiorizar: durante más de tres décadas, el **sistema de gestión de bases de datos relacional (RDBMS, por sus siglas en inglés)** fue prácticamente la única opción seria para almacenar datos de aplicaciones. El modelo fue propuesto por Edgar F. Codd en 1970, con base en el álgebra relacional y la separación entre la representación lógica de los datos y su almacenamiento físico, de modo que SQL declara *qué* se quiere y el motor decide *cómo* obtenerlo.

El éxito del modelo relacional se explica por sus garantías. El esquema fijo y declarado actúa como un contrato: la base de datos rechaza cualquier dato que no cumpla tipos, longitudes y restricciones. La **normalización** elimina redundancias y anomalías de actualización descomponiendo la información en tablas relacionadas por llaves. Las transacciones ACID aseguran que un conjunto de operaciones se ejecute por completo o no se ejecute.

Sin embargo, el contexto cambió. Las aplicaciones dejaron de ser programas de escritorio conectados a un servidor local y se convirtieron en servicios web y móviles con millones de usuarios simultáneos, datos generados por dispositivos y contenido cuyo formato evoluciona cada semana.

## 2.2 El desajuste de impedancia objeto-relacional

La primera limitación es conceptual y afecta al trabajo diario del programador: el **desajuste de impedancia objeto-relacional** (*object-relational impedance mismatch*). Las aplicaciones modernas se escriben con lenguajes orientados a objetos o, cuando menos, manipulan estructuras jerárquicas: un pedido *contiene* partidas, cada partida *contiene* un producto, un cliente *tiene* direcciones.

Esa diferencia obliga a «aplanar» los objetos al guardarlos y a «reconstruirlos» al leerlos. Un solo pedido con cinco partidas se convierte en inserciones en varias tablas; recuperarlo exige un `JOIN` entre pedidos, detalles, productos y clientes, seguido de código que rearma el objeto original a partir de filas repetidas.

El modelo documental reduce ese desajuste de raíz: el documento almacenado tiene prácticamente la misma forma que el objeto en memoria. Guardar un pedido es insertar un documento; leerlo es obtener ese documento completo, con sus partidas anidadas, sin uniones ni reconstrucción.

## 2.3 Escalabilidad vertical frente a escalabilidad horizontal

La segunda limitación es de capacidad. Un RDBMS clásico escala **verticalmente**: cuando el servidor se queda corto, se le agrega más procesador, más memoria y discos más rápidos. Esta estrategia tiene un techo físico y económico —cada salto de potencia cuesta desproporcionadamente más— y un riesgo operativo: todo el sistema depende de una sola máquina.

El problema es que el modelo relacional no fue diseñado para repartirse. Sus garantías —transacciones entre tablas, integridad referencial, uniones— presuponen que los datos conviven en un mismo motor.

Los sistemas NoSQL, y MongoDB entre ellos, nacieron con la distribución como requisito de diseño. En MongoDB, la **replicación** mantiene copias sincronizadas de los datos en varios nodos para disponibilidad y lectura escalable, y la **fragmentación** (*sharding*) reparte una colección entre varios servidores según una clave, de modo que el conjunto crece agregando fragmentos.

## 2.4 Datos estructurados, semiestructurados y no estructurados

La tercera limitación tiene que ver con la forma de los datos contemporáneos. La **información estructurada** es la que encaja en un esquema fijo: cada registro tiene los mismos campos con los mismos tipos, como una tabla de clientes con nombre, correo y fecha de registro. La **información no estructurada** carece de modelo previo: textos libres, imágenes, audio, documentos escaneados. Entre ambas está la **semiestructurada**: tiene estructura, pero flexible y variable, como un catálogo donde una laptop tiene procesador y pantalla, un libro autor e ISBN y una prenda talla y color; en una tabla eso exige decenas de columnas vacías o tablas genéricas de atributos.

El documento resuelve este caso con naturalidad: cada producto guarda solo los atributos que le corresponden, y los documentos de una misma colección pueden diferir entre sí sin romper nada. Lo mismo ocurre con perfiles de usuario que acumulan preferencias distintas, registros de eventos cuyo contenido depende del tipo de evento, o fichas bibliográficas donde algunos libros tienen traductor y otros no.

## 2.5 Equivalencias entre el modelo relacional y MongoDB

Para quien viene de SQL, la transición se facilita con esta tabla de equivalencias, un mapa inicial y no una identidad perfecta.

| Concepto relacional (RDBMS) | Equivalente en MongoDB | Observaciones |
|---|---|---|
| Base de datos | Base de datos | Contenedor lógico; un servidor aloja varias |
| Tabla | Colección | Agrupa documentos afines; sin esquema fijo obligatorio |
| Fila o registro | Documento | Unidad básica; puede contener arreglos y subdocumentos |
| Columna | Campo | Cada documento puede tener campos distintos |
| Llave primaria (PK) | Campo `_id` | Único por colección; por defecto es un `ObjectId` |
| Llave foránea | Referencia (valor de `_id`) o documento embebido | La integridad la cuida la aplicación |
| `JOIN` | `$lookup` o datos embebidos | Se prefiere embeber lo que se lee junto |
| Índice | Índice | Concepto equivalente; también compuesto y de texto |
| Transacción ACID | Transacción multidocumento | Disponible desde MongoDB 4.0 |
| Esquema fijo declarado | Esquema flexible con validación opcional | Puede imponerse con `$jsonSchema` |

Tres filas de la tabla merecen comentario. La primera es `_id`: todo documento de MongoDB posee este campo, único dentro de su colección, y si la aplicación no lo proporciona, el controlador o el servidor generan un **ObjectId** de 12 bytes. A diferencia de una llave primaria autoincremental, el ObjectId puede generarse en el cliente sin consultar al servidor, lo cual facilita la escritura distribuida. La segunda es la relación entre entidades: donde el modelo relacional usa llaves foráneas y `JOIN`, MongoDB ofrece dos caminos, **embeber** los datos relacionados dentro del mismo documento o **referenciarlos** guardando el `_id` del documento relacionado y resolviendo la unión con `$lookup` en la tubería de agregación: se embebe lo que se lee siempre junto y no crece sin límite, y se referencia lo compartido o consultado por separado. La tercera es el esquema: MongoDB no lo impone, pero permite validarlo con `$jsonSchema`.

![Figura 2. Modelo relacional normalizado frente a modelo documental](imagenes/02-relacional-vs-documental.png)

*Figura 2. Modelo relacional normalizado frente a modelo documental (diagrama elaborado).*

## 2.6 Ejemplo comparado: un pedido en cuatro tablas y en un documento

Considérese el pedido de una tienda en línea. En un diseño relacional normalizado, la información se reparte al menos en cuatro tablas: `usuarios`, `direcciones`, `pedidos` y `detalles_pedido` (a las que se sumaría `productos`). Cada tabla guarda una sola clase de hecho y las relaciones se expresan con llaves:

```sql
CREATE TABLE usuarios (
  id INT PRIMARY KEY,
  nombre VARCHAR(80), correo VARCHAR(120)
);
CREATE TABLE direcciones (
  id INT PRIMARY KEY,
  usuario_id INT REFERENCES usuarios(id),
  calle VARCHAR(120), ciudad VARCHAR(60), cp VARCHAR(10)
);
CREATE TABLE pedidos (
  id INT PRIMARY KEY,
  usuario_id INT REFERENCES usuarios(id),
  direccion_id INT REFERENCES direcciones(id),
  fecha DATE, estado VARCHAR(20), total DECIMAL(10,2)
);
CREATE TABLE detalles_pedido (
  pedido_id INT REFERENCES pedidos(id),
  producto VARCHAR(120), cantidad INT, precio DECIMAL(10,2),
  PRIMARY KEY (pedido_id, producto)
);
```

Para mostrar la confirmación de un pedido, la aplicación debe unir las cuatro tablas y reconstruir el objeto; para registrarlo, debe insertar en varias tablas dentro de una transacción. El diseño es correcto y evita redundancia —si el cliente cambia de correo, se actualiza una sola fila—, pero el agregado «pedido» no existe como unidad en el almacenamiento: existe solo como resultado de una consulta.

En MongoDB, el mismo pedido puede guardarse como **un documento BSON autocontenido** en la colección `pedidos` de la base `tienda`, embebiendo los datos del cliente y de la dirección tal como eran al momento de la compra, junto con el arreglo de partidas:

```javascript
use tienda
db.pedidos.insertOne({
  _id: ObjectId("665f1a2b3c4d5e6f7a8b9c02"),
  folio: "P-1002",
  fecha: ISODate("2026-12-10T17:30:00Z"),
  estado: "pagado",
  cliente: {
    clienteId: ObjectId("665f1a2b3c4d5e6f7a8b9c01"),
    nombre: "Mariana Torres",
    correo: "mariana.torres@correo.com"
  },
  direccionEntrega: {
    calle: "Av. Juárez 245", ciudad: "Tuxpan",
    estado: "Veracruz", cp: "92800"
  },
  partidas: [
    { producto: "Teclado mecánico", cantidad: 1, precio: 899.00 },
    { producto: "Mouse inalámbrico", cantidad: 2, precio: 175.75 }
  ],
  total: 1250.50
})
```

Obsérvese que el documento conserva una referencia (`clienteId`) al documento completo del cliente en la colección `clientes`, pero duplica nombre, correo y dirección. Esa redundancia es deliberada y hasta deseable: un pedido histórico debe mostrar los datos vigentes al comprar, aunque el cliente después se mude o cambie de correo. Lo que en el modelo relacional sería una anomalía, aquí es una decisión de diseño que además hace la lectura atómica: el pedido completo se obtiene con una sola búsqueda por `_id`, sin uniones.

Un segundo ejemplo breve, de una biblioteca, muestra la flexibilidad de esquema: en la colección `libros` pueden convivir una novela con traductor y un manual técnico con edición y nivel, sin columnas vacías:

```javascript
db.libros.insertMany([
  { titulo: "Cien años de soledad", autor: "Gabriel García Márquez",
    anio: 1967, traductor: "Gregory Rabassa", generos: ["novela", "realismo mágico"],
    ejemplares: [{ codigo: "EJ-001", disponible: true }] },
  { titulo: "Redes de computadoras", autor: "Andrew S. Tanenbaum",
    anio: 2021, edicion: 6, nivel: "universitario",
    generos: ["tecnología"], ejemplares: [] }
])
```

# 3. MongoDB: origen y evolución

## 3.1 De 10gen a un estándar de facto

MongoDB fue creado en 2007 por Dwight Merriman, Eliot Horowitz y Kevin Ryan, fundadores de la empresa **10gen** en Nueva York. El equipo había construido antes una plataforma de aplicaciones web y, al chocar con las limitaciones de escalabilidad de las bases relacionales, decidió desarrollar el motor de datos que necesitaba: un almacén documental, distribuido y de esquema flexible, cuyo nombre proviene de la palabra inglesa *humongous* («enorme»), en alusión a los volúmenes de datos que aspiraba a manejar.

Su evolución es un proceso de maduración: nació para la escala web y, versión a versión, incorporó las garantías empresariales —motor de almacenamiento, transacciones, cifrado, búsqueda— sin renunciar al modelo documental.

## 3.2 El motor WiredTiger (versiones 3.0 y 3.2, 2015)

Las primeras versiones de MongoDB usaban el motor de almacenamiento MMAPv1, apoyado en archivos mapeados en memoria, con bloqueos a nivel de base de datos que limitaban la concurrencia de escritura. El punto de inflexión llegó en diciembre de 2014 con la adquisición de **WiredTiger**, un motor de almacenamiento de alto rendimiento creado por veteranos de Berkeley DB, y su incorporación en **MongoDB 3.0** (2015) como opción, para convertirse en el motor por defecto en **MongoDB 3.2** (finales de 2015). WiredTiger aportó control de concurrencia a nivel de documento, compresión de datos e índices, y un sistema de *journaling* y puntos de control que mejoró notablemente la durabilidad y el rendimiento bajo escritura intensiva.

## 3.3 Transacciones ACID multidocumento (versiones 4.0 y 4.2, 2018-2019)

Durante años, la crítica más repetida contra MongoDB fue la ausencia de transacciones entre varios documentos: cada operación sobre un documento era atómica, pero coordinar cambios en dos colecciones quedaba a cargo de la aplicación. La respuesta llegó con **MongoDB 4.0** (2018), que introdujo **transacciones ACID multidocumento dentro de un replica set**, y se completó con **MongoDB 4.2** (2019), que extendió las transacciones a los clústeres fragmentados.

En la misma etapa se fortalecieron la seguridad y la operación: cifrado en reposo, autenticación con mecanismos empresariales, y la maduración de **MongoDB Atlas**, la plataforma administrada en la nube lanzada en 2016, que permite desplegar clústeres sin administrar servidores.

## 3.4 Series de tiempo y mejoras analíticas (versiones 5 y 6)

Con **MongoDB 5.0** (2021) llegaron las **colecciones de series de tiempo** (*time series collections*), optimizadas para datos que se escriben en orden temporal y se consultan por rangos de fecha: lecturas de sensores, métricas, cotizaciones. Internamente, el motor agrupa las mediciones en cubetas comprimidas, reduciendo el espacio y acelerando las consultas por ventana de tiempo. La versión 5 introdujo también la API de versiones (*Versioned API*), que garantiza compatibilidad de las aplicaciones entre actualizaciones del servidor, y el *live resharding* para cambiar la clave de fragmentación sin detener el servicio.

## 3.5 Búsqueda vectorial e inteligencia artificial (versiones 7 y 8)

La etapa más reciente está marcada por la inteligencia artificial. **MongoDB 7.0** (2023) incorporó, a través de Atlas, la **búsqueda vectorial** (*Vector Search*): los documentos pueden guardar vectores numéricos —representaciones matemáticas de texto, imágenes o audio generadas por modelos de aprendizaje automático— y consultarse por similitud semántica, lo que habilita aplicaciones de búsqueda inteligente y de generación aumentada por recuperación (RAG) sobre los mismos datos operacionales. **MongoDB 8.0** (2024) profundizó en rendimiento, escalabilidad y fragmentación.

## 3.6 Ediciones y formas de despliegue

MongoDB se ofrece en varias ediciones que conviene distinguir. La **Community Server** es gratuita y de código abierto bajo la licencia SSPL; es la que se instala para prácticas y para muchos despliegues propios. La **Enterprise Advanced** agrega funciones comerciales como cifrado en reposo integrado, autenticación Kerberos/LDAP, auditoría y soporte oficial. **MongoDB Atlas** es el servicio administrado en la nube: el proveedor opera los servidores, las copias de seguridad, las actualizaciones y la seguridad, y el usuario solo se conecta; su nivel gratuito permite practicar sin costo. En local se trabaja con **Compass** (interfaz gráfica) y **mongosh** (shell), descritos en el capítulo 5; el modelo y las consultas son idénticos en local y en Atlas.

| Versión | Año | Aporte principal |
|---|---|---|
| 1.0 | 2009 | Primera versión estable; modelo documental |
| 3.0 / 3.2 | 2015 | Motor WiredTiger; concurrencia a nivel documento |
| 4.0 / 4.2 | 2018-2019 | Transacciones ACID multidocumento y en sharding |
| 5.0 | 2021 | Colecciones de series de tiempo |
| 6.0 | 2022 | Mejoras analíticas y de fragmentación |
| 7.0 | 2023 | Búsqueda vectorial en Atlas |
| 8.0 | 2024 | Rendimiento y escalabilidad |

# 4. JSON, BSON y tipos de datos

## 4.1 JSON: el lenguaje común de los datos

**JSON** (*JavaScript Object Notation*) es un formato de texto ligero para intercambiar datos, derivado de la sintaxis de objetos de JavaScript y estandarizado en la RFC 8259. Un valor JSON puede ser un objeto (colección de pares clave-valor entre llaves), un arreglo (lista ordenada entre corchetes), una cadena entre comillas dobles, un número, un booleano (`true`/`false`) o `null`.

Sin embargo, JSON nació como formato de **intercambio**, no de almacenamiento, y tiene limitaciones cuando se usa como modelo interno de una base de datos: todos los números son, en esencia, de punto flotante, sin distinguir enteros de 32 o 64 bits ni decimales exactos; no existe un tipo fecha, de modo que las fechas viajan como cadenas que cada aplicación interpreta a su manera; no hay tipo binario ni identificador único; y al ser texto, analizarlo en cada lectura cuesta procesamiento y no permite recorrer el documento saltando campos sin leerlos. MongoDB adoptó la *forma* de JSON —la que el programador ve y escribe— pero la implementa internamente con un formato binario propio: **BSON**.

## 4.2 BSON: JSON binario para almacenar y consultar

**BSON** (*Binary JSON*) es la representación binaria que MongoDB usa para almacenar documentos en disco y transmitirlos por la red. Cada documento BSON es una secuencia de elementos donde cada campo lleva un byte de tipo, el nombre del campo y el valor codificado; el documento completo declara su longitud total al inicio. Esta estructura aporta tres ventajas decisivas. Primera, **velocidad de recorrido**: como cada elemento conoce su tipo y tamaño, el motor puede saltar campos que no necesita sin decodificarlos, algo imposible en texto JSON. Segunda, **tipos ricos**: distingue enteros, decimales exactos, fechas, identificadores y binarios. Tercera, **eficiencia** al no convertir números a texto, aunque los nombres de campo se repiten en cada documento.

La relación práctica es sencilla: el programador trabaja con objetos que *parecen* JSON —en mongosh, en los controladores y en Compass—, y el motor los serializa a BSON al guardarlos y los deserializa al leerlos. Esa serialización es transparente, pero conocerla explica comportamientos observables: por qué un documento tiene límite de tamaño (16 MB), por qué el orden de los campos se conserva, o por qué `1`, `1.0` y `NumberLong(1)` pueden coexistir como valores numéricos de tipos distintos.

![Figura 3. De JSON a BSON: serialización binaria de un documento](imagenes/03-json-vs-bson.png)

*Figura 3. De JSON a BSON: serialización binaria de un documento (diagrama elaborado).*

## 4.3 Tipos de datos de BSON

La tabla resume los tipos esenciales, su representación en mongosh y su uso recomendado.

| Tipo BSON | Representación en mongosh | Uso recomendado |
|---|---|---|
| ObjectId | `ObjectId("665f...9c01")` | `_id` y referencias entre documentos |
| String | `"Mariana Torres"` | Nombres, correos, textos en UTF-8 |
| Int32 | `NumberInt(5)` | Cantidades pequeñas, existencias |
| Int64 | `NumberLong(9007199254740993)` | Contadores grandes, folios numéricos |
| Double | `1250.50` | Medidas aproximadas; evitar en dinero |
| Decimal128 | `NumberDecimal("1250.50")` | Precios y montos exactos |
| Boolean | `true` / `false` | Banderas: activo, disponible |
| ISODate | `ISODate("2026-12-10T17:30:00Z")` | Fechas y horas de pedidos, préstamos |
| Array | `["novela", "historia"]` | Listas: géneros, partidas, etiquetas |
| Subdocumento | `{ ciudad: "Tuxpan", cp: "92800" }` | Direcciones y objetos anidados |
| BinData | `BinData(0, "aGVsbG8=")` | Datos binarios pequeños: firmas, miniaturas |
| Null | `null` | Ausencia explícita de valor |
| Timestamp | `Timestamp(1733844600, 1)` | Uso interno de replicación; no confundir con fecha |

Algunos tipos merecen explicación adicional. **Decimal128** representa decimales con 34 dígitos de precisión y es el tipo correcto para dinero: el número `0.1` no tiene representación exacta en binario de punto flotante, y sumar precios con `Double` produce residuos como `1250.4999999`; con `NumberDecimal` la aritmética monetaria es exacta. **Int32 e Int64** importan cuando los valores superan el rango seguro de los números de JavaScript o cuando el controlador de otro lenguaje exige tipos precisos; en mongosh, un entero literal se guarda como Int32 si cabe, y conviene declarar `NumberLong` explícitamente para identificadores numéricos grandes. **BinData** guarda bytes pequeños (firmas, miniaturas); los archivos grandes van a GridFS o a un almacén de objetos, dejando solo la referencia. El **arreglo** y el **subdocumento** son la base del anidamiento, sin pasar de dos o tres niveles.

Un documento de producto que combina varios tipos sería:

```javascript
db.productos.insertOne({
  _id: ObjectId("665f1a2b3c4d5e6f7a8b9c10"),
  sku: "TEC-MEC-001",
  nombre: "Teclado mecánico",
  precio: NumberDecimal("899.00"),
  existencias: NumberInt(42),
  disponible: true,
  categorias: ["cómputo", "periféricos"],
  especificaciones: { switches: "rojos", conexion: "USB-C" },
  fechaAlta: ISODate("2026-11-02T09:00:00Z"),
  imagenMiniatura: null
})
```

## 4.4 ObjectId por dentro

El **ObjectId** es el tipo identificador por defecto de MongoDB: 12 bytes que se muestran como 24 caracteres hexadecimales. Su estructura interna explica sus propiedades:

| Bytes | Contenido | Propósito |
|---|---|---|
| 0-3 | Marca de tiempo Unix (segundos) | Orden aproximado por creación |
| 4-8 | Valor aleatorio por proceso | Distingue máquinas y procesos |
| 9-11 | Contador incremental | Distingue ObjectId del mismo segundo |

De esta composición se derivan ventajas prácticas. El ObjectId puede generarse **en el cliente**, sin ida y vuelta al servidor, porque la combinación de tiempo, aleatoriedad y contador hace la colisión prácticamente imposible; esto agiliza inserciones masivas y permite conocer el `_id` antes de guardar. Además, como comienza con la marca de tiempo, los ObjectId son **aproximadamente ordenables por fecha de creación**, y de ese campo puede extraerse el instante de generación con `ObjectId("...").getTimestamp()`.

## 4.5 Fechas, horas y zonas horarias

El tipo fecha de BSON, representado en mongosh como **ISODate**, almacena un instante preciso: milisegundos transcurridos desde la época Unix (1 de enero de 1970, 00:00 UTC), como entero de 64 bits. La consecuencia fundamental es que **MongoDB guarda siempre el instante en UTC** y no conserva la zona horaria de origen: `ISODate("2026-12-10T17:30:00Z")` y el mismo instante expresado en hora de la Ciudad de México son el mismo valor almacenado.

Guardando instantes UTC y convirtiendo solo al presentar, el orden cronológico es absoluto y los rangos de consulta, exactos.

```javascript
// Pedidos pagados del 10 de diciembre de 2026 (UTC)
db.pedidos.find({
  estado: "pagado",
  fecha: {
    $gte: ISODate("2026-12-10T00:00:00Z"),
    $lt:  ISODate("2026-12-11T00:00:00Z")
  }
})
```

Conviene no confundir `ISODate` con el tipo **Timestamp** de BSON, reservado al uso interno de la replicación y el *oplog*; para fechas de negocio se usa siempre `ISODate`. Tampoco deben guardarse fechas como cadenas de texto: una cadena no se puede comparar cronológicamente con fiabilidad, no admite operadores de fecha y obliga a convertir en cada consulta.

# 5. Arquitectura interna y topologías de despliegue

## 5.1 Componentes del ecosistema MongoDB

MongoDB es un conjunto de componentes con responsabilidades separadas.

| Componente | Función |
|---|---|
| `mongod` | Proceso servidor: almacena datos, ejecuta consultas, replica y fragmenta |
| `mongos` | Enrutador de consultas en clústeres fragmentados; no guarda datos de usuario |
| `mongosh` | Shell oficial en JavaScript para administrar y consultar |
| MongoDB Compass | Interfaz gráfica oficial para explorar, consultar y analizar esquemas |
| Controladores (*drivers*) | Bibliotecas por lenguaje (Node.js, Java, Python, C#...) para las aplicaciones |
| Archivos de configuración | `mongod.conf` en YAML: rutas, red, seguridad, replicación |

El corazón es **`mongod`**, el demonio servidor que escucha por defecto en el puerto 27017, mantiene los datos en disco mediante el motor de almacenamiento y atiende las operaciones de los clientes. **`mongos`** aparece solo en despliegues fragmentados: actúa como puerta de entrada única, consulta los metadatos de fragmentación y dirige cada operación al fragmento o fragmentos correspondientes, fusionando resultados cuando es necesario. Para el trabajo interactivo, **`mongosh`** es la consola oficial —sucesora de la antigua shell `mongo`— que permite ejecutar JavaScript y los métodos de la API de MongoDB, como los usados en los ejemplos de este documento.

La configuración de `mongod` se declara en un archivo YAML, típicamente `mongod.conf`, donde se indican la ruta de datos, la dirección y puerto de escucha, la activación de la autenticación y, en su caso, el nombre del replica set o el rol de fragmento. Un fragmento mínimo de ejemplo:

```yaml
storage:
  dbPath: /var/lib/mongodb
net:
  port: 27017
  bindIp: 127.0.0.1
security:
  authorization: enabled
```

## 5.2 WiredTiger por dentro: caché, journal y puntos de control

Desde la versión 3.2, el motor de almacenamiento por defecto es **WiredTiger**, presentado en el capítulo 3. Su trabajo es traducir las operaciones sobre documentos a lecturas y escrituras eficientes en disco, garantizando durabilidad. Tres mecanismos explican su comportamiento observable.

El primero es la **caché interna** (*WiredTiger cache*): una porción de la memoria RAM —por defecto, la mitad de la memoria disponible menos un gigabyte— donde el motor mantiene las páginas de datos e índices de uso reciente. Las lecturas se sirven desde caché siempre que es posible, y las escrituras modifican páginas en memoria que luego se vuelcan a disco en segundo plano.

El segundo mecanismo es el **journal**: un registro secuencial en disco donde se anota cada operación antes de confirmarla, de modo que si el servidor se apaga abruptamente, al reiniciar puede reproducir el journal y recuperar el estado consistente. El journal es la base de la durabilidad: una escritura confirmada con el nivel adecuado sobrevive a una caída del proceso o del equipo.

El tercer mecanismo son los **puntos de control** (*checkpoints*): cada **60 segundos**, WiredTiger vuelca a los archivos de datos una imagen consistente de todo lo modificado en caché. Gracias a ello, la recuperación tras un fallo solo necesita reproducir el journal posterior al último punto de control, lo que acorta el tiempo de arranque.

## 5.3 Topología standalone

La topología más simple es el servidor **standalone**: un único proceso `mongod` que atiende todas las lecturas y escrituras. Es la configuración de aprendizaje y desarrollo —la que se obtiene al instalar MongoDB en el equipo personal— y también puede bastar para aplicaciones pequeñas internas. No ofrece redundancia: si el proceso o la máquina fallan, el servicio se detiene, y su capacidad es la de un solo servidor; ningún sistema de producción serio debería operar así.

## 5.4 Replica set: alta disponibilidad

La topología recomendada para producción es el **replica set**: un grupo de procesos `mongod` —típicamente tres— que mantienen copias idénticas de los datos. Uno de ellos actúa como **primario** y recibe todas las escrituras; los demás son **secundarios**, que replican los cambios del primario de forma asíncrona leyendo su registro de operaciones (*oplog*) y pueden atender lecturas si la aplicación lo permite. Si el primario cae, los secundarios celebran una **elección** automática y uno asume como nuevo primario en segundos; el antiguo, al volver, se reincorpora como secundario.

![Figura 4. Arquitectura de MongoDB: replica set y clúster fragmentado](imagenes/04-arquitectura-mongodb.png)

*Figura 4. Arquitectura de MongoDB: replica set y clúster fragmentado (diagrama elaborado).*

El replica set aporta tres beneficios: **disponibilidad** ante fallos de un nodo, **durabilidad reforzada** —una escritura puede exigirse confirmada en la mayoría de nodos antes de responder al cliente, mediante *write concern*— y **escalabilidad de lectura**, repartiendo consultas entre secundarios cuando se acepta una posible ligera desactualización. Es, además, el requisito para las transacciones multidocumento y para las sesiones.

## 5.5 Clúster fragmentado: escalabilidad horizontal

Cuando el volumen de datos o la carga de escritura supera la capacidad de un replica set, se pasa al **clúster fragmentado** (*sharded cluster*), la materialización de la escalabilidad horizontal discutida en el capítulo 2. La colección se divide en rangos o cubetas según una **clave de fragmentación** (*shard key*) elegida por el diseñador —por ejemplo, el identificador del cliente en `pedidos`—, y cada subconjunto de documentos vive en un **fragmento** (*shard*), que a su vez es un replica set para no perder disponibilidad. Los **servidores de configuración** guardan qué rangos viven en cada fragmento y los procesos **`mongos`** dirigen cada consulta y fusionan resultados.

La elección de la clave de fragmentación es la decisión de diseño más delicada de un clúster: una clave con pocos valores distintos concentra la carga en un fragmento, y una clave monótona creciente, como una fecha, dirige todas las inserciones al mismo fragmento «caliente». Bien elegida, en cambio, la fragmentación permite crecer de forma casi lineal: agregar un fragmento y dejar que el balanceador redistribuya los datos aumenta la capacidad total sin detener el servicio.

## 5.6 Controladores y cadena de conexión

Las aplicaciones se conectan mediante controladores oficiales disponibles para los lenguajes principales: Node.js, Java, Python (PyMongo), C#, PHP, Go y otros. Todos comparten la misma **cadena de conexión** URI, cuyo formato estándar es:

```text
mongodb://usuario:contrasena@servidor1:27017,servidor2:27017/tienda?replicaSet=rs0
```

Para Atlas y conexiones con DNS semilla se usa el esquema `mongodb+srv://`, que descubre los nodos del clúster mediante registros DNS y activa TLS por defecto. El controlador mantiene un **conjunto de conexiones** (*connection pool*) reutilizables, serializa los objetos del lenguaje a BSON, reintenta operaciones ante fallos transitorios y, en un replica set, sigue los cambios de primario sin que la aplicación intervenga.

```javascript
const { MongoClient } = require("mongodb");

async function main() {
  const cliente = new MongoClient("mongodb://localhost:27017");
  await cliente.connect();
  const tienda = cliente.db("tienda");
  const disponibles = await tienda.collection("productos")
    .find({ disponible: true, existencias: { $gt: 0 } })
    .sort({ precio: 1 })
    .toArray();
  console.log(disponibles.length, "productos disponibles");
  await cliente.close();
}

main();
```

Con esto queda la base de la primera parte: *por qué* existe NoSQL, *cómo* representa los datos el modelo documental, *con qué tipos* trabaja BSON y *dónde* se ejecuta MongoDB; sobre ella se construirán consultas, índices, agregación y diseño de esquemas.


# 6. El modelo documental: cómo diseñar colecciones

Diseñar una base de datos documental no consiste en trasladar, tabla por tabla, un diagrama entidad-relación a colecciones equivalentes. Esa traducción automática produce con frecuencia un sistema que conserva los inconvenientes del modelo relacional —muchas consultas para reconstruir un objeto de negocio— sin aprovechar la ventaja principal del documento: agrupar en una sola unidad los datos que se leen, se escriben y evolucionan juntos. En MongoDB, la pregunta inicial no es «¿qué entidades existen?», sino «¿qué preguntas debe responder el sistema, con qué frecuencia, con qué volumen y con qué nivel de consistencia?». El diseño se orienta a los patrones de acceso. Primero se identifican las operaciones dominantes; después se decide qué información viaja dentro de cada documento y qué información permanece en otra colección, enlazada mediante una referencia.

Pensar en documentos significa pensar en agregados de negocio. Un pedido de una tienda en línea, por ejemplo, no es únicamente una fila con un identificador, una fecha y un total: es un objeto compuesto por el cliente que compra, los artículos adquiridos, las cantidades, los precios vigentes en el momento de la compra, la dirección de entrega, el método de pago resumido y el estado del envío. Cuando el usuario consulta el detalle de su pedido, la aplicación necesita casi siempre ese conjunto completo. Guardarlo como un solo documento permite recuperarlo con una lectura, sin reconstruirlo a partir de cinco o seis tablas. Lo mismo ocurre con la ficha de un libro en una biblioteca: título, autores, editorial, edición, temas, sinopsis y datos de catalogación forman una unidad natural de lectura. En cambio, los préstamos de ese libro constituyen un historial que crece sin límite y se consulta por separado; por tanto, no conviene incrustarlos indefinidamente dentro del documento del libro.

## 6.1. Embeber o referenciar: el criterio central

Embeber —también llamado incrustar— consiste en almacenar un subdocumento o un arreglo de subdocumentos dentro del documento principal. Referenciar consiste en guardar el identificador de un documento que vive en otra colección y recuperarlo cuando sea necesario, ya sea con una segunda consulta desde la aplicación o con la etapa `$lookup` del framework de agregación. Ninguna de las dos opciones es superior en abstracto; la elección depende de la cardinalidad, del tamaño, de la frecuencia de actualización y de la forma en que se consulta la información.

Conviene embeber cuando los datos secundarios pertenecen conceptualmente al documento principal, se consultan casi siempre junto con él, su cantidad es acotada y no necesitan una existencia independiente. La dirección de envío de un pedido es un ejemplo claro: pertenece a ese pedido, no se comparte con otros y debe conservarse tal como estaba cuando se realizó la compra, aunque el cliente cambie después su dirección habitual. Los artículos de un pedido también se embeben, porque su número suele ser moderado y porque el precio, el descuento y el nombre del producto deben quedar registrados como una fotografía histórica de la transacción. Si el producto cambia de precio al día siguiente, el pedido anterior no debe alterarse.

Conviene referenciar cuando la información relacionada es compartida por muchos documentos, crece sin un límite previsible, se actualiza con independencia o se consulta por sí misma. El catálogo de productos de la tienda se referencia desde los pedidos mediante el identificador del producto, pero el pedido conserva embebidos los datos históricos indispensables: nombre, precio unitario y cantidad. De manera análoga, en una biblioteca, cada préstamo referencia al usuario y al ejemplar prestado; el historial de préstamos no se incrusta en el usuario ni en el libro, porque puede crecer durante años y porque las consultas habituales —préstamos vencidos, préstamos por fecha, préstamos de un ejemplar— se realizan sobre la colección de préstamos como entidad propia.

![Comparación entre embeber y referenciar](imagenes/05-embeber-vs-referenciar.png)

*Figura 5. Embeber frente a referenciar: la decisión depende de la cardinalidad, el crecimiento y el patrón de acceso (diagrama elaborado).*

La tabla siguiente resume los criterios prácticos que deben revisarse antes de decidir.

| Criterio | Favorece embeber | Favorece referenciar |
|---|---|---|
| Cardinalidad | Uno a uno o uno a pocos | Uno a muchos sin límite o muchos a muchos |
| Crecimiento | Acotado y predecible | Continuo o impredecible |
| Lectura | Los datos se leen juntos casi siempre | Cada parte se consulta por separado |
| Actualización | Cambian junto con el documento principal | Cambian con independencia y frecuencia |
| Compartición | El dato pertenece a un solo documento | El mismo dato sirve a muchos documentos |
| Historia | Debe conservarse el valor del momento | Debe reflejarse siempre el valor actual |
| Tamaño | El documento permanece pequeño | El documento crecería demasiado |

## 6.2. Relaciones uno a uno, uno a muchos y muchos a muchos

En una relación uno a uno, como cliente y perfil de facturación, lo habitual es embeber el perfil dentro del cliente, salvo que el perfil contenga datos sensibles con controles de acceso distintos, sea muy grande o se consulte rara vez. Separarlo puede justificarse por seguridad o por rendimiento: si la colección de clientes se lee constantemente para listados breves, cargar también un perfil extenso en cada lectura desperdicia memoria y ancho de banda. La decisión, de nuevo, es de acceso y no de pureza conceptual.

En una relación uno a muchos acotada, como pedido y artículos, se embebe un arreglo de subdocumentos. En una relación uno a muchos no acotada, como cliente y pedidos o libro y préstamos, se crea una colección para el lado muchos y cada documento guarda la referencia al lado uno. Esta última opción facilita consultas como «pedidos de hoy ordenados por total» o «préstamos vencidos de esta semana» sin recorrer arreglos enormes dentro de documentos ajenos.

En una relación muchos a muchos, como productos y categorías, o libros y autores, existen varias alternativas. Si la relación es sencilla y una de las partes es pequeña, pueden embeberse los identificadores —e incluso algunos datos resumidos— dentro de la otra. Un producto puede guardar un arreglo con los identificadores y nombres de sus categorías, porque un producto pertenece a pocas categorías y la ficha del producto las muestra siempre. Un libro puede embeber a sus autores con nombre y rol, porque el número de autores es reducido. Sin embargo, si la relación tiene atributos propios que cambian —por ejemplo, el precio especial de un producto en cada sucursal, o el estado de cada ejemplar de un libro en cada biblioteca— conviene una colección intermedia o documentos independientes que representen esa relación con sus propios campos, índices y ciclo de vida.

## 6.3. Denormalización controlada

La denormalización consiste en duplicar deliberadamente algunos datos para evitar lecturas adicionales. En el modelo documental no es un defecto, sino una herramienta de diseño, siempre que sea controlada: se duplica poco, se sabe qué campos están duplicados, se conoce cuál es la fuente de verdad y existe una estrategia para actualizar las copias cuando cambian. Guardar en cada pedido el nombre y el correo del cliente permite mostrar listados administrativos sin consultar la colección de clientes; guardar en el producto el nombre de su categoría permite filtrar y presentar el catálogo con una sola lectura.

El riesgo aparece cuando se duplica información volátil en miles de documentos. Si el nombre de una categoría cambia y está copiado en cincuenta mil productos, habrá que actualizar cincuenta mil documentos o aceptar temporalmente datos inconsistentes. Por eso se denormalizan preferentemente datos estables, datos históricos —que por definición no deben cambiar— o datos cuya actualización masiva sea poco frecuente y pueda realizarse con una operación por lotes. La pregunta clave es: «si este dato cambia, ¿cuántos documentos debo tocar y qué ocurre mientras tanto?». Si la respuesta es incómoda, probablemente ese dato debe referenciarse y no copiarse.

## 6.4. Esquema flexible con validación

Que MongoDB permita documentos con estructuras distintas dentro de una misma colección no significa que el esquema deba ser caótico. La flexibilidad sirve para evolucionar: agregar un campo nuevo sin migrar toda la colección, representar variantes de un producto —un libro tiene ISBN y número de páginas; un artículo electrónico tiene voltaje y garantía— o registrar atributos opcionales. Pero una aplicación seria define un esquema esperado y lo hace cumplir en dos niveles: en el código de la aplicación y, como red de seguridad, en el servidor mediante validadores.

El validador `$jsonSchema` permite declarar tipos, campos requeridos, rangos, patrones y enumeraciones. Si un documento no cumple las reglas, la escritura puede rechazarse o solo registrarse, según el nivel y la acción de validación configurados. El siguiente ejemplo crea la colección de productos de la tienda con reglas básicas: nombre y precio obligatorios, precio no negativo, existencias enteras y categoría dentro de un conjunto permitido.

```javascript
const tienda = db.getSiblingDB("tienda");
tienda.createCollection("productos", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["nombre", "precio", "existencias", "categoria"],
      properties: {
        nombre: { bsonType: "string", minLength: 2, maxLength: 120 },
        precio: { bsonType: "number", minimum: 0 },
        existencias: { bsonType: "int", minimum: 0 },
        categoria: { enum: ["libros", "electronica", "hogar", "deportes"] },
        activo: { bsonType: "bool" }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

La validación no sustituye al buen diseño ni convierte a MongoDB en una base relacional: no comprueba llaves foráneas ni unicidad entre colecciones. Su función es impedir que errores de programación o cargas defectuosas introduzcan documentos imposibles —precios negativos, fechas como texto, campos esenciales ausentes— que después contaminan consultas e informes. Conviene empezar con reglas esenciales y endurecerlas conforme el modelo madura, porque un validador demasiado rígido puede bloquear evoluciones legítimas del negocio.

## 6.5. El límite de 16 MB y los patrones de diseño

Cada documento de MongoDB puede ocupar como máximo 16 megabytes en formato BSON. Lejos de ser un problema cotidiano, este límite funciona como una señal de diseño: si un documento se acerca a ese tamaño, casi con seguridad se está incrustando información que debería vivir en otra colección. Un arreglo que crece sin control —todos los préstamos de un libro, todos los movimientos de un producto, todos los mensajes de una conversación— terminará produciendo documentos enormes, lentos de leer, costosos de actualizar y finalmente imposibles de guardar. Además, cada actualización de un documento grande puede obligar a reescribirlo y a mantener índices sobre arreglos extensos.

Para evitarlo existen patrones conocidos. El patrón *bucket* agrupa mediciones o eventos en documentos por periodos: en lugar de un documento por cada lectura de inventario o por cada visita a un producto, se crea un documento por producto y día que contiene un arreglo de eventos y contadores resumidos. Esto reduce el número de documentos y acelera consultas por rango de fechas. El patrón *subset*, ya mencionado, conserva dentro del documento principal solo la parte más consultada de un conjunto grande, como las reseñas recientes de un producto, mientras el total permanece en otra colección. El patrón *computed* guarda resultados calculados —total de ventas del mes, promedio de calificaciones, número de préstamos activos— para no recalcularlos en cada lectura; a cambio, la aplicación debe mantenerlos actualizados cuando cambian los datos de origen. El patrón *outlier* trata por separado los casos excepcionales: la inmensa mayoría de los clientes tiene pocos pedidos embebidos en resumen, pero un cliente corporativo con miles de operaciones se marca con un indicador de desbordamiento y su historial se consulta siempre en la colección de pedidos.

La elección del patrón depende del patrón de acceso dominante. No se aplica un patrón por elegancia, sino porque una consulta frecuente lo exige o porque un crecimiento previsible lo impone. Diseñar bien es anticipar el volumen: una colección que funciona con cien documentos de prueba puede degradarse con un millón si cada documento contiene arreglos sin límite o si las consultas principales carecen de índices adecuados.

## 6.6. Nombrado de colecciones y campos

Un buen nombrado reduce errores y hace que las consultas se lean como frases del dominio. Se recomienda usar nombres de colección en minúsculas, en plural y sin espacios: `clientes`, `productos`, `pedidos`, `libros`, `prestamos`. Los campos deben ser descriptivos y consistentes: si en una colección la fecha se llama `fechaCreacion`, no debe llamarse `creadoEl` en otra ni `fecha` en una tercera cuando significa lo mismo. La consistencia importa más que la brevedad, aunque en documentos con millones de registros los nombres muy largos aumentan el tamaño almacenado, porque el nombre del campo se repite en cada documento. Un equilibrio razonable es usar nombres claros y moderados: `nombre`, `precio`, `existencias`, `fechaPedido`, `clienteId`.

Las referencias suelen nombrarse con el sufijo `Id`, como `clienteId` o `productoId`, para distinguirlas del subdocumento embebido. Si un pedido embebe un resumen del cliente, el campo puede llamarse `cliente` y contener un subdocumento; si solo guarda la referencia, debe llamarse `clienteId`. Esta convención comunica la estructura sin necesidad de abrir el documento. También conviene reservar `_id` para el identificador principal, decidir conscientemente si será un `ObjectId` generado por el sistema o una llave natural estable —como el ISBN de un libro o el código interno de un producto— y evitar llaves naturales que puedan cambiar, porque modificar un `_id` obliga en la práctica a borrar e insertar de nuevo el documento y a actualizar todas sus referencias.

En síntesis, el modelo documental premia a quien diseña desde las consultas: embeber lo que se lee junto y está acotado, referenciar lo que crece o se comparte, denormalizar con control y validar lo esencial. Con esa base, las operaciones de lectura y escritura resultan directas, como se muestra en el capítulo siguiente.

# 7. Operaciones CRUD con mongosh

CRUD resume las cuatro operaciones básicas sobre los datos: crear, leer, actualizar y eliminar. En MongoDB se realizan desde `mongosh`, la consola oficial, o desde los controladores de cada lenguaje, con una sintaxis prácticamente idéntica. Antes de operar conviene recordar una característica importante: las bases de datos y las colecciones se crean de forma implícita. Al ejecutar `use tienda` en la consola se selecciona esa base aunque todavía no exista, y al insertar el primer documento en `db.clientes` la colección aparece automáticamente. No hace falta un comando previo de creación, salvo cuando se desean opciones especiales como un validador, un tamaño fijo o una configuración de índices determinada. Lo mismo ocurre con `use biblioteca`: la base nacerá en el momento en que se guarde el primer libro, usuario o préstamo. Esta comodidad no debe confundirse con desorden; en un proyecto real se documentan las colecciones esperadas y se crean explícitamente aquellas que requieren validación.

## 7.1. Insertar documentos

`insertOne` guarda un documento y devuelve su identificador; si no se proporciona `_id`, MongoDB genera un `ObjectId` único. `insertMany` guarda varios documentos en una sola llamada, lo que reduce viajes de red y resulta ideal para cargar catálogos iniciales. Por defecto, `insertMany` es ordenado: si un documento falla, por ejemplo por repetir un `_id`, los siguientes no se insertan. Con la opción `ordered: false` continúa con el resto y reporta los errores al final, comportamiento útil en cargas masivas donde conviene avanzar y revisar después los rechazos.

```javascript
const tienda = db.getSiblingDB("tienda");
const cliente = tienda.clientes.insertOne({
  nombre: "Ana Martínez",
  correo: "ana@ejemplo.com",
  ciudad: "Veracruz",
  activo: true,
  fechaRegistro: new Date("2026-01-15T10:00:00Z"),
  direcciones: [{ calle: "Av. Central 120", ciudad: "Veracruz", cp: "91700" }]
});
tienda.productos.insertMany([
  { nombre: "Teclado mecánico", precio: 899, existencias: 25, categoria: "electronica", activo: true },
  { nombre: "Novela histórica", precio: 320, existencias: 40, categoria: "libros", activo: true },
  { nombre: "Lámpara de escritorio", precio: 450, existencias: 12, categoria: "hogar", activo: true }
], { ordered: false });
print(cliente.insertedId);
```

## 7.2. Leer con find, filtros y proyección

`find` devuelve un cursor con los documentos que cumplen un filtro; `findOne` devuelve el primero o `null`. El filtro es un documento de condiciones: igualdad directa, operadores como `$gt` o `$in`, y combinaciones lógicas. La proyección, segundo argumento, indica qué campos se desean recibir, lo que ahorra red y memoria cuando los documentos son grandes. En una proyección se incluye con `1` o se excluye con `0`, sin mezclar ambos criterios salvo para `_id`, que puede excluirse siempre.

```javascript
const disponibles = tienda.productos.find(
  { categoria: "electronica", existencias: { $gt: 0 }, activo: true },
  { nombre: 1, precio: 1, existencias: 1, _id: 0 }
).sort({ precio: 1 }).limit(10).toArray();
const unCliente = tienda.clientes.findOne(
  { correo: "ana@ejemplo.com" },
  { nombre: 1, ciudad: 1 }
);
printjson(disponibles);
printjson(unCliente);
```

El cursor permite recorrer resultados sin cargar todo en memoria; métodos como `sort`, `skip` y `limit` se encadenan antes de materializar. En aplicaciones conviene paginar siempre los listados y proyectar solo los campos necesarios, especialmente en catálogos con descripciones extensas o arreglos de reseñas.

## 7.3. Actualizar con operadores

Actualizar no significa reemplazar el documento completo, aunque `replaceOne` existe para ese caso. Lo habitual es modificar campos concretos con operadores: `$set` asigna valores, `$unset` elimina campos, `$inc` incrementa o decrementa números de forma atómica, `$push` agrega elementos a un arreglo, `$pull` los retira y `$addToSet` agrega solo si el elemento no existe. `updateOne` modifica el primer documento coincidente y `updateMany` todos los que cumplen el filtro. La opción `upsert: true` inserta el documento si no existe, útil para contadores o configuraciones.

```javascript
tienda.productos.updateOne(
  { nombre: "Teclado mecánico" },
  { $inc: { existencias: -1 }, $set: { ultimaVenta: new Date() } }
);
tienda.clientes.updateOne(
  { correo: "ana@ejemplo.com" },
  { $push: { direcciones: { calle: "Calle del Puerto 8", ciudad: "Veracruz", cp: "91710" } } }
);
tienda.productos.updateMany(
  { categoria: "libros" },
  { $mul: { precio: 1.05 } }
);
```

La atomicidad a nivel de documento es una garantía central: incrementar existencias y registrar la fecha de venta en la misma operación ocurre como un todo, sin estados intermedios visibles para otros lectores. Por eso el diseño del capítulo anterior importa tanto: lo que debe cambiar junto, vive junto. Cuando una operación de negocio abarca varios documentos —crear el pedido y descontar existencias de varios productos— puede recurrirse a transacciones multidocumento, disponibles en conjuntos de réplicas, aunque su uso debe reservarse para casos que realmente exigen atomicidad entre documentos, porque tienen costo de rendimiento.

## 7.4. Eliminar y baja lógica

`deleteOne` elimina el primer documento coincidente y `deleteMany` todos los que cumplen el filtro. Son operaciones definitivas: no existe una papelera integrada. Por ello, en sistemas reales se prefiere con frecuencia la baja lógica: marcar el documento con `activo: false` y una fecha de baja, excluyéndolo de las consultas habituales mediante filtros e índices parciales. Un producto descontinuado, un cliente que cierra su cuenta o un libro retirado del acervo conservan así su historial, indispensable para pedidos y préstamos pasados que los referencian. La eliminación física se reserva para datos temporales, registros de prueba o información que por obligación legal debe borrarse, y siempre con filtros precisos y respaldo previo. Un `deleteMany` con filtro vacío vacía la colección; conviene verificar antes con `countDocuments` cuántos documentos cumplen la condición.

## 7.5. Operaciones por lotes y findOneAndUpdate

`bulkWrite` agrupa inserciones, actualizaciones y eliminaciones en una sola petición, reduciendo la latencia cuando se procesan miles de cambios, como ajustar precios de un catálogo importado. Cada operación se describe como un documento con su tipo y parámetros, y el resultado resume cuántos documentos fueron insertados, modificados o eliminados.

Por su parte, `findOneAndUpdate` busca un documento, lo actualiza y lo devuelve en una sola operación atómica. Es la herramienta adecuada para apartar existencias, tomar el siguiente folio o procesar una cola de tareas sin condiciones de carrera: dos procesos simultáneos no obtendrán el mismo documento en el mismo estado. La opción `returnDocument: "after"` devuelve el documento ya modificado; con `"before"` devuelve el estado anterior. Existen variantes equivalentes `findOneAndReplace` y `findOneAndDelete`.

```javascript
const apartado = tienda.productos.findOneAndUpdate(
  { nombre: "Lámpara de escritorio", existencias: { $gt: 0 } },
  { $inc: { existencias: -1 } },
  { returnDocument: "after", projection: { nombre: 1, existencias: 1 } }
);
tienda.productos.bulkWrite([
  { updateOne: { filter: { nombre: "Novela histórica" }, update: { $inc: { existencias: 10 } } } },
  { insertOne: { document: { nombre: "Mochila urbana", precio: 650, existencias: 30, categoria: "deportes", activo: true } } }
]);
printjson(apartado);
```

Dominar CRUD con precisión —filtros exactos, proyecciones, operadores atómicos y bajas lógicas— es la base sobre la que se construyen las consultas avanzadas y los índices del siguiente capítulo.

# 8. Consultas avanzadas e índices

Las consultas de MongoDB se expresan como documentos de filtro que combinan condiciones sobre campos, subdocumentos y arreglos. Los operadores de comparación son `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in` y `$nin`; los lógicos, `$and`, `$or`, `$nor` y `$not`. Varias condiciones sobre campos distintos se entienden como un «y» implícito, mientras que `$or` permite alternativas, por ejemplo productos en oferta o con existencias críticas. También existen operadores de elemento como `$exists` y `$type`, útiles cuando el esquema ha evolucionado y algunos documentos antiguos carecen de un campo.

Para arreglos y subdocumentos se usa la notación de punto —`direccion.ciudad`, `articulos.productoId`— y el operador `$elemMatch`, que exige que un mismo elemento del arreglo cumpla todas las condiciones a la vez. Sin `$elemMatch`, un pedido podría coincidir porque un artículo es de electrónica y otro distinto supera cierto precio, aunque ningún artículo cumpla ambas cosas. Las expresiones regulares permiten búsquedas por patrón, como nombres que comienzan con una letra o correos de un dominio; conviene anclarlas al inicio con `^` y apoyarse en índices, porque una regex sin ancla obliga a revisar cada documento. Para búsqueda de texto libre existe el índice de texto, tratado más adelante.

```javascript
const tienda = db.getSiblingDB("tienda");
const pedidosGrandes = tienda.pedidos.find({
  estado: { $in: ["pagado", "enviado"] },
  total: { $gte: 1000 },
  articulos: { $elemMatch: { categoria: "electronica", precio: { $gte: 500 } } }
}).sort({ fechaPedido: -1 }).skip(20).limit(10).toArray();
const porNombre = tienda.productos.find({ nombre: /^Teclado/i }).toArray();
const totalActivos = tienda.productos.countDocuments({ activo: true });
printjson(pedidosGrandes);
print(totalActivos);
```

`sort` ordena por uno o varios campos, `skip` salta resultados y `limit` acota la página; `countDocuments` cuenta coincidencias sin traer los documentos. La paginación con `skip` se vuelve costosa en páginas muy profundas, porque el servidor recorre y descarta los documentos saltados; en listados grandes se prefiere paginar por rango, guardando el último valor ordenado —por ejemplo la fecha y el `_id`— y pidiendo los siguientes con una condición mayor que ese punto.

## 8.1. Índices: la diferencia entre buscar y escanear

Sin índice, MongoDB realiza un escaneo de colección: examina cada documento para comprobar si cumple el filtro. Con cien documentos es irrelevante; con un millón, cada consulta se vuelve lenta y consume procesador. Un índice es una estructura ordenada, normalmente un árbol B, que asocia valores de uno o varios campos con la ubicación de los documentos, permitiendo localizar coincidencias sin revisar toda la colección, igual que el índice alfabético de un libro evita leerlo completo. Todo índice acelera ciertas lecturas, pero ocupa espacio y encarece las escrituras, porque cada inserción y actualización debe mantenerlo. Por tanto, se indexa según las consultas reales, no por precaución indiscriminada.

![Funcionamiento de un índice](imagenes/06-indices.png)

*Figura 6. Un índice permite localizar documentos por valor sin escanear toda la colección (diagrama elaborado).*

Un índice simple cubre un campo, como `correo` en clientes o `categoria` en productos. Un índice compuesto cubre varios campos en un orden determinado y sirve para consultas que filtran por un prefijo de ese orden. Para diseñarlo se aplica la regla ESR: primero los campos de igualdad (*Equality*), después los de ordenación (*Sort*) y al final los de rango (*Range*). Si la consulta frecuente busca pedidos de un cliente, ordenados por fecha descendente, el índice adecuado es `{ clienteId: 1, fechaPedido: -1 }`. Si además se filtra por un rango de total, ese campo va después del de ordenación.

Existen índices especializados. El índice único impide valores repetidos y es la forma correcta de garantizar que no existan dos clientes con el mismo correo o dos libros con el mismo ISBN; debe crearse antes de que aparezcan duplicados, porque su creación falla si ya existen. El índice parcial solo incluye los documentos que cumplen una condición, por ejemplo productos activos, lo que reduce su tamaño cuando gran parte de la colección está dada de baja. El índice TTL elimina automáticamente documentos al vencer un plazo, ideal para sesiones, códigos temporales o registros de actividad con caducidad. El índice de texto permite buscar palabras en campos como nombre y descripción, con relevancia y soporte de idioma. El índice *multikey* se crea automáticamente cuando el campo indexado es un arreglo, generando una entrada por elemento; permite buscar pedidos que contengan cierto producto, pero un índice compuesto no puede incluir dos campos arreglo a la vez.

```javascript
tienda.clientes.createIndex({ correo: 1 }, { unique: true });
tienda.pedidos.createIndex({ clienteId: 1, fechaPedido: -1 });
tienda.productos.createIndex(
  { categoria: 1, precio: 1 },
  { partialFilterExpression: { activo: true } }
);
tienda.productos.createIndex({ nombre: "text", descripcion: "text" });
tienda.sesiones.createIndex({ creadaEn: 1 }, { expireAfterSeconds: 3600 });
```

## 8.2. Verificar con explain y mantener los índices

Crear índices a ciegas no basta: hay que comprobar que las consultas los usan. El método `explain("executionStats")` muestra el plan elegido, si hubo escaneo de colección (`COLLSCAN`) o búsqueda por índice (`IXSCAN`), cuántos documentos y llaves se examinaron y cuántos se devolvieron. Una consulta sana examina una cantidad cercana a la devuelta; si examina cien mil documentos para devolver diez, falta un índice o el existente no corresponde al filtro y al orden pedidos. Cuando el índice contiene todos los campos que la consulta necesita, MongoDB puede responder desde el propio índice sin abrir los documentos, lo que se conoce como consulta cubierta y es especialmente rápido.

El mantenimiento consiste en revisar periódicamente qué índices existen con `getIndexes`, cuáles se usan y cuáles sobran, porque un índice inútil solo consume disco y frena escrituras. También deben vigilarse el tamaño total de índices frente a la memoria disponible y el crecimiento de las colecciones. En producción, crear un índice sobre una colección grande se planifica con cuidado, ya que consume recursos mientras se construye. La disciplina es sencilla: cada consulta frecuente merece un índice pensado con la regla ESR, verificado con `explain` y revisado cuando cambian los patrones de acceso.

# 9. Framework de agregación

Cuando una consulta ya no consiste en recuperar documentos tal como están, sino en resumirlos, transformarlos o combinarlos, se utiliza el framework de agregación. Su idea central es el *pipeline* o tubería: una secuencia de etapas donde la salida de cada etapa alimenta a la siguiente, de forma parecida a una línea de producción. Cada etapa es un documento con un operador —`$match`, `$group`, `$sort`, `$project`— y el orden importa, porque filtrar temprano reduce el trabajo de las etapas posteriores. La agregación se ejecuta en el servidor, cerca de los datos, evitando traer miles de documentos a la aplicación para sumarlos en memoria.

![Etapas de un pipeline de agregación](imagenes/07-agregacion-pipeline.png)

*Figura 7. Pipeline de agregación: cada etapa transforma el flujo de documentos que recibe (diagrama elaborado).*

La etapa `$match` filtra documentos con la misma sintaxis de `find` y debe colocarse al principio siempre que sea posible, para aprovechar índices. `$group` agrupa por una llave y calcula acumuladores: `$sum` suma o cuenta, `$avg` promedia, `$min` y `$max` obtienen extremos, `$push` reúne valores en un arreglo y `$addToSet` reúne valores únicos. Con estas dos etapas se responden preguntas típicas de la tienda: ventas por categoría, ticket promedio por mes o número de pedidos por estado. En la biblioteca, préstamos por mes o libros más prestados se obtienen con el mismo patrón.

```javascript
const tienda = db.getSiblingDB("tienda");
const ventasPorCategoria = tienda.pedidos.aggregate([
  { $match: { estado: { $in: ["pagado", "enviado", "entregado"] } } },
  { $unwind: "$articulos" },
  { $group: {
      _id: "$articulos.categoria",
      ingresos: { $sum: { $multiply: ["$articulos.precio", "$articulos.cantidad"] } },
      unidades: { $sum: "$articulos.cantidad" },
      pedidos: { $addToSet: "$_id" }
  } },
  { $project: { _id: 0, categoria: "$_id", ingresos: 1, unidades: 1, pedidos: { $size: "$pedidos" } } },
  { $sort: { ingresos: -1 } }
]).toArray();
printjson(ventasPorCategoria);
```

En el ejemplo, `$unwind` descompone el arreglo de artículos: un pedido con tres artículos se convierte en tres documentos temporales, uno por artículo, lo que permite agrupar por categoría. Debe usarse con cuidado, porque multiplica el volumen intermedio; si el arreglo es grande, conviene filtrar antes y proyectar solo los campos necesarios. `$project` da forma a la salida: renombra campos, crea campos calculados y elimina los innecesarios. Para fechas existen operadores como `$year`, `$month`, `$dayOfMonth` y `$dateToString`, que permiten agrupar ventas por mes o préstamos por año sin manipular texto en la aplicación. También son frecuentes `$addFields` para agregar campos conservando los demás, `$sort` y `$limit` para rankings, y `$count` para contar resultados de una etapa.

La etapa `$lookup` realiza la unión con otra colección, equivalente a un *join* por la izquierda: por cada pedido busca el cliente cuyo `_id` coincide con `clienteId` y lo adjunta como arreglo. Es útil para informes que combinan datos referenciados, aunque su costo crece con el volumen; si una unión se necesita en cada lectura, probablemente parte de esos datos debió denormalizarse en el documento principal, como se explicó en el capítulo 6. La etapa `$facet` ejecuta varias sub-tuberías sobre el mismo conjunto y devuelve sus resultados juntos, ideal para pantallas de catálogo que muestran a la vez productos por categoría, rangos de precio y conteos por marca sin lanzar varias consultas.

En cuanto al rendimiento, las reglas prácticas son claras: colocar `$match` y `$sort` temprano para usar índices, proyectar solo los campos necesarios antes de etapas costosas como `$unwind` o `$lookup`, evitar agrupar sobre campos sin filtrar en colecciones enormes y revisar el plan con `explain`. Para resultados muy grandes puede escribirse la salida en otra colección con `$merge` o `$out`, por ejemplo un resumen diario de ventas que luego se consulta rápidamente. Bien usado, el framework convierte a la base de datos en una herramienta de análisis, no solo de almacenamiento.

# 10. Replicación y alta disponibilidad

Una base de datos en producción no puede depender de un solo servidor: si ese equipo falla, la tienda deja de vender y la biblioteca deja de registrar préstamos. La respuesta de MongoDB es el conjunto de réplicas o *replica set*: un grupo de nodos que mantienen copias idénticas de los datos. En condiciones normales, un nodo actúa como primario y recibe todas las escrituras; los demás son secundarios y replican los cambios. Si el primario cae, los secundarios eligen automáticamente un nuevo primario y el servicio continúa, con una interrupción breve durante la elección.

![Estructura de un replica set](imagenes/08-replica-set.png)

*Figura 8. Replica set con un primario y dos secundarios que replican mediante el oplog (diagrama elaborado).*

La replicación se basa en el *oplog*, un registro ordenado y con tamaño fijo de todas las operaciones de escritura aplicadas en el primario. Cada secundario lee ese registro de forma continua y reproduce las operaciones en su copia, manteniéndose al día con un retraso que normalmente es de milisegundos o pocos segundos. El oplog también permite recuperar un nodo que estuvo detenido: al volver, aplica las operaciones que le faltan, siempre que aún estén dentro de la ventana retenida; si estuvo fuera demasiado tiempo, debe resincronizarse copiando los datos desde otro miembro.

Los nodos se vigilan entre sí mediante mensajes periódicos llamados *heartbeat*. Cuando los secundarios dejan de recibir respuesta del primario, convocan una elección: un candidato solicita votos y necesita la mayoría de los miembros votantes para convertirse en primario. Por eso se recomienda un número impar de nodos, típicamente tres: con tres miembros, la mayoría es dos y el conjunto sigue operando aunque falle uno. La mayoría también protege contra el escenario de partición de red, en el que dos grupos aislados podrían creer ser el primario; solo el grupo con mayoría puede elegir primario y aceptar escrituras, evitando divergencias.

## 10.1. Write concern y read concern

La replicación obliga a decidir cuánta confirmación exige cada operación. El *write concern* indica cuántos nodos deben confirmar una escritura antes de responder al cliente. Con `w: 1` basta el primario: es rápido, pero si ese nodo cae antes de replicar, la escritura podría perderse. Con `w: "majority"` la escritura se confirma cuando la mayoría la ha aplicado, de modo que sobrevive a la caída del primario; es la opción recomendada para datos importantes como pedidos y pagos. La opción de diario (`j: true`) exige además que la escritura quede registrada en el diario en disco.

El *read concern* controla qué tan recientes y seguros son los datos leídos, y la preferencia de lectura decide desde qué nodo se lee. Leer del primario garantiza la versión más reciente; leer de secundarios reparte carga para informes y consultas tolerantes a un ligero retraso, como estadísticas de ventas o listados de la biblioteca. Combinar `w: "majority"` con lectura de mayoría ofrece garantías sólidas para operaciones críticas, a cambio de algo de latencia. La elección se hace por operación según su importancia: no todo necesita el máximo nivel, pero lo crítico debe pedirlo explícitamente.

```javascript
const tienda = db.getSiblingDB("tienda");
tienda.pedidos.insertOne(
  { clienteId: ObjectId("64b64c2f4f1a2b3c4d5e6f70"), total: 1249, estado: "pagado", fechaPedido: new Date() },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
);
const recientes = tienda.pedidos.find({ estado: "pagado" })
  .readConcern("majority")
  .readPref("primary")
  .sort({ fechaPedido: -1 })
  .limit(20)
  .toArray();
printjson(recientes);
```

## 10.2. Change streams y respaldo

Sobre el oplog se construyen los *change streams*, que permiten a una aplicación suscribirse a los cambios de una colección y reaccionar en tiempo real: actualizar un tablero cuando entra un pedido, invalidar una caché cuando cambia un precio o registrar auditoría cuando se modifica un préstamo. La suscripción puede filtrarse por tipo de operación y reanudarse tras una desconexión mediante un token, sin perder eventos. Requieren un replica set, incluso en entornos de desarrollo serios, porque dependen de ese registro de cambios.

Finalmente, la replicación no sustituye al respaldo. Una réplica reproduce también los errores: si alguien borra una colección o una aplicación corrompe datos, el daño se propaga a todos los nodos en segundos. Por ello se mantienen copias de seguridad periódicas, probadas mediante restauraciones reales, con retención suficiente para volver a un punto anterior al incidente. Herramientas como `mongodump` y `mongorestore` sirven para copias lógicas en entornos pequeños, mientras que en producción se emplean instantáneas del sistema de archivos o servicios gestionados con recuperación a un momento dado. Alta disponibilidad y respaldo responden a riesgos distintos: la primera mantiene el servicio en pie ante fallas de equipo; el segundo permite recuperar los datos ante errores humanos o corrupción. Un sistema documental bien operado necesita ambas, junto con monitoreo de retraso de replicación, elecciones y espacio en disco.


# 11. Sharding: fragmentación horizontal

## 11.1 El problema que resuelve

La replicación protege contra la caída de un nodo y permite escalar lecturas, pero cada miembro de un replica set guarda una copia completa de los datos. Si una tienda en línea acumula millones de pedidos, reseñas y eventos, una sola máquina puede quedarse sin capacidad de almacenamiento o de escritura, aunque se amplíe su hardware (escalado vertical). El **sharding** o fragmentación horizontal reparte una colección entre varios servidores, de modo que cada **shard** almacena solo un subconjunto de documentos y atiende parte de las operaciones. Es escalado horizontal: se crece añadiendo máquinas, no agrandando una.

Se habilita por base de datos y colección por colección: `categorias` puede quedar sin fragmentar mientras `pedidos` se reparte. Conviene empezar con un replica set bien indexado y fragmentar cuando volumen, escritura o latencia lo justifiquen; antes añade complejidad, después obliga a migrar bajo presión.

## 11.2 La shard key

El reparto depende de la **shard key**: el campo o campos cuyo valor determina en qué shard se guarda cada documento. Es la decisión de diseño más importante del clúster, porque condiciona el equilibrio de carga y la eficiencia de las consultas, y corregirla sobre una colección grande es costoso.

Una buena shard key tiene tres propiedades: **alta cardinalidad** (muchos valores distintos para poder dividir en muchos fragmentos; un campo `estado` con tres valores no sirve), **distribución uniforme de escritura** (que las inserciones no caigan siempre en el mismo shard) y **alineación con las consultas frecuentes** (que el filtro habitual incluya la clave).

El contraejemplo clásico es usar solo la fecha de creación o un identificador secuencial: como cada pedido nuevo tiene un valor mayor, todas las inserciones caen en el shard del rango más alto y los demás quedan ociosos; ese shard saturado es un *hotspot*. Las soluciones son la **clave compuesta**, por ejemplo `{ clienteId: 1, fechaPedido: 1 }`, que reparte por cliente y ordena por fecha dentro de cada cliente, o la **clave con hash**, que reparte de forma muy uniforme a cambio de perder consultas eficientes por rangos.

En una tienda, `clienteId` suele funcionar para `pedidos`, porque la consulta dominante es «pedidos de este cliente». Pero si un cliente corporativo genera el 40 % de los pedidos, concentrará carga; en una biblioteca, fragmentar préstamos por `sucursalId` fallaría si una sucursal domina. No hay clave universal: debe validarse con los patrones reales de acceso y crecimiento.

```javascript
// En mongosh, conectado a mongos como administrador
sh.enableSharding("tienda");
sh.shardCollection("tienda.pedidos", { clienteId: 1, fechaPedido: 1 });
// Alternativa uniforme: sh.shardCollection("tienda.eventos", { sesionId: "hashed" });
sh.status();
```

## 11.3 Chunks y balanceo

MongoDB agrupa rangos contiguos de la shard key en **chunks**. Cada chunk cubre un intervalo —por ejemplo, `clienteId` de 1000 a 1999— y reside en un shard. Cuando un chunk supera un tamaño umbral, se divide (*split*); cuando un shard acumula muchos más chunks que otros, el **balanceador** migra chunks completos hacia los menos cargados.

El balanceo no es instantáneo: migrar implica copiar documentos y sincronizarlos, consumiendo red y disco. Además, equilibra número de chunks, no carga: un rango de clientes muy activo cargará más su shard aunque tenga igual número de chunks. Por último, si millones de documentos comparten el mismo valor de shard key, forman un chunk **indivisible** (*jumbo*), porque no hay punto de corte dentro del mismo valor; la clave compuesta con fecha evita precisamente ese problema.

## 11.4 Config servers y mongos

Un *sharded cluster* tiene tres piezas. Los **shards** almacenan los datos y, en producción, cada uno es un replica set: el sharding reparte y la replicación protege cada fragmento. Los **config servers**, también un replica set, guardan los metadatos: colecciones fragmentadas, shard keys, chunks existentes y su ubicación; sin ellos nadie sabría dónde está cada documento. El **mongos** es el enrutador: la aplicación se conecta a él como si fuera un único servidor, y él consulta los metadatos, dirige cada operación al shard correspondiente y fusiona resultados cuando intervienen varios.

![Arquitectura de un clúster fragmentado de MongoDB](imagenes/09-sharded-cluster.png)

*Figura 9. Sharded cluster: la aplicación se conecta a mongos, que enruta según los config servers hacia los shards, cada uno un replica set (diagrama elaborado).*

## 11.5 Consultas dirigidas y dispersas

Si el filtro incluye la shard key o su prefijo, `mongos` sabe exactamente qué shard contiene los documentos: es una **consulta dirigida**, rápida y sin cargar a los demás. Buscar los pedidos de un cliente en una colección fragmentada por `clienteId` es el ejemplo típico. Si el filtro no la incluye —por ejemplo, pedidos por `estado: "enviado"`—, `mongos` debe preguntar a **todos** los shards y fusionar respuestas: es una consulta **dispersa** (*scatter-gather*), más costosa, cuya latencia marca el shard más lento.

Por eso modelo de consultas y shard key se diseñan juntos, y `explain()` debe usarse para verificar si una consulta se dirige o se dispersa antes de producción. Lo mismo aplica a actualizaciones y borrados, y explica una restricción importante: un índice único solo garantiza unicidad global si incluye la shard key como prefijo, porque cada shard solo ve sus documentos.

## 11.6 Sharding frente a replicación

Resuelven problemas distintos y se complementan. La replicación copia los mismos datos: aporta disponibilidad y lecturas desde secundarios, pero no aumenta almacenamiento ni escritura totales. El sharding reparte datos diferentes: aumenta ambas capacidades, pero por sí solo no protege contra la caída de un shard. Por eso en producción cada shard es un replica set.

| Aspecto | Replicación | Sharding |
|---|---|---|
| Problema principal | Disponibilidad y lecturas | Volumen y escritura |
| Datos por nodo | Copia completa | Un subconjunto |
| Complejidad | Moderada | Alta: mongos, config servers, balanceo |
| Cuándo adoptarlo | Casi siempre en producción | Cuando un replica set no basta |

La secuencia natural de crecimiento es: replica set bien dimensionado, optimización de modelo e índices, y solo después sharding con una clave diseñada desde los patrones reales de acceso.

# 12. Transacciones y consistencia

## 12.1 Atomicidad de un documento

En MongoDB, toda escritura sobre **un solo documento** es atómica: se aplica por completo o no se aplica, aunque modifique varios campos, arreglos y subdocumentos, y ningún lector observa un estado intermedio. La consecuencia de diseño es decisiva: si los datos que deben cambiar juntos viven en el mismo documento, no hace falta ninguna transacción adicional. Un pedido que incrusta líneas, dirección, estado e historial puede confirmarse así:

```javascript
db.pedidos.updateOne(
  { _id: ObjectId("665f1a2b3c4d5e6f7a8b9c01"), estado: "pendiente_pago" },
  { $set: { estado: "pagado", pagoConfirmadoEn: new Date() },
    $push: { historial: { estado: "pagado", fecha: new Date() } } }
);
```

El filtro incluye el estado esperado: si dos procesos intentan confirmar el mismo pedido, solo el primero coincide y actualiza; el segundo no modifica nada. Este patrón de actualización condicionada es una forma sencilla y eficaz de control de concurrencia. Cuando un diseño obliga constantemente a modificar varios documentos coordinados, conviene revisar primero el modelo antes de recurrir a transacciones.

## 12.2 Transacciones ACID multidocumento

Algunas operaciones abarcan inevitablemente varios documentos: vender un libro implica crear el pedido, descontar inventario y registrar el movimiento del cliente; un fallo a mitad dejaría el sistema incoherente. Para ello MongoDB ofrece **transacciones multidocumento** con garantías ACID sobre replica sets (desde la versión 4.0) y clústeres fragmentados (desde la 4.2). Se ejecutan dentro de una **sesión**, que debe pasarse a cada operación, y se confirman o revierten como una unidad:

```javascript
const session = db.getMongo().startSession();
try {
  session.startTransaction({
    readConcern: { level: "snapshot" },
    writeConcern: { w: "majority" }
  });
  const tienda = session.getDatabase("tienda");

  const descuento = tienda.libros.updateOne(
    { isbn: "978-84-376-0494-7", existencias: { $gte: 1 } },
    { $inc: { existencias: -1 } }, { session }
  );
  if (descuento.matchedCount === 0) throw new Error("Sin existencias");

  tienda.pedidos.insertOne({
    clienteId: ObjectId("665f1a2b3c4d5e6f7a8b9c02"),
    lineas: [{ isbn: "978-84-376-0494-7", cantidad: 1, precio: 349.00 }],
    total: 349.00, estado: "confirmado", fechaPedido: new Date()
  }, { session });

  session.commitTransaction();
} catch (error) {
  session.abortTransaction();
  print("Revertida: " + error.message);
} finally {
  session.endSession();
}
```

Detalles clave: olvidar pasar la sesión en una operación la deja fuera de la transacción; la condición `existencias: { $gte: 1 }` sigue siendo necesaria, porque la transacción no sustituye las reglas de negocio; `snapshot` da una vista consistente al inicio y `w: "majority"` exige reconocimiento de la mayoría del replica set. En aplicaciones reales se usa la API de conveniencia del controlador (p. ej., `session.withTransaction()`), que reintenta ante errores transitorios como conflictos de escritura, normales bajo concurrencia.

## 12.3 Costo y límites

Las transacciones consumen más recursos que una escritura simple: mantienen versiones anteriores, retienen bloqueos lógicos hasta confirmar, pueden entrar en conflicto entre sí y, en clústeres fragmentados, coordinan varios shards. Tienen además límites prácticos, como un tiempo máximo de vida por defecto de 60 segundos, y no están pensadas para importaciones masivas ni para esperar decisiones del usuario, sino para operaciones de negocio breves y delimitadas.

La recomendación es jerárquica: primero, modelar para que la atomicidad de documento resuelva la mayoría de casos; segundo, actualizaciones condicionadas; tercero, transacciones solo cuando varias entidades deben cambiar indivisiblemente y no pueden reunirse en un documento sin crear problemas peores, como arreglos sin límite.

## 12.4 Consistencia eventual

En un replica set las escrituras se aplican en el primario y se propagan a los secundarios. Leer de un secundario justo después de escribir puede no mostrar aún el cambio: es la **consistencia eventual**, en la que las réplicas convergen si cesan las escrituras. MongoDB permite regular este equilibrio: el **write concern** indica cuántos nodos deben reconocer una escritura (`w: "majority"` garantiza supervivencia ante la caída del primario, con algo más de latencia); el **read concern** indica qué versión puede leerse (`majority`, `snapshot`); y la **preferencia de lectura** decide entre primario, siempre actualizado, o secundarios, con más capacidad pero posible retraso.

La elección depende del caso: el catálogo público puede leerse de secundarios con segundos de retraso, pero el cliente que acaba de pagar debe ver su pago confirmado. Diseñar consistencia es decidir qué desactualización tolera cada pantalla y expresarlo explícitamente.

## 12.5 Integridad sin claves foráneas

MongoDB no ofrece claves foráneas entre colecciones, pero la integridad no desaparece: se desplaza al diseño y la aplicación, apoyados por el motor. Las estrategias combinables son: **incrustar** relaciones de composición (las líneas viven dentro del pedido y no quedan huérfanas); **validar en la aplicación** que la entidad referenciada existe, dentro de la transacción si es crítico; usar **validación de esquema** `$jsonSchema` para imponer tipos, obligatorios y rangos dentro del documento; ejecutar **reconciliaciones** periódicas que detecten referencias rotas; y preferir el **borrado lógico** (marcar inactivo) cuando otros documentos referencian al que se retira.

```javascript
db.createCollection("libros", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["isbn", "titulo", "precio", "existencias"],
    properties: {
      isbn: { bsonType: "string" },
      titulo: { bsonType: "string" },
      precio: { bsonType: "double", minimum: 0 },
      existencias: { bsonType: "int", minimum: 0 }
    }
  } },
  validationAction: "error"
});
```

En síntesis, MongoDB ofrece un espectro: atomicidad de documento por defecto, ACID multidocumento cuando se necesita y consistencia ajustable en sistemas distribuidos. La integridad se logra con modelo, validación y reglas verificables, sin pagar el costo máximo en operaciones que no lo requieren.

# 13. Seguridad en MongoDB

## 13.1 Principios

Ningún mecanismo protege un despliegue sin usuarios y expuesto a Internet; la mayoría de incidentes se deben a configuración descuidada. Tres principios ordenan la práctica: **mínimo privilegio**, **defensa en profundidad** (red, autenticación, autorización y cifrado se refuerzan) y **seguridad por defecto** (inicio restrictivo, accesos deliberados).

## 13.2 Autenticación SCRAM

La autenticación responde «¿quién eres?». El mecanismo estándar es **SCRAM** (variantes SHA-1 y SHA-256): la contraseña nunca viaja en texto plano y el servidor guarda solo una representación derivada con sal. En entornos corporativos puede delegarse la identidad mediante certificados X.509, LDAP o Kerberos en ediciones empresariales, o identidad federada en servicios gestionados. El criterio constante es identidades individuales y trazables, nunca cuentas compartidas, con credenciales en un gestor de secretos y no en el código.

```javascript
// Ejecutado por un administrador conectado a la base admin
db.getSiblingDB("admin").createUser({
  user: "app_tienda",
  pwd: passwordPrompt(),   // no queda visible ni en el historial
  roles: [{ role: "readWrite", db: "tienda" }]
});
```

El procedimiento seguro es crear primero un usuario administrador, activar después la autorización en el servidor y verificar que cada aplicación conecta con sus credenciales antes de cerrar el acceso anónimo.

## 13.3 Roles y autorización

La autorización responde «¿qué puedes hacer?» mediante **control de acceso basado en roles**: existen roles predefinidos (`read`, `readWrite`, `dbAdmin`, `userAdmin`, `clusterAdmin`, `backup`, `restore`) y pueden crearse roles personalizados por colección. La aplicación de la tienda necesita `readWrite` solo sobre su base; un proceso de reportes, solo `read`; el personal de soporte que consulta pedidos no debería borrar colecciones ni cambiar precios. Si una cuenta se compromete, el daño queda limitado a su ámbito. Deben separarse además cuentas humanas y de aplicación, y credenciales por entorno (desarrollo, pruebas, producción), para poder revocar o rotar sin detener el servicio.

## 13.4 Cifrado en tránsito y en reposo

El **cifrado en tránsito** protege con TLS la comunicación cliente-servidor y entre nodos; con verificación de certificados, la aplicación sabe que habla con el servidor auténtico. En MongoDB Atlas viene activado por defecto; en despliegues propios debe configurarse sin desactivar la verificación «para que funcione». El **cifrado en reposo** protege los archivos en disco ante robo o extravío de copias, a nivel de volumen o con el cifrado nativo de ediciones empresariales y servicios gestionados, con claves custodiadas por un KMS separadas de los datos: un disco cifrado cuya clave vive en el mismo disco no protege nada. Para campos especialmente sensibles existe además el cifrado a nivel de campo en el cliente, que cifra antes de llegar al servidor, a cambio de mayor complejidad en las consultas sobre esos campos.

## 13.5 Datos personales

Una tienda o biblioteca trata nombres, direcciones e historiales de compra o préstamo, protegidos también por la normativa de datos personales aplicable. Las prácticas técnicas que esta presupone son: **minimización** (recolectar solo lo necesario para una finalidad declarada), **seudonimización** en analítica cuando sea posible, **acceso restringido y registrado**, **retención limitada** con eliminación o anonimización de lo vencido, incluidos respaldos antiguos, y un plan de **respuesta a incidentes** definido antes de necesitarlo. Dos reglas concretas: las contraseñas se almacenan con funciones de derivación como bcrypt o Argon2 en la aplicación, nunca en texto plano; y los datos completos de tarjeta se delegan a una pasarela de pago certificada que devuelva un token. La base más segura es, en parte, la que no contiene lo que un atacante desearía robar.

## 13.6 Auditoría

La **auditoría** registra quién hizo qué y cuándo: inicios de sesión, cambios de usuarios y roles, de configuración y, según el nivel, operaciones sobre datos sensibles. Está disponible en MongoDB Enterprise y en servicios gestionados; en despliegues comunitarios, los registros del servidor y la aplicación, centralizados, cumplen una función equivalente. Su valor es detectar anomalías —accesos fallidos repetidos, conexiones inusuales— y reconstruir incidentes. Para ello los registros deben enviarse fuera del servidor auditado, conservarse un periodo definido y tener acceso restringido, pues pueden contener información sensible.

## 13.7 Lista de verificación

- Autenticación activada (SCRAM-SHA-256 o mecanismo corporativo), sin acceso anónimo.
- Administrador creado antes de activar la autorización; secretos en un gestor de secretos.
- Roles de mínimo privilegio por aplicación, proceso y persona; sin cuentas compartidas.
- Red restringida: solo interfaces internas o direcciones conocidas; nunca exposición abierta a Internet.
- TLS con verificación de certificados, cliente-servidor y entre nodos.
- Cifrado en reposo con claves separadas de los datos.
- Datos personales minimizados, retención definida, contraseñas y pagos delegados a mecanismos especializados.
- Auditoría y registros centralizados fuera del servidor, con alertas.
- Respaldos cifrados y probados, con acceso restringido.
- Actualizaciones regulares y revisión periódica de usuarios y roles.

Ninguna medida aislada hace seguro un sistema: es el conjunto, revisado periódicamente, lo que reduce el riesgo. La seguridad es un proceso continuo, no un estado alcanzado una vez.

# 14. Respaldo, monitoreo y rendimiento

## 14.1 Por qué respaldar

Un replica set protege contra la caída de un nodo, pero no contra un borrado accidental, una actualización errónea o un ataque: la replicación propaga el daño a todas las copias en segundos. El **respaldo** es una copia en un momento dado, almacenada separadamente, desde la que volver a un estado bueno. Su diseño se guía por dos objetivos del negocio: el **RPO**, cuánta pérdida de datos es tolerable (respaldar a diario implica perder hasta un día), y el **RTO**, cuánto puede tardar el servicio en volver. Una biblioteca puede tolerar horas de indisponibilidad; una tienda en temporada alta, mucho menos. Definirlos antes de elegir herramientas evita falsa seguridad y sobreinversión.

## 14.2 mongodump y mongorestore

`mongodump` exporta una base o colección a archivos BSON y `mongorestore` los recarga. Son adecuados para tamaños pequeños o medianos, migraciones y copias previas a operaciones riesgosas:

```bash
mongodump --uri="mongodb://app_tienda@servidor:27017/tienda?authSource=admin" \
          --collection=pedidos --archive=/respaldos/pedidos.gz --gzip

# Restaurar siempre primero en un entorno de pruebas
mongorestore --uri="mongodb://admin@pruebas:27017/?authSource=admin" \
             --archive=/respaldos/pedidos.gz --gzip --nsInclude="tienda.pedidos"
```

Precauciones esenciales: credenciales desde un gestor de secretos, no en scripts; respaldos cifrados, fuera del servidor de producción y con acceso restringido, porque contienen todos los datos; y, sobre todo, **probar la restauración periódicamente** en un entorno aislado, midiendo el tiempo frente al RTO. Un respaldo nunca restaurado es una hipótesis. Para bases grandes se prefieren instantáneas de almacenamiento o respaldo continuo, normalmente desde un secundario para no cargar al primario, registrando el punto temporal de la copia.

## 14.3 Respaldo en Atlas

En MongoDB Atlas el respaldo se configura por clúster, con instantáneas programadas y restauración a un punto en el tiempo dentro de una ventana de retención, lo que reduce el RPO de horas a minutos sin operar infraestructura propia. Aun así hay que activarlo explícitamente, elegir retención acorde con el RPO y la normativa, proteger la consola con autenticación multifactor y seguir probando restauraciones. La nube traslada la operación, no el criterio: la pregunta «¿podemos volver a ayer a las tres de la tarde, y en cuánto tiempo?» debe tener respuesta comprobada.

## 14.4 Monitoreo y métricas

El monitoreo vuelve la operación preventiva: observar tendencias y alertar antes de que los usuarios noten la degradación. MongoDB expone métricas mediante `serverStatus`, `db.stats()`, `mongostat` y `mongotop`, y las consolas gestionadas conservan histórico y alertas. Las métricas esenciales son: **operaciones por segundo** y **latencia**, que muestran carga y deterioro; **memoria y caché**, que indican si el conjunto de trabajo cabe en RAM o el disco se vuelve cuello de botella; **conexiones activas** y operaciones en cola, que señalan saturación; **retraso de replicación** de los secundarios, crítico para lecturas y disponibilidad; balanceo y carga por shard en clústeres fragmentados; y **espacio en disco** con su ritmo de crecimiento, que debe alertar con semanas de margen.

El monitoreo eficaz define **alertas accionables**: umbrales con significado, enviados a quien puede actuar y con contexto para diagnosticar. Una alerta que suena cada noche por un proceso normal termina ignorada, y una alerta ignorada crea falsa confianza.

## 14.5 Profiler y consultas lentas

El **profiler** registra en `system.profile` las operaciones que superan un umbral de duración, permitiendo identificar las consultas lentas reales con su filtro y cuántos documentos examinaron frente a cuántos devolvieron:

```javascript
db.setProfilingLevel(1, { slowms: 100 });
db.system.profile.find().sort({ millis: -1 }).limit(10)
  .forEach(op => print(op.ns, op.millis + " ms", JSON.stringify(op.command)));
db.setProfilingLevel(0);   // desactivar al terminar el análisis
```

El diagnóstico se completa con `explain("executionStats")`, que muestra si se usó un índice o se escaneó la colección completa y cuántas claves y documentos se examinaron. Examinar miles para devolver pocos indica un índice ausente o inadecuado. Si la tienda busca pedidos por cliente y fecha, el índice compuesto correcto es:

```javascript
db.pedidos.createIndex({ clienteId: 1, fechaPedido: -1 });
db.pedidos.find({ clienteId: ObjectId("665f1a2b3c4d5e6f7a8b9c02") })
  .sort({ fechaPedido: -1 }).limit(20).explain("executionStats");
```

Los índices tampoco son gratuitos: ocupan espacio y encarecen escrituras. Deben crearse desde consultas reales y medidas, verificarse con `explain` antes y después, y eliminar los no utilizados. En Atlas, el *Performance Advisor* propone índices a partir del patrón observado.

## 14.6 Rendimiento como disciplina continua

Una consulta rápida con diez mil pedidos puede tardar segundos con diez millones si escanea la colección. La disciplina es modelar desde las consultas, medir continuamente, corregir incrementalmente y planificar capacidad. Respaldar sin probar restauración es insuficiente; optimizar sin medir es adivinar.

# 15. Casos de uso del modelo documental

## 15.1 Cómo reconocer un buen caso de uso

El modelo documental destaca cuando los datos tienen estructura rica y variable, se leen y escriben como agregados completos y la aplicación evoluciona rápido. No es moda, sino ajuste entre forma de los datos, patrón de acceso y escala. Los casos siguientes son genéricos y frecuentes; la sección 15.7 examina el reverso.

![Casos de uso del modelo documental](imagenes/10-casos-de-uso.png)

*Figura 10. Casos de uso representativos del modelo documental y el rasgo que los hace adecuados (diagrama elaborado).*

## 15.2 Catálogo de comercio electrónico heterogéneo

En un catálogo, un libro tiene autor e ISBN; una prenda, tallas y colores; un electrodoméstico, voltaje y garantía; un producto digital puede no tener existencias ni envío. En un esquema relacional rígido esto obliga a una tabla enorme llena de nulos, a un esquema atributo-valor que complica las consultas o a una tabla por tipo que fragmenta el catálogo. En MongoDB cada producto es un documento con un núcleo común (nombre, precio, categoría, imágenes) y sus atributos específicos; la página del producto se obtiene en una lectura, se indexa lo que realmente se filtra (precio, categoría, marca) y un nuevo tipo de producto se incorpora sin migrar toda la tabla.

El mismo criterio aplica a los pedidos: incrustan líneas con nombre y precio **tal como eran al comprar**, porque el comprobante histórico no debe cambiar si mañana cambia el catálogo. Copiar el dato histórico es natural en documentos y más incómodo en esquemas normalizados.

## 15.3 Gestión de contenido

Artículos, galerías, eventos y guías de lectura tienen estructuras distintas y evolucionan: se añaden campos de posicionamiento, idiomas, estados de revisión o metadatos sin actualizar todo el contenido antiguo. Cada pieza es un agregado que se lee completo para mostrarse; la validación de esquema exige el núcleo obligatorio sin prohibir campos nuevos; las etiquetas como arreglo permiten consultar por etiqueta con un índice; y los comentarios recientes pueden incrustarse con límite, archivando los antiguos. Una biblioteca que publica novedades y reseñas encuentra el mismo ajuste: piezas variadas, leídas como unidad, editadas por un equipo que itera rápido.

## 15.4 IoT y series temporales

Sensores y medidores generan flujos continuos de mediciones con marca de tiempo; las consultas típicas son por dispositivo y rango temporal («media por hora de este sensor en la última semana»). MongoDB ofrece **colecciones de series temporales**, optimizadas y comprimidas para este patrón. Incluso sin ellas, cada medición o lote es un documento con dispositivo, tiempo y valores variables según el sensor. El patrón de agrupamiento —un documento por dispositivo y hora con un arreglo de lecturas— reduce documentos y mejora compresión. Lo decisivo es indexar por dispositivo y tiempo, y definir retención que elimine o resuma lo antiguo, porque en IoT el crecimiento sin límite es la norma.

## 15.5 Perfiles de usuario y sesiones

Un perfil moderno incluye datos básicos, preferencias, direcciones, métodos de pago tokenizados, dispositivos y configuración de notificaciones: se lee junto al iniciar sesión y cambia por partes. Como documento, se carga en una operación y se actualiza una preferencia sin tocar el resto. Las sesiones son el caso afín: documentos con usuario, creación, expiración y contexto variable, donde los **índices TTL** eliminan automáticamente lo vencido sin procesos de limpieza. Ambos comparten el rasgo decisivo: agregados centrados en una identidad, flexibles y accedidos por clave.

## 15.6 Analítica en tiempo real

Los paneles operativos —ventas de la última hora, existencias críticas, actividad por sucursal— consultan datos recientes con baja latencia sobre lo que la aplicación está escribiendo. El marco de **agregación** expresa estas consultas como tuberías de etapas ejecutadas en el servidor:

```javascript
db.pedidos.aggregate([
  { $match: {
      fechaPedido: { $gte: new Date(Date.now() - 24 * 60 * 60 * 1000) },
      estado: { $in: ["pagado", "enviado", "entregado"] } } },
  { $unwind: "$lineas" },
  { $group: { _id: "$lineas.categoria",
      ingresos: { $sum: { $multiply: ["$lineas.precio", "$lineas.cantidad"] } },
      unidades: { $sum: "$lineas.cantidad" } } },
  { $sort: { ingresos: -1 } }
]);
```

Vistas materializadas, colecciones de resumen y lectura desde secundarios sostienen paneles casi en tiempo real sin castigar la operación. Para explorar años de datos con consultas ad hoc complejas, en cambio, un almacén analítico columnar puede ser más apropiado, alimentado desde MongoDB.

## 15.7 Cuándo no usar MongoDB

Conviene otra tecnología, típicamente relacional, cuando: los datos son **muy relacionales** y las consultas cruzan muchas entidades de forma imprevista, naturales en SQL y difíciles en agregados pensados para patrones conocidos; la **integridad referencial estricta** es el corazón del sistema, como en contabilidad formal, donde claves foráneas y restricciones del motor aportan garantías que habría que reconstruir en la aplicación; el volumen es **pequeño y estable** y el equipo ya domina SQL, sin necesidad que justifique aprender otra tecnología; se requiere **analítica histórica compleja** a gran escala, mejor servida por motores columnares; o el ecosistema de herramientas e integraciones gira en torno a SQL.

Muchas arquitecturas combinan ambos: núcleo financiero relacional y catálogo o perfiles documentales. La decisión es qué modelo se ajusta a cada parte del problema, no una identidad «SQL o NoSQL».

## 15.8 Comparativa SQL frente a MongoDB

| Aspecto | Relacional (SQL) | MongoDB (documental) |
|---|---|---|
| Unidad de datos | Filas con columnas fijas | Documentos BSON variables |
| Esquema | Rígido, previo a insertar | Flexible, validación opcional |
| Relaciones | Claves foráneas y *joins* | Incrustación, referencias, `$lookup` |
| Transacciones | ACID maduras | Atomicidad por documento; ACID multidocumento |
| Integridad | Impuesta por el motor | Validación y lógica de aplicación |
| Escalado horizontal | Posible, más complejo | Sharding nativo |
| Consultas típicas | Ad hoc entre entidades | Por agregado, patrones conocidos |
| Evolución | Migraciones planificadas | Documentos nuevos conviven con antiguos |
| Casos fuertes | Finanzas, reportes relacionales | Catálogos, contenido, perfiles, IoT |

En síntesis, el modelo documental conviene cuando hay agregados naturales, estructura variable y acceso por patrones conocidos; es discutible cuando el problema es esencialmente relacional y las consultas imprevisibles.

# 16. Errores comunes y buenas prácticas

**Modelar como tabla relacional.** Trasladar el esquema normalizado tal cual —referencias para todo y uniones reconstruidas en la aplicación— renuncia a la ventaja documental y puede rendir peor que el original. La buena práctica es **modelar desde las consultas**: enumerar qué preguntas responde el sistema, con qué frecuencia y latencia, y diseñar documentos que las resuelvan con pocas lecturas. Referenciar sigue siendo correcto para entidades independientes, pero debe justificarse por el acceso, no por reflejo.

**Arreglos sin límite.** Incrustar todos los comentarios, movimientos o pedidos de un cliente hace crecer el documento hacia el límite de 16 MB, encarece lecturas y escrituras y crea contención. Deben ponerse límites explícitos: incrustar lo reciente (patrón de subconjunto), agrupar por intervalos y dar colección propia a historiales indefinidos. Pregunta de diseño útil: «¿tamaño máximo de este arreglo en cinco años?»; si es «miles» o «no sé», merece colección separada.

**Índices ignorados o excesivos.** Sin índices, las consultas frecuentes escanean la colección; con un índice por campo, cada escritura se encarece y la memoria se desperdicia. Cada consulta importante debe tener índice verificado con `explain`, los compuestos deben ordenarse por igualdad, ordenación y rangos, y los no utilizados deben eliminarse periódicamente.

**Duplicar sin plan.** Copiar el nombre del cliente en el pedido ahorra lecturas, pero exige decidir qué pasa si el original cambia. Cada dato duplicado debe clasificarse como **histórico** (no se actualiza nunca, como el precio pagado) o **derivado** (se sincroniza en la aplicación, por lotes o con flujos de cambio), y documentarse. Sin esa decisión aparecen inconsistencias silenciosas difíciles de detectar.

**Transacciones para todo o para nada.** Envolver cada operación en una transacción paga costos innecesarios; negarse a usarlas cuando varias entidades cambian juntas deja la coherencia a la suerte. La jerarquía del capítulo 12 —documento, actualización condicionada, transacción breve— con reintentos del controlador y sin operaciones externas lentas dentro, es la práctica correcta.

**Descuidar seguridad y respaldos.** Desplegar sin autenticación, expuesto a Internet y sin restauraciones probadas sigue causando incidentes, también en entornos de pruebas con datos reales copiados. La lista del capítulo 13 y la disciplina del 14 deben aplicarse desde el primer despliegue; en servicios gestionados casi todo viene configurado o se activa en pocos pasos.

**Fragmentar demasiado pronto o con mala clave.** El sharding prematuro añade piezas y restricciones a sistemas que un replica set atendería años; una clave monótona o de baja cardinalidad crea *hotspots* y chunks indivisibles. Debe escalarse por etapas medidas y ensayar el clúster con datos representativos antes de migrar producción.

**Confundir flexibilidad con ausencia de esquema.** Sin validación, un error inserta precios como texto o fechas con formatos distintos y el daño se descubre meses después. La práctica correcta combina `$jsonSchema` para el núcleo obligatorio, nombres consistentes, campo de versión del documento y código que tolere estructuras antiguas y nuevas durante las transiciones.

# 17. Conclusiones

## 17.1 Síntesis

Este documento recorrió los fundamentos del modelo documental y su realización en MongoDB, de los documentos BSON a la operación de clústeres fragmentados. La idea que atraviesa todos los capítulos es que **el diseño de datos debe seguir al patrón de acceso**: cuando los documentos son los agregados que la aplicación realmente lee y escribe, se obtienen código más simple, lecturas en una operación y atomicidad natural; cuando el modelo ignora las consultas, ningún hardware compensa del todo el desajuste.

MongoDB no es una base «sin reglas», sino con reglas expresadas de otro modo: validación de esquema en lugar de columnas rígidas, incrustación y referencias con criterio en lugar de claves foráneas universales, atomicidad de documento y ACID multidocumento cuando el negocio lo exige, y consistencia ajustable en sistemas distribuidos. La replicación aporta disponibilidad; el sharding, con buena shard key y necesidad medida, escala horizontal; y seguridad, respaldo probado, monitoreo y análisis de consultas lentas convierten un prototipo en un sistema operable con confianza. Los casos de uso —catálogos heterogéneos, contenido, IoT, perfiles, analítica operativa— comparten agregados naturales y acceso conocido, y reconocer cuándo una base relacional o analítica sirve mejor forma parte de la misma competencia: elegir por el problema, no por la tendencia, combinando tecnologías si cada una aporta lo suyo.

## 17.2 Trabajo futuro

Conviene practicar con despliegues reales: simular la caída de un nodo en un replica set, montar un clúster fragmentado de laboratorio con distintas shard keys, y ejercitar restauraciones hasta volverlas rutina. También merecen estudio la búsqueda de texto y vectorial, los flujos de cambio y los patrones avanzados de modelado, midiendo su efecto en proyectos propios.

Dominar el modelo documental no es memorizar comandos, sino interiorizar una forma de pensar: agregados antes que tablas, consultas antes que esquemas, medición antes que intuición y operación responsable antes que despliegue apresurado.

# Glosario

| Término | Definición |
|---|---|
| Agregado | Datos relacionados que se leen y escriben como unidad; suele ser un documento con subdocumentos. |
| Atomicidad | Una operación se aplica por completo o no se aplica, sin estados intermedios. |
| Balanceador | Proceso que migra chunks entre shards para equilibrar los datos. |
| Chunk | Rango contiguo de la shard key ubicado en un shard; unidad de migración. |
| Config server | Nodo con los metadatos del clúster fragmentado. |
| Consistencia eventual | Las réplicas convergen tras una ventana con posibles lecturas desactualizadas. |
| Documento | Unidad básica en MongoDB: campos y valores, con anidamiento y arreglos. |
| Hotspot | Nodo que concentra carga desproporcionada, a menudo por mala shard key. |
| Índice TTL | Elimina documentos al vencer su expiración; útil en sesiones. |
| mongos | Enrutador que dirige operaciones a los shards correspondientes. |
| Profiler | Registra operaciones lentas para su análisis. |
| Replica set | Nodos con copias de los mismos datos: un primario y secundarios. |
| SCRAM | Autenticación estándar de MongoDB sin enviar la contraseña en claro. |
| Shard key | Campo(s) que determinan en qué shard va cada documento. |
| Sharding | Fragmentación horizontal de una colección entre varios shards. |
| Transacción ACID | Operaciones confirmadas o revertidas como unidad indivisible. |
| Write concern | Confirmación exigida a una escritura, p. ej., mayoría del replica set. |

# Referencias

Banker, K., Bakkum, P., Verch, S., Garrett, D., & Hawkins, T. (2016). *MongoDB in action* (2nd ed.). Manning Publications.

Chodorow, K. (2013). *MongoDB: The definitive guide* (2nd ed.). O'Reilly Media.

Kleppmann, M. (2017). *Designing data-intensive applications*. O'Reilly Media.

MongoDB, Inc. (s. f.). *MongoDB manual*. https://www.mongodb.com/docs/manual/

MongoDB, Inc. (s. f.). *Sharding*. En *MongoDB manual*. https://www.mongodb.com/docs/manual/sharding/

MongoDB, Inc. (s. f.). *Transactions*. En *MongoDB manual*. https://www.mongodb.com/docs/manual/core/transactions/

MongoDB, Inc. (s. f.). *Security*. En *MongoDB manual*. https://www.mongodb.com/docs/manual/security/

Sadalage, P. J., & Fowler, M. (2013). *NoSQL distilled*. Addison-Wesley.


---

# Enlace al repositorio de GitHub

**[ ESPACIO MARCADO — PEGAR AQUÍ LA URL DEL REPOSITORIO DE GITHUB ]**

Instrucciones breves para crear el repositorio y obtener la URL que se entrega en Classroom:

1. Entrar a github.com e iniciar sesión o crear una cuenta.
2. Crear un repositorio nuevo con **New repository**, con un nombre sin espacios, por ejemplo `fundamentos-arquitectura-modelo-documental-mongodb`, y dejarlo en **Public** para que el docente pueda abrirlo.
3. No marcar la opción de crear un README automático, porque el archivo principal de esta actividad ya es el documento Markdown.
4. Usar **uploading an existing file** y subir el archivo `.md` de esta actividad junto con la carpeta `imagenes` completa, conservando ese nombre de carpeta para que las rutas relativas de las figuras funcionen.
5. Confirmar con **Commit changes**.
6. Copiar la dirección del repositorio, con la forma `https://github.com/usuario/nombre-del-repositorio`, pegarla en el espacio marcado de arriba y entregarla en la actividad de Classroom junto con el archivo Markdown y su versión en PDF.

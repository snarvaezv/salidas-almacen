# Salidas de Almacén · prototipo 0.2

App para reemplazar el talonario físico de salidas del almacén de obra, pensada como una extensión de SAO (usa la paleta de la web de SAO sobre fondo blanco: verde lima `#86bc25` para resaltar y morado `#221543` solo en textos y líneas; no es un producto oficial de SAO).
Un solo `index.html` que funciona en el iPhone, guarda primero en el celular y sincroniza con un Google Sheet a través de un Apps Script.

## Cómo funciona

1. **Otorgar** (maestros, SISO, residente, director): se llena como el talonario: para qué trabajo, materiales (cantidad, unidad, material), quién recoge y una nota. Sale un número como `M1-1210-3` que se puede mandar por WhatsApp.
2. **Visto bueno** (residente o director): solo para quien tenga marcado "necesita visto bueno". Por defecto los maestros autorizan sus propias salidas y el SISO necesita visto bueno; el residente o el administrador lo cambian por persona.
3. **Almacén** (almacenista): las salidas autorizadas le llegan solas cada 15 segundos con sonido, vibración y la marca "Nueva", mientras la app esté abierta. Escribe lo que de verdad entregó (puede ser menos) o cierra la salida si no hay material. En "Para SAO" ve las entregas agrupadas por actividad con los totales y marca varias como imputadas con un solo consecutivo.
4. **Consolidado** (residente, director, almacenista, costos, administrador): lista con filtros y vistas de por imputar, imputadas (por consecutivo SAO), totales por actividad y por material (entregado y por entregar). Cada vista se copia o descarga en CSV con `;` para el Excel en español.
5. **Comentarios** en cada salida. Residente, director, almacenista y costos pueden **corregir la actividad**; el cambio queda anotado.
6. **Equipo y administración**: el residente y el director manejan a maestros, SISO y almacenistas. Costos y el administrador manejan a todos (también eliminan personas), los centros de costo y las actividades (se pueden pegar desde SAO).

Estados: Por autorizar → Autorizada → Entregada → Imputada SAO. También Rechazada (incluye "sin material") y Anulada. Los maestros y el SISO ven nombres más sencillos: Esperando visto bueno, Lista para recoger, Entregada.

**Actividad sin código.** Si el maestro no encuentra el trabajo en la lista, lo escribe. La salida queda sin código de SAO (y a veces sin centro de costo) y se marca en rojo en "Para SAO". No se puede imputar hasta que el almacén, el residente o costos la corrijan.

## Modo demostración

Si no hay conexión configurada, la app abre en modo demostración con datos de ejemplo (clave 1234 para todos). Las mismas reglas del Apps Script corren dentro de la app, así que lo que pase ahí es lo mismo que pasará con la hoja real. En el menú está "Simular que no hay señal" para probar que nada se pierde.

## Instalar el Apps Script

Las instrucciones paso a paso están al inicio de `apps-script/Code.gs`. Resumen: Sheet nuevo → Extensiones → Apps Script → pegar → escribir `ADMIN_CLAVE` → ejecutar `instalar()` → borrar la clave → Implementar como aplicación web (Ejecutar como: Yo; Acceso: Cualquier usuario) → pegar la dirección `/exec` en la app (Salir de la demostración → Conexión).

`Code.gs` se guarda en el PC, **no** en el repositorio público.

## Estructura de la hoja

Todas las columnas van como texto, menos `cant` y `cant_ent`. Las columnas solo se pueden **agregar al final**; si se mueven, el script avisa y no guarda.

| Hoja | Columnas |
|---|---|
| Personas | id, codigo, nombre, rol, clave_hash, admin, visto_bueno, activo, act, act_por |
| Salidas | id, numero, fecha, creador_id, creador, centro, actividad_cod, actividad, recibe, nota, estado, autorizo, f_autorizo, motivo, entrego, f_entrego, obs_entrega, imputo, f_imputo, sao, act, act_por |
| Items | id, salida_id, numero, material, unidad, cant, cant_ent, obs |
| Comentarios | id, salida_id, numero, fecha, persona, texto |
| Actividades | codigo, nombre, centro, activa |
| Centros | codigo, nombre, activo |
| Registro | fecha, aid, persona, accion, numero, detalle |

- `clave_hash`: la clave cifrada (SHA-256). La clave real nunca queda escrita.
- `act`: hora del último cambio (UTC); sirve para que cada celular baje solo lo nuevo.
- `SI` / `NO` en las columnas de sí o no.
- `Registro` guarda cada acción con quién la hizo; también evita que una acción reenviada se aplique dos veces.

## Roles

| Rol | Pantallas | Puede |
|---|---|---|
| Maestro, SISO | Nueva, Mis salidas (pantalla sencilla, sin códigos) | Otorgar y ver sus salidas |
| Residente, Director | Nueva, Mis salidas, Autorizar, Consolidado, Equipo | Otorgar, autorizar o rechazar, corregir actividad, consolidados, crear y cambiar maestros, SISO y almacenistas |
| Almacenista | Almacén, Consolidado | Entregar, cerrar por falta de material, imputar en SAO (una o varias), corregir actividad, consolidados. No maneja personas |
| Costos, Administrador | Consolidado, Admin | Acceso completo: imputar, corregir, consolidados, personas (crear, cambiar rol, eliminar), centros de costo y actividades |

- Costos y el administrador no otorgan, autorizan ni entregan salidas: así quien controla no es el mismo que mueve material. Si lo quieres distinto, se cambia en `PERMISOS` (al inicio del núcleo, igual en `index.html` y `Code.gs`).
- La marca "darle también permisos de administrador" se le puede dar a cualquier otro rol.
- Siempre tiene que quedar al menos un administrador activo, y nadie se puede eliminar ni desactivar a sí mismo.

## Seguridad

- Cada persona entra con su código y una clave de 4 a 8 números. Después de 5 intentos fallidos, ese código queda bloqueado 10 minutos.
- El servidor revisa permisos y estados en cada acción; la app no puede saltárselos.
- Sin claves ni datos personales en el repositorio.

## Publicar en GitHub Pages

Subir `index.html`, `manifest.webmanifest`, `sw.js` y los íconos a un repositorio (por ejemplo `salidas-almacen`), activar Pages y abrir en Safari → Compartir → Agregar a inicio. Cuando cambies `index.html`, cambia también `VERSION` en `sw.js`.

## Notas de la 0.2

- La hoja no cambia de columnas: si ya montaste la 0.1, solo pega el nuevo `Code.gs` y publica una nueva versión de la implementación.
- "Tiempo real" quiere decir que el celular del almacén pregunta cada 15 segundos mientras la app está abierta. Apps Script no puede mandar notificaciones con la app cerrada; para eso haría falta otro servicio.
- Ese ritmo de consultas usa más cuota de Apps Script. Si la hoja se pone lenta, se sube el intervalo en `app` (buscar "cada 15 segundos").

## Notas de la 0.3.2

- **Centros de costo = obras de SAO.** En Ambarte: 070987 Torre 1 + Torre 2 y 070988 Gastos generales.
- **Cargar actividades desde el presupuesto de SAO:** en Admin → Actividades se arrastra (o se escoge) el Excel "Consultas por niveles" de la obra. La app saca el código de obra del título y asigna cada actividad a ese centro. Los capítulos (filas sin unidad) no se cargan.
- **Centros nuevos (Urbanismo, Torre 3…):** si el presupuesto es de una obra que todavía no es centro de costo, la app la crea **inactiva**. Nadie puede hacer salidas a ese centro hasta que el administrador o costos lo active en Admin → Centros de costo.
- **Centro ya escogido:** la salida nueva trae marcado el centro que más usa la persona (o, si es nueva, el de código menor: 070987). Se puede cambiar.

## Notas de la 0.3.1

- **Corregido:** en los buscadores que se actualizan mientras se escribe (por ejemplo Admin → Insumos), la caja perdía el foco después de la primera letra.
- **Cargar el inventario arrastrando el Excel:** en Admin → Insumos se puede arrastrar el archivo "Estado del inventario" de SAO (.xlsx) a la pantalla, o escogerlo. La app lo lee sola (sin librerías externas). Pegar las filas sigue funcionando.
- **Buscador más tolerante:** si ningún insumo tiene todas las palabras, muestra los que tienen alguna ("alambre negro" → "Alambre rec cal 18"); reconoce palabras pegadas ("tapabocas" → "Tapa bocas") y más sinónimos de obra.
- **Vista de computador:** desde 900 px de ancho el menú pasa a la izquierda, las salidas se ven en dos columnas (tres en pantallas grandes) y las ventanas se abren centradas.

## Notas de la 0.3.0

- **Insumos de SAO:** costos (o el administrador) pega el "Estado del inventario" de SAO en Admin → Insumos. Se puede volver a pegar cada vez que lleguen materiales nuevos; lo que ya no aparece queda inactivo.
- **El maestro busca el material** sin importar tildes, orden de palabras ni errores de ortografía ("cemeto" encuentra cemento; "puntilla" encuentra clavo). La unidad sale del insumo. Si no lo encuentra, lo escribe como lo conoce y escoge la unidad de una lista.
- **El almacenista enlaza** lo escrito a mano con el insumo de SAO (en el detalle de la salida). Si la unidad cambia, pide las cantidades en la unidad de SAO. La app **aprende** cada enlace y la próxima vez lo sugiere sola. Lo aprendido se ve en Admin → Insumos.
- **La actividad puede quedar "por definir"** cuando la otorga un maestro o SISO. El residente la define con "Corregir actividad"; si el maestro la escribió a mano, la app también aprende esa equivalencia.
- **Para imputar en SAO** se exige centro de costo, código de actividad e insumos enlazados.
- **Consolidado:** fechas con botones rápidos (hoy, 7 días, 30 días, este mes) y fechas a escoger una debajo de la otra.
- **Sincronización sin saltos:** mientras sincroniza solo gira el ícono del botón de estado; la pantalla no se vuelve a dibujar si no llegó nada nuevo y se queda en el mismo lugar.
- **Code.gs 0.3.0:** hojas nuevas "Insumos" y "Alias" y columnas nuevas al final de "Items". Se crean solas; no hay que mover nada en la hoja.

## Notas de la 0.2.2

- Todo sobre fondo blanco con la paleta de SAO: el morado ya no se usa de fondo y la app no cambia a modo oscuro (se lee mejor al sol).
- El doble toque ya no hace zoom; el zoom con dos dedos sigue funcionando.
- Las cajas de texto tienen una "x" para borrar rápido. Para quitársela a una caja, agréguele el atributo `data-sinx`.

## Notas de la 0.2.1

- El detalle de cada salida y la pantalla "Salida lista" se ven como el talonario físico FTTC014: encabezado con logo, código, versión y fecha del formato, número en rojo, tabla de cantidad pedida y despachada, y casillas de "Autorizado por" y "Recibí".
- El encabezado se cambia en `FORMATO`, al inicio de la parte de pantallas de `index.html` (título, código, versión, fecha y logo). Así sirve para otra obra.

## Pendiente para versiones siguientes

- Cruzar con el exporte de SAO para encontrar salidas entregadas que no se imputaron.
- Catálogo de materiales con código SAO (hoy el material es texto libre con sugerencias).
- Firma o foto del trabajador al recibir.

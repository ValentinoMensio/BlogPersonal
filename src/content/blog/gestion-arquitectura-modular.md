---
title: 'Gestión: arquitectura modular para procesos empresariales consistentes'
description: 'Diseño de un producto con FastAPI, React y PostgreSQL: límites de dominio, contratos OpenAPI, idempotencia, POS reanudable y pruebas automatizadas.'
pubDate: 'Nov 09 2026'
updatedDate: 'Dec 25 2026'
heroImage: '../../assets/Gestion/pos-venta.webp'
heroImageZoom: true
---

Gestión es un producto empresarial modular y reutilizable que desarrollo para conectar procesos comerciales, inventario, logística, facturación y finanzas. El desafío no es solamente ofrecer pantallas para cargar datos: es conseguir que una operación conserve su significado cuando intervienen varios dominios, aparecen reintentos o cambian los datos maestros.

Una venta, una entrega, una factura, una deuda y un cobro están relacionados, pero no son el mismo hecho. Modelarlos como si fueran una única operación vuelve difíciles las entregas parciales, las anulaciones y la recuperación ante errores. Esa separación es el punto de partida del proyecto.

> **Actualización 25/12/2026:** Gestión está en producción desde el 25/11/2026 en un showroom de indumentaria infantil que vende en consignación. La instalación corre la v1.17.1, con reportes, costos, gastos y una interfaz rediseñada; en el primer mes de uso salieron más de 60 versiones. El detalle está en [Gestión en producción](#gestión-en-producción) y en [Estado actual](#estado-actual-y-evolución-prevista).
>
> Este caso presenta decisiones de ingeniería y capacidades revisadas a diciembre de 2026. El repositorio es privado: no se publica código interno ni documentación confidencial. Gestión y [Granalia](/blog/granalia-sistema-facturacion/) son proyectos diferentes; las experiencias productivas de Granalia no acreditan el estado de Gestión.

## Objetivos del producto

El objetivo es mantener una base común que pueda adaptarse a distintas operaciones empresariales sin crear una versión de código por cliente. Las diferencias se expresan mediante datos maestros, configuración, perfiles de módulos y adaptadores.

Esto plantea tres necesidades técnicas:

- **Componer capacidades sin romper dependencias.** Activar un módulo exige que estén disponibles los contratos y mecanismos que necesita.
- **Preservar los hechos históricos.** Cambiar un precio o un cliente no debe reinterpretar un documento confirmado.
- **Hacer explícitos los límites operativos.** Una capacidad implementada no equivale a un circuito homologado, aceptado de extremo a extremo o habilitado para producción.

El modelo previsto es una instalación aislada por cliente, con sus datos, secretos, archivos y respaldos. No se plantea una base compartida entre clientes no relacionados. Los perfiles y la composición existen; eso no implica que todos los perfiles comerciales finales ni sus despliegues estén validados.

## Arquitectura general

El backend está organizado como un **monolito modular** con FastAPI y PostgreSQL. Los dominios forman parte de una misma aplicación, pero tienen responsabilidades y contratos de colaboración definidos. La modularidad no depende de repartir el sistema en microservicios.

Esta decisión permite coordinar operaciones locales con transacciones de base de datos sin introducir de entrada llamadas de red entre todos los dominios. El costo es que los límites deben cuidarse: compartir proceso y base no habilita a cualquier módulo a modificar las tablas de otro.

Distingo cuatro responsabilidades:

- **Núcleo de tipos y reglas transversales:** dinero, cantidades, identificadores y tiempo, sin dependencia del framework HTTP ni del ORM.
- **Plataforma técnica:** idempotencia, numeración, almacenamiento y entrega de eventos.
- **Módulos empresariales:** reglas, datos y contratos de cada dominio.
- **Composición de la aplicación:** selección de módulos, validación de dependencias y conexión de implementaciones concretas.

El frontend React consume una API REST y las capacidades que publica el backend. Así puede adaptar navegación y acciones a la composición habilitada. La autorización sigue estando en el servidor: ocultar una opción no protege una operación.

![Arquitectura simplificada de Gestión: React y un cliente generado desde OpenAPI consumen FastAPI; el backend compone dominios con contratos públicos y una plataforma técnica, con PostgreSQL y archivos separados](/images/gestion-arquitectura.svg)

El diagrama resume responsabilidades, no servicios independientes. Omite el worker y los proveedores externos para concentrarse en la relación entre interfaz, contratos, módulos y persistencia.

## Diseño modular y límites de dominio

La pregunta más útil al diseñar un módulo fue **qué hecho puede afirmar con autoridad**.

Ventas gobierna el compromiso comercial. Inventario gobierna existencias, reservas y movimientos. Logística coordina preparación, remitos y entregas. Facturación conserva documentos económicos, mientras que Fiscal administra la relación con el proveedor de autorización. Cuentas corrientes registra deuda, créditos e imputaciones; Tesorería registra movimientos de fondos.

Esta separación evita efectos implícitos difíciles de revertir. Una factura no descuenta stock por el mero hecho de emitirse. Una entrega no crea deuda automáticamente. Una devolución física no equivale a una nota de crédito. Los flujos que conectan esos hechos deben coordinarse de manera explícita.

Los módulos colaboran mediante contratos públicos, como lectores y puertos de comandos. No deberían resolver una necesidad importando el repositorio concreto o el modelo ORM de otro dominio. El ensamblado de implementaciones queda concentrado en la composición de la aplicación.

La política está acompañada por pruebas de arquitectura y controles de importaciones. No la presento como una separación perfecta: existen excepciones y deuda documentadas. Su valor es convertir una intención de diseño en una restricción que se puede revisar y probar.

## Stack tecnológico y contrato de API

El backend utiliza **Python, FastAPI, Pydantic, SQLAlchemy asíncrono y psycopg**, con **PostgreSQL** para persistencia y **Alembic** para evolución del esquema. Docker permite preparar entornos reproducibles y dependencias aisladas.

La interfaz utiliza **React, TypeScript, Vite y React Router**, junto con TanStack Query para consultas y estado remoto. Los formularios y componentes reutilizables mantienen la interacción separada del acceso a la API.

El contrato **OpenAPI** se exporta desde la aplicación compuesta y alimenta la generación del cliente TypeScript. Los adaptadores del frontend consumen ese cliente, en lugar de distribuir detalles de transporte por todas las pantallas.

La ventaja no es solamente autocompletar tipos: un cambio en el backend tiene una superficie contractual que CI puede contrastar con el esquema y el cliente generado. Esto reduce desajustes accidentales, aunque el tipado no sustituye las pruebas de reglas de negocio ni elimina toda adaptación local del frontend.

## Módulos y funcionalidades implementadas

La revisión del código, contratos y pruebas confirma implementación para estos grupos de procesos, con distintos niveles de validación:

- **Base organizacional:** empresas, locales, usuarios, permisos, clientes y proveedores.
- **Catálogo y precios:** productos, variantes, presentaciones con nombre, listas, vigencias, reglas, descuentos, edición masiva, códigos de precio por letra con un dólar de referencia y stock en unidad base y unidad física (por ejemplo, kilos y bolsas).
- **Gestión comercial:** acuerdos, cotizaciones, pedidos y ventas con confirmación, cancelación y snapshots.
- **Abastecimiento y stock:** órdenes de compra, recepciones, documentos de proveedor, depósitos, ubicaciones, lotes, reservas, movimientos y conteos.
- **Logística:** preparación, remitos, despacho, entrega, rechazos y devoluciones.
- **Facturación y fiscal:** documentos, numeración, emisión, archivos y solicitudes de autorización fiscal; existe un adaptador ARCA para WSAA y WSFEv1.
- **Tienda online:** sincronización con Tiendanube de publicaciones, fotos y stock; los pedidos pagados se convierten en venta, comprobante y cobranza, con reintento por paso.
- **Finanzas y POS:** gastos pagados en el momento, cuentas corrientes, cobranzas, retenciones sufridas en cobranzas, pagos a proveedores, imputaciones, antigüedad de saldos, reversas compensatorias, cuentas de tesorería, cajas, sesiones y checkout reanudable.
- **Reportes:** ventas (con kilos y porcentajes), compras, finanzas, inventario y producción, con comparación contra otro período y tendencias mensuales, más el Libro IVA Ventas y Compras conciliable con «Mis Comprobantes» de ARCA.
- **Costos:** costo promedio, stock valorizado, margen real y rotación en pesos.
- **Producción y calidad:** recetas y órdenes de producción con su costo, lotes obligatorios con trazabilidad, MRP con reservas, faltantes y necesidades de compra, y planes de control con inspección de ingresos.
- **Importación:** consignación por planilla (mercadería y saldos a consignantes) e historial de ventas y compras del sistema de origen, con su costo histórico, para que los reportes arranquen con datos.

Reportes, costos y gastos están habilitados en la instalación productiva. Producción, calidad y el Libro IVA están implementados, todavía sin uso productivo. La tienda online completó el circuito contra una tienda demo de Tiendanube, y ninguna instalación vende todavía por ese canal.

En POS, el alcance operativo implementado contempla **efectivo y transferencia bancaria**. La existencia de un catálogo extensible de medios de pago no significa que estén integradas tarjetas, billeteras, cheques o pagos divididos.

### Una interfaz sobre hechos del servidor

![Cobro en el mostrador de Gestión v1.17.1: total calculado por el servidor, medios de pago habilitados para la caja, importe recibido y vuelto](../../assets/Gestion/pos-cobro.webp)

La captura proviene de un entorno de demostración aislado de la v1.17.1, con datos exclusivamente ficticios: productos, marcas, proveedoras e imágenes fueron inventados para este artículo. No muestra operaciones ni datos de ningún cliente.

El trabajo de interfaz acompaña al modelo: el contexto comercial, los artículos y los totales deben representar el estado que reconoce el backend, no una segunda interpretación del negocio calculada en el navegador.

## Consistencia, idempotencia y seguridad

### Dinero e históricos

Los importes y cantidades se modelan con **Decimal y NUMERIC**, con moneda y criterios de redondeo explícitos. En documentos, importa preservar las líneas y sus totales redondeados: recalcular más adelante desde precios vigentes puede producir un resultado distinto al comprometido originalmente.

Los snapshots conservan el contexto de las operaciones confirmadas. Las correcciones financieras utilizan hechos compensatorios vinculados al original, en lugar de borrar o reescribir silenciosamente el movimiento histórico. Los permisos, las restricciones de base y las transiciones de estado complementan esa protección.

### Reintentar no es volver a empezar

Un timeout no permite saber, por sí solo, si una operación falló. El servidor puede haber confirmado el cobro y perderse solamente la respuesta. Repetir la acción con una identidad nueva puede duplicar efectos.

Por eso la idempotencia se asocia a una intención y su contexto, no solamente a deshabilitar un botón. El backend dispone de mecanismos persistentes de idempotencia y restricciones de unicidad para operaciones críticas. En el trabajo reciente de POS, ciertos comandos conservan su identidad ante una respuesta incierta para poder reintentarlos sin convertirlos en una operación distinta.

La recuperación no es universal: perder por completo el almacenamiento local no está cubierto por la evidencia acotada de esos comandos. Tampoco todos los workflows comparten automáticamente las mismas garantías.

### Transacciones cortas y coordinación durable

El checkout coordina responsabilidades de varios módulos. Mantener una única transacción abierta durante todo el circuito, incluyendo archivos o integraciones, haría más difícil manejar bloqueos y fallos parciales.

La implementación utiliza pasos persistentes, transacciones acotadas e identidades idempotentes por paso. Así puede reanudar una ejecución desde el progreso registrado. La suite incluye un caso especialmente relevante: el cobro ya se confirmó, pero falla la escritura del punto de avance. El reintento debe recuperar ese resultado, no crear otra cobranza.

La outbox permite registrar eventos junto con cambios transaccionales y entregarlos después mediante un worker separado de la API. Una entrega que puede repetirse exige consumidores idempotentes; no equivale a prometer ejecución «exactamente una vez» de todo el sistema.

### Seguridad en varias capas

La base de seguridad incluye sesiones con cookies, protección CSRF, permisos evaluados en backend y controles de acceso por empresa. Las relaciones compuestas en PostgreSQL refuerzan la integridad entre entidades de una misma empresa incluso ante errores de aplicación.

El proceso de migraciones utiliza un rol distinto al del runtime. Esto permite separar los privilegios necesarios para modificar el esquema de los necesarios para operar el producto. La auditoría de acciones críticas y el cuidado de secretos y logs completan el enfoque, sin constituir por sí solos una certificación de seguridad o de aislamiento multiempresa integral.

## Testing, CI y calidad del software

La estrategia combina capas de pruebas que responden preguntas diferentes:

- **Unitarias:** cálculos, reglas, validaciones y transiciones de dominio.
- **Arquitectura y contratos:** dependencias permitidas, superficies públicas y coherencia de OpenAPI.
- **Integración:** PostgreSQL real, migraciones, permisos, restricciones, concurrencia y persistencia; también almacenamiento compatible con S3 en entornos de prueba.
- **Frontend:** Vitest y Testing Library para componentes y comportamiento.
- **E2E:** Playwright contra una pila aislada con backend, base, almacenamiento y worker.

GitHub Actions ejecuta lint, comprobaciones de tipos, tests, builds y controles de sincronización del contrato y del cliente generado. La cobertura Python se combina entre trabajos antes de aplicar el umbral configurado. Un umbral o una meta de cobertura no son una medición del resultado actual, por lo que no presento porcentajes como logro del proyecto.

Desde fines de noviembre de 2026 GitHub Actions no ejecuta los trabajos del repositorio por falta de minutos de la cuenta, así que no presento ejecuciones recientes de CI como evidencia. La suite suma hoy más de 6.500 tests entre backend, frontend y E2E. Contarlos no equivale a certificar todos los escenarios de negocio: parte de los más recientes, como los de la tienda online y los gastos, están escritos y todavía no se ejecutaron, y no corrí la suite completa para preparar esta publicación.

## Gestión en producción

En noviembre de 2026 Gestión dejó de ser sólo un producto en desarrollo: la primera instalación productiva opera en un showroom de indumentaria infantil que vende mercadería propia y en consignación. Es una instalación aislada, con su propia base, archivos, secretos y respaldos, tal como plantea el modelo del producto.

### Un perfil, no un fork

El negocio usa sólo una parte de los módulos. Su perfil habilita catálogo, precios, stock por ubicación (exhibido y depósito), proveedoras como contrapartes, punto de venta con comprobante interno, consignación, gastos y reportes; el resto de los módulos se activa únicamente cuando lo exige una dependencia. Por ejemplo, Fiscal queda habilitado porque POS depende de él, pero sin puntos de venta fiscales configurados no se generan solicitudes ni CAE: el negocio decidió operar con comprobantes internos.

Desde la v1.0 el perfil también describe cómo trabaja el negocio: si vende artículos únicos o que se reponen, si atiende en mostrador o con cuentas de clientes, si usa lotes o si factura con ARCA. Las pantallas, el menú y los reportes se adaptan a esos rasgos, sin código específico por cliente.

Que el perfil se valide contra la imagen de la versión antes de arrancar evita descubrir en producción una dependencia faltante.

### Lo que agregó el uso real

Poner el sistema frente a usuarias reales ordenó las prioridades. Entre las versiones v0.3.0 y v0.10.0 se sumaron, entre otras cosas:

- **Consignación:** acuerdos con consignantes, ingreso y devolución de prendas, acumulado por venta y liquidaciones que se registran como cuentas a pagar.
- **Etiquetas y escaneo:** etiquetas de precio con código Code 128 configurables por empresa y alta de artículos en el mostrador con lectora o cámara del celular.
- **Catálogo con imágenes:** imágenes de productos, variantes y presentaciones, con principal, orden y herencia, visibles en listados, buscador y mostrador.
- **Atributos configurables:** talle, color u otros atributos definidos por empresa, que arman el nombre de cada variante y permiten filtrar e importar.
- **Alta rápida:** crear un producto con su precio de venta en una sola operación atómica desde el formulario.

Después de la puesta en producción, el uso diario marcó el ritmo: la línea v0.11 sumó 37 versiones en dos semanas, cada una desplegada con el mismo script de actualización. Entre otras cosas:

- **Precios por código:** cada prenda lleva una letra que define su precio a partir de un dólar de referencia, y el código aparece en la etiqueta.
- **Recepción de prendas:** «Recibir prendas» carga mercadería consignada y propia con su código de precio, tipo y marca, y permite crear una marca nueva sin salir de la pantalla.
- **Stock disponible:** cada prenda con su código, precio, fecha de carga y origen (propio o consignado), con filtros uniformes en todo el programa, orden por columna y cambio de ubicación.
- **Etiquetas por Bluetooth:** impresión y calibración directa en una impresora térmica portátil, con un diseño de etiqueta propio del negocio.
- **Consignantes:** listado de prendas de cada acuerdo descargable en PDF; una prenda única vendida se archiva sola y una devolución la reactiva.
- **Mostrador:** descuento sobre el total del carrito.

Con la v1.0, a mediados de diciembre, la instalación pasó a la rama principal del producto. Desde entonces se sumaron:

- **Reportes y costos:** ventas con margen real, donde una prenda consignada cuesta la parte de la consignante, y resultado del mes.
- **Gastos:** lo que se compra y se paga en el momento, con su comprobante y su salida de caja.
- **Liquidaciones:** cuánto queda por pagar a cada consignante, con filtros y envío por WhatsApp.
- **Interfaz nueva:** menú organizado por tarea, Inicio con accesos directos y pendientes, y tres tamaños de letra.

Cada cambio siguió el mismo circuito: issue, rama, pull request con tests y una versión etiquetada.

### Recorrido por la versión en producción

Las capturas siguientes son de la v1.17.1, la versión que hoy corre en producción, en un entorno de demostración aislado, con un inventario ficticio de una tienda de ropa infantil: los productos, las marcas, las proveedoras y las ilustraciones de las prendas son inventados. Muestran las mismas pantallas que usa el cliente, sin exponer sus datos.

**Inicio.** Reúne los accesos a las tareas diarias, el dinero disponible, lo que se debe y lo que falta resolver.

![Inicio de Gestión: accesos a mostrador, pagos, recepción de prendas, liquidaciones, precios y stock, saldo en caja y bancos, y pendientes](../../assets/Gestion/inicio.webp)

**Venta en el mostrador.** La cajera escanea la etiqueta con una lectora o con la cámara del celular; cada código suma una unidad al carrito y el servidor recalcula el total con la lista de precios de la caja. Se puede aplicar un descuento por línea o sobre el total.

![Venta en curso en el mostrador de Gestión: prendas escaneadas con imagen, talle, edad y precio, y el total calculado por el servidor](../../assets/Gestion/pos-venta.webp)

**Cobro y comprobante.** El cobro registra medio de pago, importe recibido y vuelto. Al confirmar, el checkout coordina la venta, el comprobante interno, la cobranza y el movimiento de fondos, cada uno en su módulo, y la pantalla enlaza esos hechos.

![Venta cobrada: aviso con el vuelto y el comprobante interno emitido, artículos vendidos, total y pago en efectivo](../../assets/Gestion/pos-cobrada.webp)

**Cierre de caja.** El arqueo compara el efectivo contado con el esperado, que calcula Tesorería a partir del fondo inicial y los cobros de la sesión. Si la diferencia supera la tolerancia de la caja, el cierre queda pendiente de aprobación por otra persona.

![Cierre de caja con arqueo: fondo inicial, ventas en efectivo, efectivo esperado y efectivo contado sin diferencia](../../assets/Gestion/pos-cierre.webp)

**Catálogo con atributos e imágenes.** Cada prenda es un producto con su variante; el nombre de la variante se arma con los atributos de la empresa (talle, edad, sexo), el listado muestra la letra de su código de precio y las imágenes aparecen en listados, buscador y mostrador.

![Listado de productos con miniaturas, letra, precio, categoría, talle, edad y sexo, y sus filtros](../../assets/Gestion/catalogo-productos.webp)

![Ficha de producto con precio de venta por letra, galería de imágenes y variantes](../../assets/Gestion/catalogo-producto.webp)

**Precios por código.** Cada letra tiene un monto en la lista de precios y las prendas siguen a su letra: cambiar el monto de una letra, o subir todas un porcentaje, reprecia todas las prendas que la usan sin tocarlas una por una. Opcionalmente, cada monto puede quedar referido a una cotización del dólar.

![Códigos de precio: cada letra con su monto en la lista y la cantidad de productos que la usan](../../assets/Gestion/codigos-precio.webp)

**Recepción de prendas.** Una fila por prenda, con tipo, detalle, marca, atributos y letra; el precio sale de la letra. Al confirmar, cada prenda queda dada de alta como producto con su variante, en stock a nombre de la consignante o como stock propio.

![Recibir prendas de una consignante: filas con tipo, detalle, marca, talle, edad, sexo, letra y precio, y el total a precio de venta](../../assets/Gestion/recibir-prendas.webp)

**Stock disponible.** El listado de existencias muestra qué es cada prenda, su letra, precio, fecha de carga y si es propia o consignada, con los mismos filtros que el resto del programa y orden por cualquier columna.

![Stock disponible con fecha de carga, artículo, letra, precio, talle, edad, sexo y proveedor de cada prenda](../../assets/Gestion/stock-disponible.webp)

**Etiquetas con código de barras.** Las etiquetas se generan con el precio vigente de la lista elegida, la letra del código de precio y un código Code 128 que después lee el mostrador. Se imprimen directo por Bluetooth en una impresora térmica portátil desde Chrome, o se descargan como imágenes al ancho exacto de su cabezal.

![Impresión de etiquetas con nombre, talle, letra del código de precio y código de barras, agrupadas de a diez por imagen](../../assets/Gestion/etiquetas.webp)

**Consignación.** El stock consignado se muestra separado del propio, por consignante, con lo recibido, vendido, devuelto y disponible. La liquidación toma las ventas del período, aplica el porcentaje acordado y deja la deuda con la consignante en Cuentas a pagar.

![Stock consignado por consignante con unidades recibidas, vendidas, devueltas y disponibles](../../assets/Gestion/consignacion-stock.webp)

![Liquidación a una consignante: prendas, total vendido, importe para la consignante, comisión de la empresa y pago registrado](../../assets/Gestion/consignacion-liquidacion.webp)

**Reportes.** El reporte de ventas muestra lo vendido y el margen del período, y los ordena por categoría, marca u otros criterios. Se puede comparar con otro período y exportar.

![Reporte de ventas: venta neta, cantidad de ventas, margen, y las categorías y marcas más vendidas del período](../../assets/Gestion/reportes-ventas.webp)

### Despliegue y operación

Cada cliente tiene un repositorio de despliegue que no contiene código de producto, sólo `profile.yaml`, la configuración y scripts. La única palanca de actualización es el archivo `VERSION`, que cambia un script que hace backup antes de migrar y deja registro de qué versión corresponde a qué respaldo. Las imágenes de la aplicación y de la web se publican versionadas; Compose levanta PostgreSQL, almacenamiento compatible con S3, la migración, la API, el worker y la web, con todos los puertos enlazados a `127.0.0.1` y el acceso público a través de un túnel de Cloudflare.

La carga inicial (usuarias, artículos, stock, cajas y ventas históricas previas a la migración) se hizo con un script idempotente con estado persistido, para poder repetirlo por etapas sin duplicar datos.

### Lo que sigue sin estar demostrado

La puesta en producción no cambia los límites descritos en este caso: este cliente no factura con ARCA, así que la integración fiscal de Gestión sigue sin homologación aprobada ni uso productivo. Tampoco certifica todos los módulos: el showroom usa una parte de la composición y los demás circuitos conservan el nivel de validación indicado más abajo.

## Desafíos técnicos y decisiones de diseño

### Separar hechos sin fragmentar innecesariamente el sistema

Un mismo flujo de usuario atraviesa varias autoridades de negocio. La solución no fue duplicar ventas, cobros o stock dentro de POS, sino coordinar los contratos de los módulos dueños. Esto hace más explícita la recuperación y evita fuentes de verdad competidoras, a costa de diseñar cuidadosamente las dependencias.

### Coordinar base de datos y archivos

Emitir un documento implica persistencia y almacenamiento fuera de PostgreSQL. No existe una transacción SQL que confirme ambos recursos por arte de magia.

La emisión distingue reserva de número y snapshot, generación del archivo y finalización. Un fallo debe conservar el número asignado para reintentar, y el estado emitido requiere una referencia válida al archivo. Los estados intermedios son parte del modelo de recuperación, no detalles que se puedan ocultar con un mensaje genérico de error.

### Integrar un proveedor fiscal sin confundir implementación con habilitación

La frontera fiscal separa el documento económico de la autorización externa. El adaptador ARCA implementado resuelve comunicación con WSAA y WSFEv1 detrás de un contrato, junto con mecanismos de consulta ante respuestas inciertas.

El 25/12/2026 el circuito autorizó por primera vez facturas y notas de crédito A y B en el ambiente de homologación de ARCA, incluida la recuperación de una respuesta perdida sin duplicar el comprobante. El límite es importante: **la homologación todavía no está aprobada y no hay habilitación productiva**. Antes hay que resolver la numeración después de ciertos rechazos y el PDF del comprobante.

### Evolucionar sin bifurcar el producto

Los perfiles permiten seleccionar módulos sin eliminar su historia ni mantener forks por cliente. Eso exige validar dependencias y compatibilidad del esquema. Alembic mantiene una cadena de migraciones lineal: el arranque de la aplicación no debe improvisar cambios de estructura.

## Estado actual y evolución prevista

**Implementado y revisado estáticamente:** la base modular, la API y el cliente generado, las superficies frontend y los procesos comerciales, logísticos y financieros descritos. La revisión contrasta documentación vigente con código, configuración y pruebas; no equivale a ejecutar cada circuito.

**Evidencia de ejecución acotada:** además del CI consultado, existe aceptación registrada de un conjunto de comandos POS con backend y PostgreSQL reales, datos sintéticos, recuperación de respuestas perdidas y recorridos en móvil, tablet y escritorio, en temas claro y oscuro. Esa evidencia no cubre el checkout completo ni certifica la aceptación visual de toda la aplicación.

**En producción:** desde noviembre de 2026 en un comercio minorista con POS, catálogo, stock, consignación y comprobantes internos; hoy corre la v1.17.1, con reportes, costos y gastos habilitados ([detalle](#gestión-en-producción)).

**Implementado, sin uso productivo:** Libro IVA, producción con lotes y MRP, calidad, retenciones y venta por la tienda online.

**Pendiente de validación:** aceptación integrada y visual de los workflows que ese cliente no usa (logística, compras, facturación fiscal, cuentas corrientes completas y producción) y aprobación de la homologación con ARCA. No atribuyo métricas comerciales que no estén demostradas.

**Planificado:** operación offline/PWA, perfiles comerciales finales e integraciones bancarias. La conciliación bancaria, pagos divididos y medios de pago integrados tampoco deben inferirse de la infraestructura existente. Las ampliaciones de recuperación financiera tienen diseño aprobado en ciertos alcances, pero eso no las convierte en funcionalidades disponibles.

## Conclusiones y aprendizajes

Gestión reúne trabajo full-stack, pero su parte más exigente está en el backend: definir quién es dueño de cada hecho, preservar sus invariantes y permitir que un proceso avance o se recupere sin duplicar efectos.

El aprendizaje principal es que la mantenibilidad de un sistema empresarial depende tanto de sus límites como de sus funcionalidades. Los contratos ayudan a colaborar entre módulos; las transacciones y restricciones protegen la consistencia; los snapshots preservan el pasado; y las pruebas de fallo obligan a diseñar qué ocurre después de una respuesta perdida.

Construir un producto completo también exige saber qué todavía no está demostrado. Separar implementación, validación y planificación permite comunicar el trabajo con precisión y decidir el próximo paso con evidencia.

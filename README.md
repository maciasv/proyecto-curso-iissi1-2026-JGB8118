# Sistema de Gestión de Taller Mecánico

## Miembros del grupo L8-G07

1. Macías Verdugo, Jose Javier
2. García Bermúdez, Raúl
3. Romero de la Osa Díaz, Adrián

## 1. Introducción al problema

**TREVOR'S MOTOR** es un taller dedicado a la reparación y el mantenimiento de vehículos. La gestión mediante fichas y documentos separados dificulta consultar los trabajos anteriores, controlar los repuestos y conocer los importes de las reparaciones.

Este proyecto propone una aplicación de alcance reducido con un único perfil de usuario: **Mecánico**. Permite registrar clientes y vehículos, seguir las órdenes de trabajo, anotar intervenciones y repuestos, consultar presupuestos y controlar los importes facturados y sus saldos.

Los objetivos son centralizar los historiales, consultar la carga de trabajo, conocer las existencias y realizar consultas con cálculos y agrupaciones. El control de pagos se limita al **importe cobrado acumulado de cada factura**, sin historial de pagos individuales.

## 2. Glosario de términos

- **Factura:** registro del importe facturado por una orden y de su saldo.
- **Intervención:** trabajo concreto realizado por un mecánico dentro de una orden.
- **Mano de obra:** horas de una intervención y su valor económico.
- **Orden de trabajo (OT):** registro que agrupa la reparación de un vehículo.
- **Persona:** información común de los clientes y los mecánicos.
- **Presupuesto:** propuesta de importe de una reparación que puede aceptarse, rechazarse o caducar.
- **Repuesto:** pieza o material utilizado en una reparación.
- **Stock disponible:** stock físico menos las unidades reservadas.
- **Uso de repuesto:** cantidad, estado y precios de un repuesto en una orden concreta.
- **VIN o bastidor:** identificador del vehículo utilizado junto con la matrícula.

## 3. Visión general del sistema

### 3.1. Requisitos generales

#### R.G.01. Gestionar la información de clientes y vehículos

Como **Mecánico**, quiero **consultar los datos e historiales de clientes y vehículos**, para **conocer sus antecedentes y revisiones**.

#### R.G.02. Planificar y controlar el trabajo del taller

Como **Mecánico**, quiero **consultar las órdenes, los trabajos y sus horas**, para **organizar las reparaciones**.

#### R.G.03. Controlar el inventario de repuestos

Como **Mecánico**, quiero **consultar existencias y reservas**, para **detectar necesidades de reposición**.

#### R.G.04. Gestionar presupuestos, facturación y cobros

Como **Mecánico**, quiero **consultar presupuestos, importes facturados y saldos**, para **llevar el control económico básico**.

### 3.2. Usuarios del sistema

**Mecánico:** registra y consulta clientes, vehículos, órdenes, intervenciones, repuestos, presupuestos e importes facturados. También registra el control de calidad. Pueden existir varios mecánicos, todos con el mismo perfil.

La información se almacenará en **MariaDB**. Los estados de una orden son **Abierta**, **Presupuestada**, **En Reparación**, **En Pruebas/Control de Calidad**, **Finalizada** y **Cerrada y Facturada**. Los datos de cierre pueden no existir cuando se abre la orden.

## 4. Catálogo de requisitos

### 4.1. Requisitos funcionales

#### R.F.01. Historial de reparaciones por vehículo

Como **Mecánico**, quiero **consultar por matrícula o VIN las órdenes cerradas de un vehículo, sus intervenciones, repuestos y facturas, y obtener el número de reparaciones, las horas de mano de obra y el importe facturado, agrupados por vehículo y año**, para **conocer sus antecedentes**.

#### R.F.02. Órdenes activas y carga de trabajo por mecánico

Como **Mecánico**, quiero **consultar las órdenes no cerradas por estado y prioridad y obtener, para cada mecánico, el número de órdenes asignadas y la suma de horas registradas en sus intervenciones**, para **comparar las cargas de trabajo**.

#### R.F.03. Repuestos con stock crítico agrupados por familia

Como **Mecánico**, quiero **consultar los repuestos cuyo stock disponible sea menor o igual que su mínimo, teniendo en cuenta los usos en estado Reservado, y obtener por familia el número de referencias afectadas y la suma de unidades necesarias para recuperar el mínimo**, para **detectar necesidades de reposición**.

#### R.F.04. Presupuestos pendientes por cliente

Como **Mecánico**, quiero **consultar los presupuestos pendientes o caducados con sus clientes y vehículos, calcular los días desde su emisión y obtener por cliente el número de presupuestos sin aprobar y la suma de sus importes**, para **organizar el seguimiento**.

#### R.F.05. Facturación y saldos por período

Como **Mecánico**, quiero **agrupar las facturas de un período por mes y cliente para obtener su número, el importe total, la media por factura y la suma de saldos pendientes, distinguiendo el estado de pago**, para **controlar los importes facturados y por cobrar**.

#### R.F.06. Búsqueda de clientes y actividad de sus vehículos

Como **Mecánico**, quiero **buscar clientes por NIF/CIF, apellidos, teléfono o matrícula y consultar sus vehículos, el número de vehículos asociados, el número de órdenes cerradas y la fecha de la reparación más reciente**, para **localizar sus fichas y conocer su actividad**.

#### R.F.07. Reparaciones recurrentes

Como **Mecánico**, quiero **consultar las reparaciones facturadas de un vehículo y detectar intervenciones posteriores sobre el mismo componente dentro de los 90 días siguientes o con una diferencia de kilometraje de hasta 2.000 km, contando las repeticiones por vehículo y componente**, para **identificar averías que deban revisarse**.

Los límites de tiempo y kilometraje son criterios de búsqueda del proyecto, no una decisión automática sobre garantías.

#### R.F.08. Previsiones de ITV y revisión

Como **Mecánico**, quiero **consultar los vehículos cuya próxima ITV o revisión registrada venza en los siguientes 30 días, junto con los datos de contacto de sus titulares, y contar los vencimientos por semana y tipo (ITV o revisión)**, para **organizar los avisos a clientes**.

#### R.F.09. Costes y márgenes de las órdenes

Como **Mecánico**, quiero **consultar una orden y sumar las horas e importes de mano de obra por mecánico y los costes y precios de venta de los repuestos consumidos por familia, calculando el coste total, el importe facturable y el margen sin IVA**, para **comparar costes e ingresos**.

#### 4.1.1. Requisitos de información

##### R.I.01. Cliente

Como **Mecánico**, quiero **disponer de la información de cliente**: NIF/CIF y los datos personales heredados de Persona (nombre, apellidos, teléfono y correo electrónico), para **identificar al cliente y contactar con él**.

##### R.I.02. Vehículo

Como **Mecánico**, quiero **disponer de la información de vehículo**: matrícula, VIN, marca, modelo, kilometraje actual, cliente titular, fecha de próxima ITV y fecha de próxima revisión (estas dos fechas pueden no conocerse todavía), para **identificarlo, consultar su historial y anticipar revisiones**. Cada vehículo pertenece a un cliente y cada cliente tiene uno o varios vehículos registrados.

##### R.I.03. Orden de trabajo

Como **Mecánico**, quiero **disponer de la información de orden de trabajo**: código, vehículo, presupuesto único asociado, fecha de entrada, fecha de cierre cuando exista, kilometraje de entrada y de salida cuando se conozca, estado, prioridad, autorización directa y su límite cuando proceda, y control de calidad validado; los mecánicos asignados (código propio y los datos de Persona: nombre, apellidos, teléfono y correo); las intervenciones (código, descripción, componente, fecha, horas, tarifa y coste horario, y mecánico que las realiza); y los repuestos utilizados con sus unidades, estado (Reservado o Consumido) y precios unitarios de coste y venta aplicados, para **seguir las reparaciones y calcular sus tiempos e importes**.

##### R.I.04. Repuesto

Como **Mecánico**, quiero **disponer de la información de repuesto**: referencia, descripción, familia, stock físico, stock mínimo, precio de coste y precio de venta; las unidades reservadas y el stock disponible se calculan a partir de los usos registrados, para **controlar las existencias**.

##### R.I.05. Factura

Como **Mecánico**, quiero **disponer de la información de factura**: número, fecha de emisión, orden asociada, cliente destinatario, base imponible, cuota de IVA, total, importe cobrado acumulado, saldo pendiente y estado de pago (Pendiente, Parcial o Cobrada), para **controlar los importes de cada reparación**.

##### R.I.06. Presupuesto

Como **Mecánico**, quiero **disponer de la información de presupuesto**: número, única orden asociada, fecha de emisión, estado (Pendiente, Aceptado, Rechazado o Caducado), base imponible, cuota de IVA e importe total, para **hacer seguimiento de la propuesta económica**. Cada orden tiene exactamente un presupuesto y cada presupuesto corresponde a exactamente una orden; ambos se registran conjuntamente.

#### 4.1.2. Reglas de negocio

Las pruebas de aceptación se incluyen únicamente en las reglas de negocio. La numeración de esta versión va de RN01 a RN12.

##### R.N.01. NIF/CIF de cliente único

No pueden registrarse dos clientes con el mismo NIF/CIF.

**Pruebas de aceptación:**

- Se admite un cliente con un NIF/CIF no registrado.
- Se rechaza otro cliente con ese mismo NIF/CIF.

##### R.N.02. Matrícula única

No pueden registrarse dos vehículos con la misma matrícula.

**Pruebas de aceptación:**

- Se admite un vehículo con una matrícula no utilizada.
- Se rechaza otro vehículo con esa misma matrícula.

##### R.N.03. VIN único

No pueden registrarse dos vehículos con el mismo VIN.

**Pruebas de aceptación:**

- Se admite un VIN válido que no figure en el sistema.
- Se rechaza un segundo vehículo con ese VIN.

##### R.N.04. Formato del VIN

El VIN tiene exactamente 17 caracteres alfanuméricos en mayúsculas, sin I, O ni Q.

**Pruebas de aceptación:**

- Se admite un VIN de 17 caracteres permitidos.
- Se rechaza un VIN de 16 caracteres o con una letra excluida.

##### R.N.05. Autorización previa

Una orden no puede pasar a En Reparación sin su presupuesto aceptado o una autorización directa expresa con límite de importe registrado y respetado.

**Pruebas de aceptación:**

- Se admite el inicio con presupuesto aceptado o autorización directa dentro de su límite.
- Se rechaza el inicio sin ninguna de esas autorizaciones.

##### R.N.06. Reservas limitadas al stock disponible

No se pueden reservar más unidades que las disponibles. Reservar no descuenta el stock físico; al consumir se descuenta una vez y se libera la reserva.

**Pruebas de aceptación:**

- Con 10 unidades físicas y 4 reservadas se admite reservar otras 6.
- Con esas mismas existencias se rechaza una reserva de 7 unidades.

##### R.N.07. Intervención necesaria para finalizar

Una orden no puede pasar a Finalizada sin al menos una intervención con horas de trabajo registradas.

**Pruebas de aceptación:**

- Una orden con una intervención de 2 horas supera esta comprobación.
- Se impide finalizar una orden sin intervenciones.

##### R.N.08. Control de calidad validado

Una orden no puede pasar a Finalizada sin que el mecánico haya registrado la validación del control de calidad.

**Pruebas de aceptación:**

- La orden supera esta comprobación cuando controlCalidadValidado es verdadero.
- Se impide finalizarla cuando ese valor es falso.

##### R.N.09. Factura obligatoria para cerrar

Una orden no puede pasar a Cerrada y Facturada sin una factura asociada.

**Pruebas de aceptación:**

- Una orden con factura supera esta comprobación.
- Se impide cerrar una orden sin factura.

##### R.N.10. Kilometraje de salida obligatorio

Una orden no puede pasar a Cerrada y Facturada sin kilometraje de salida registrado.

**Pruebas de aceptación:**

- Con kilometraje de salida registrado se supera esta comprobación.
- Se impide cerrar la orden si falta ese dato.

##### R.N.11. Cálculo del IVA del proyecto

En este ejercicio se aplica un tipo fijo del 21 %: la cuota es la base multiplicada por 0,21 y el total es la suma de base y cuota.

**Pruebas de aceptación:**

- Para una base de 100 euros se obtiene una cuota de 21 y un total de 121.
- Se rechaza un total que no coincida con la base y la cuota calculada.

##### R.N.12. Caducidad del presupuesto

Un presupuesto que siga pendiente después de 15 días naturales desde su emisión pasa a Caducado.

**Pruebas de aceptación:**

- Con exactamente 15 días el presupuesto pendiente no se marca como caducado.
- Con 16 días se marca como caducado.

### 4.2. Mapa de historias de usuario

Los RG están en la fila superior; debajo aparecen los RF que desarrollan cada objetivo.

| **RG01. Gestionar la información de clientes y vehículos** | **RG02. Planificar y controlar el trabajo del taller** | **RG03. Controlar el inventario de repuestos** | **RG04. Gestionar presupuestos, facturación y cobros** |
| :--- | :--- | :--- | :--- |
| **RF01.** Historial por vehículo | **RF02.** Órdenes y carga por mecánico | **RF03.** Stock crítico por familia | **RF04.** Presupuestos por cliente |
| **RF06.** Búsqueda y actividad | **RF09.** Costes y márgenes | | **RF05.** Facturación y saldos |
| **RF07.** Reparaciones recurrentes | | | |
| **RF08.** ITV y revisión | | | |

### 4.3. Requisitos no funcionales

#### R.N.F.01. Rendimiento de las consultas

Como **Mecánico**, quiero **que las consultas habituales respondan en menos de 1,5 segundos en condiciones de concurrencia habitual**, para **evitar esperas durante el trabajo**.

#### R.N.F.02. Usabilidad

Como **Mecánico**, quiero **una interfaz adaptable a tabletas, con texto legible y controles amplios**, para **consultarla cómodamente en el taller**.

#### R.N.F.03. Seguridad de acceso

Como **Mecánico**, quiero **acceder mediante una cuenta individual y que las consultas y modificaciones requieran identificarse**, para **evitar accesos no autorizados**. Todos los mecánicos tienen el mismo perfil.

#### R.N.F.04. Copias de seguridad

Como **Mecánico**, quiero **una copia automática diaria de la base de datos y un procedimiento de restauración**, para **recuperar la información tras un fallo**.

## 5. Modelo conceptual

### 5.1. Diagramas de clases UML

El modelo contiene **diez clases**: Persona, Cliente, Mecánico, Vehículo, Orden de trabajo, Intervención, Repuesto, Uso de repuesto, Presupuesto y Factura. Los seis RI describen su información. El perfil de usuario de la aplicación sigue siendo **Mecánico**.

**[Abrir el diagrama de clases UML (PDF)](Modelo_conceptual.pdf)**. El PDF presenta la herencia con un único triángulo de generalización, la restricción `{completa, solapada}`, las multiplicidades, asociaciones y notas C01–C08. Los escenarios y las matrices se mantienen en el README.

Las restricciones C01–C08 se describen debajo y forman parte del modelo conceptual. Los escenarios y las matrices se incluyen en los apartados 5.2 y 6 de este README.

**Notación:** `1` significa exactamente uno; `1..*`, uno o varios; `0..*`, ninguno o varios; y `0..1`, ninguno o uno. `[0..1]` señala un atributo opcional y `/` un atributo calculado. El modelo no incluye métodos ni tipos de programación.

#### Herencia de Persona

Persona recoge los datos comunes. Cliente y Mecánico los heredan y añaden sus atributos propios:

| Clase | Atributos definidos en la clase |
| :--- | :--- |
| **Persona** | nombre, apellidos, teléfono y correo |
| **Cliente** | nifCif |
| **Mecánico** | código |

Se utiliza **Persona abstracta**, representada en cursiva: las personas se registran como clientes o mecánicos. La especialización se identifica en el diagrama como **{completa, solapada}** (C08). Es **completa** porque todas las personas registradas pertenecen al menos a una de esas subclases y **solapada** porque una misma persona puede ser cliente y mecánico a la vez. No sería correcto indicar {disjunta} manteniendo esa posibilidad. El triángulo vacío apunta a la superclase Persona. Estas relaciones de herencia no llevan multiplicidades.

#### Organización del trabajo y de los importes

Cada **Cliente tiene uno o varios Vehículos**, y cada vehículo pertenece a un solo cliente. Cada **Orden de trabajo tiene exactamente un Presupuesto**, y cada presupuesto pertenece a una sola orden. Ambos se registran conjuntamente. La autorización directa permite comenzar sin que el presupuesto esté aceptado, pero se mantiene el presupuesto asociado.

Una orden puede tener varios mecánicos asignados antes de registrar trabajos. **Intervención** permite describir cada trabajo y sus horas: pertenece a una sola orden y la realiza un mecánico.

**Uso de repuesto** es una clase intermedia que conserva las unidades, el estado (Reservado o Consumido) y los precios unitarios aplicados para cada repuesto de una orden. Se representa como **componente de Orden de trabajo**, un modelo válido para la relación que tiene datos propios. Así, una orden con tres repuestos diferentes tiene tres usos. Para simplificar, no se registran usos repetidos de una misma referencia en una misma orden.

La **Factura** se vincula a una orden y al cliente destinatario. Una orden puede no tener factura todavía y tener como máximo una. Se guarda el importe cobrado acumulado; no se modelan pagos individuales. La cuota de IVA, el total, el saldo pendiente y el estado de pago se calculan a partir de los datos correspondientes. En Presupuesto también se calculan la cuota y el total.

#### Asociaciones

Las multiplicidades se indican en el mismo orden que las clases de la segunda columna. Por ejemplo, A01 indica un **Cliente** asociado a uno o varios **Vehículos**.

| Código | Asociación | Multiplicidades: primera / segunda clase |
| :--- | :--- | :---: |
| A01 | Cliente posee Vehículo | `1 / 1..*` |
| A02 | Vehículo registra Orden de trabajo | `1 / 0..*` |
| A03 | Orden de trabajo incluye Intervención | `1 / 0..*` |
| A04 | Mecánico realiza Intervención | `1 / 0..*` |
| A05 | Orden de trabajo tiene asignado Mecánico | `0..* / 0..*` |
| A06 | Orden de trabajo registra Uso de repuesto | `1 / 0..*` |
| A07 | Uso de repuesto emplea Repuesto | `0..* / 1` |
| A08 | Orden de trabajo tiene Presupuesto | `1 / 1` |
| A09 | Orden de trabajo genera Factura | `1 / 0..1` |
| A10 | Cliente recibe Factura | `1 / 0..*` |

**Uso de repuesto** es un componente de Orden de trabajo. Las generalizaciones **G01: Persona–Cliente** y **G02: Persona–Mecánico** se señalan por separado: no son asociaciones normales y no llevan multiplicidades. Los códigos de asociación se utilizan en las matrices de trazabilidad.

#### Restricciones del modelo

Las notas C01–C07 detallan las reglas de negocio que requieren expresión conceptual; C08 indica la clasificación de Persona y enlaza con la información de RI01 y RI03.

**{C01. Identificadores: El NIF/CIF de cliente, la matrícula y el VIN son únicos. El VIN tiene 17 caracteres alfanuméricos en mayúsculas, sin I, O ni Q.}**  
Origen: RN01–RN04.

**{C02. Autorización: Una orden solo inicia la reparación con su presupuesto aceptado o una autorización directa expresa, con límite de importe registrado y respetado.}**  
Origen: RN05.

**{C03. Reservas: Disponible = stock físico − suma de unidades con estado Reservado. No se reserva más de lo disponible. Reservar no reduce el stock físico; consumir descuenta las unidades una vez y libera la reserva.}**  
Origen: RN06; el cálculo del disponible se utiliza en RI04 y RF03.

**{C04. Finalización: Para pasar a Finalizada debe existir al menos una intervención con horas de trabajo y estar registrado el control de calidad validado por el mecánico.}**  
Origen: RN07–RN08.

**{C05. Cierre: Para pasar a Cerrada y Facturada deben existir una factura asociada y un kilometraje de salida registrado.}**  
Origen: RN09–RN10.

**{C06. Importes: Se utiliza el 21 % fijado para este ejercicio: cuotaIVA = baseImponible × 0,21; total = baseImponible + cuotaIVA. En Factura, saldoPendiente = total − importeCobrado. El estado de pago se obtiene del total y del importe acumulado recibido.}**  
Origen: RN11; RI05–RI06. Sus importes y saldos se utilizan en RF01, RF04 y RF05.

**{C07. Caducidad: Si un presupuesto sigue pendiente y han pasado más de 15 días naturales desde su emisión, pasa a Caducado. Con exactamente 15 días todavía no caduca.}**  
Origen: RN12.

**{C08. Especialización: Persona es abstracta. La jerarquía Cliente/Mecánico es completa y solapada: una persona puede pertenecer a ambas subclases.}**  
Origen: RI01 y RI03. En el PDF aparece junto al triángulo de generalización.

### 5.2. Escenarios de prueba

Los tres escenarios describen **instantes sucesivos de una misma reparación** con datos ficticios. Sirven para representar objetos, sus relaciones y las consultas que permiten realizar. Las pruebas de aceptación de las reglas de negocio se mantienen únicamente en el apartado 4.1.2.

Cada instancia se identifica mediante `objeto : Clase`, como en los diagramas de objetos UML. Los diagramas de ejemplo están plegados para no recargar el README; se abren al pulsar su título. Mermaid representa los objetos de forma aproximada y no subraya sus identificadores como exige la notación UML clásica. Cada diagrama presenta los datos relevantes de ese instante. Los objetos que no se repiten en una vista continúan existiendo: por ejemplo, el cliente y sus vehículos se mantienen en E2, y las intervenciones y los usos de repuesto se mantienen en E3. Los atributos de Persona se heredan en los objetos Cliente y Mecánico; no se crea una Persona adicional para cada uno.

#### E1. Recepción y presupuesto de un cliente con dos vehículos

El 2 de noviembre de 2026, Carmen Ruiz acude al taller con su SEAT Ibiza para cambiar el aceite, el filtro y las pastillas delanteras. Carmen tiene también un Renault Clio registrado. Luis abre la orden OT01 para el Ibiza, anota los 85.000 km de entrada y queda asignado a ella. La orden está Presupuestada y tiene un único presupuesto, P01, pendiente de respuesta, con una base de 240,00 euros y un total de 290,40 euros. En la ficha se conservan los datos de contacto de Carmen y las fechas previstas de ambos vehículos. Esto permite consultar el presupuesto junto con su cliente y vehículo, contar los dos vehículos de Carmen y localizar los próximos vencimientos.

**Objetivos del escenario:**

- Relacionar un cliente con varios vehículos y mostrar su información de identificación y contacto.
- Representar una orden con su único presupuesto y un mecánico asignado.
- Consultar presupuestos pendientes, actividad del cliente y próximos vencimientos: **RF04, RF06 y RF08**.

<details>
<summary>Ver diagrama de objetos del escenario E1</summary>

```mermaid
classDiagram
direction LR
class C1["c1 : Cliente"]
C1 : nifCif = 12345678Z
C1 : nombre = Carmen Ruiz
class V1["v1 : Vehículo"]
V1 : matrícula = 1234 BCD
V1 : modelo = SEAT Ibiza
V1 : km = 85000
class V2["v2 : Vehículo"]
V2 : matrícula = 5678 FGH
V2 : modelo = Renault Clio
V2 : km = 46000
class OT1["ot1 : Orden de trabajo"]
OT1 : código = OT01
OT1 : estado = Presupuestada
class P1["p1 : Presupuesto"]
P1 : número = P01
P1 : estado = Pendiente
P1 : total = 290,40
class M1["m1 : Mecánico"]
M1 : código = M01
M1 : nombre = Luis
C1 --> V1 : posee
C1 --> V2 : posee
V1 --> OT1 : registra
OT1 --> P1 : tiene
OT1 --> M1 : asignado
```

</details>

| Vehículo de Carmen | Matrícula | Kilometraje | Vencimiento en los próximos 30 días desde el 02/11/2026 |
| :--- | :--- | ---: | :--- |
| v01 · SEAT Ibiza | 1234 BCD | 85.000 km | ITV: 20/11/2026 |
| v02 · Renault Clio | 5678 FGH | 46.000 km | Revisión: 25/11/2026 |

La ficha del cliente contiene **dos vehículos**, mientras que la orden OT01 corresponde únicamente a v01. Las dos fechas permiten agrupar los avisos por semana y por tipo de vencimiento.

#### E2. Reparación con dos mecánicos y varios repuestos

El 3 de noviembre, Carmen ha aceptado P01 y OT01 está En Reparación. Luis y Ana están asignados a esta misma orden. Luis registra una intervención de 1,5 horas para cambiar el aceite y el filtro; Ana registra otra de 2 horas para sustituir las pastillas delanteras. Se utilizan tres referencias de repuesto: un filtro, cuatro envases de aceite de un litro y un juego de pastillas. Cada referencia se vincula a OT01 mediante un Uso de repuesto que conserva la cantidad y los precios unitarios aplicados. Los tres usos figuran como Consumido. Las existencias mostradas ya incluyen ese consumo y no hay otras reservas en este ejemplo. Carmen, sus vehículos y los vínculos de E1 se mantienen, aunque no se repiten todos en esta vista.

**Objetivos del escenario:**

- Representar dos mecánicos y dos intervenciones dentro de una misma orden.
- Asociar varios repuestos a la orden, con cantidades y precios propios en cada uso.
- Comparar las horas por mecánico y agrupar existencias y costes por familia: **RF02, RF03 y RF09**.

Para facilitar la lectura, el mismo escenario se representa en dos vistas. **OT01 y P01 son los mismos objetos en ambas.**

**Vista de mecánicos e intervenciones:**

<details>
<summary>Ver diagrama de objetos E2: mecánicos e intervenciones</summary>

```mermaid
classDiagram
direction LR
class OT1["ot1 : Orden de trabajo"]
OT1 : código = OT01
OT1 : estado = En Reparación
class M1["m1 : Mecánico"]
M1 : código = M01
M1 : nombre = Luis
class M2["m2 : Mecánico"]
M2 : código = M02
M2 : nombre = Ana
class I1["i1 : Intervención"]
I1 : cambio de aceite y filtro
I1 : horas = 1,5
I1 : tarifaHora = 40
class I2["i2 : Intervención"]
I2 : cambio de pastillas
I2 : horas = 2
I2 : tarifaHora = 40
OT1 --> M1 : asignado
OT1 --> M2 : asignado
OT1 --> I1 : incluye
OT1 --> I2 : incluye
M1 --> I1 : realiza
M2 --> I2 : realiza
```

</details>

**Vista de los tres repuestos y sus usos:**

<details>
<summary>Ver diagrama de objetos E2: repuestos y usos</summary>

```mermaid
classDiagram
direction LR
class OT1["ot1 : Orden de trabajo"]
OT1 : código = OT01
class U1["u1 : Uso de repuesto"]
U1 : unidades = 1
U1 : venta = 15
class U2["u2 : Uso de repuesto"]
U2 : unidades = 4
U2 : venta = 10
class U3["u3 : Uso de repuesto"]
U3 : unidades = 1
U3 : venta = 45
class R1["r1 : Repuesto"]
R1 : filtro aceite
R1 : familia = Mantenimiento
class R2["r2 : Repuesto"]
R2 : aceite 1 litro
R2 : familia = Mantenimiento
class R3["r3 : Repuesto"]
R3 : pastillas delanteras
R3 : familia = Frenos
OT1 --> U1 : registra
OT1 --> U2 : registra
OT1 --> U3 : registra
U1 --> R1 : emplea
U2 --> R2 : emplea
U3 --> R3 : emplea
```

</details>

Todos los importes de las siguientes tablas están expresados en euros, sin IVA.

| Intervención | Mecánico | Horas | Tarifa por hora | Coste por hora | Importe de mano de obra | Coste de mano de obra |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| I01 · Cambio de aceite y filtro | Luis (M01) | 1,5 | 40,00 | 20,00 | 60,00 | 30,00 |
| I02 · Cambio de pastillas delanteras | Ana (M02) | 2 | 40,00 | 22,00 | 80,00 | 44,00 |
| **Total** | | **3,5** | | | **140,00** | **74,00** |

| Repuesto utilizado | Familia | Unidades | Coste unitario aplicado | Venta unitaria aplicada | Stock físico tras el consumo | Stock mínimo |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| R01 · Filtro de aceite | Mantenimiento | 1 | 8,00 | 15,00 | 5 | 2 |
| R02 · Aceite, envase de 1 litro | Mantenimiento | 4 | 6,00 | 10,00 | 3 | 5 |
| R03 · Juego de pastillas delanteras | Frenos | 1 | 25,00 | 45,00 | 1 | 2 |

La consulta de carga muestra **una orden asignada a cada mecánico**, con 1,5 horas registradas por Luis y 2 por Ana; se trata de la misma orden compartida. En stock crítico aparece una referencia de Mantenimiento, que necesita 2 unidades para recuperar su mínimo, y una de Frenos, que necesita 1. Los materiales suman **100,00 euros de venta y 57,00 euros de coste**.

#### E3. Cierre, facturación y cobro parcial

El 4 de noviembre, los trabajos de OT01 han terminado. Se registra el control de calidad, un kilometraje de salida de 85.010 km y la fecha de cierre. La orden pasa a Cerrada y Facturada y conserva su presupuesto P01, aceptado. La factura F01 corresponde a esta orden y tiene a Carmen como destinataria. Su importe corresponde a las 3,5 horas y los tres repuestos del escenario anterior, con una base de 240,00 euros y un total de 290,40 euros. Carmen ha abonado 200,00 euros, de modo que el saldo pendiente es 90,40 euros y el estado de pago es Parcial. La reparación aparece en el historial del Ibiza y la factura se incluye en el resumen de noviembre del cliente.

**Objetivos del escenario:**

- Relacionar una orden terminada, su presupuesto y la factura recibida por el cliente.
- Obtener los importes de mano de obra y materiales, el coste total y el margen.
- Consultar el historial del vehículo y la facturación y el saldo del cliente: **RF01, RF05 y RF09**.

<details>
<summary>Ver diagrama de objetos del escenario E3</summary>

```mermaid
classDiagram
direction LR
class C1["c1 : Cliente"]
C1 : nombre = Carmen Ruiz
class V1["v1 : Vehículo"]
V1 : matrícula = 1234 BCD
class OT1["ot1 : Orden de trabajo"]
OT1 : código = OT01
OT1 : estado = Cerrada y Facturada
OT1 : kmSalida = 85010
class P1["p1 : Presupuesto"]
P1 : número = P01
P1 : estado = Aceptado
class F1["f1 : Factura"]
F1 : número = F01
F1 : base = 240
F1 : total = 290,40
F1 : cobrado = 200
F1 : saldo = 90,40
F1 : estadoPago = Parcial
C1 --> V1 : posee
V1 --> OT1 : registra
OT1 --> P1 : tiene
OT1 --> F1 : genera
C1 --> F1 : recibe
```

</details>

| Cálculo de la orden OT01 | Resultado |
| :--- | ---: |
| Mano de obra: 1,5 × 40 + 2 × 40 | 140,00 euros |
| Venta de repuestos: 1 × 15 + 4 × 10 + 1 × 45 | 100,00 euros |
| Base imponible: 140 + 100 | 240,00 euros |
| Coste de mano de obra: 1,5 × 20 + 2 × 22 | 74,00 euros |
| Coste de repuestos: 1 × 8 + 4 × 6 + 1 × 25 | 57,00 euros |
| Coste total: 74 + 57 | 131,00 euros |
| Margen sin IVA: 240 − 131 | 109,00 euros |
| IVA del ejercicio: 240 × 0,21 | 50,40 euros |
| Total de la factura: 240 + 50,40 | 290,40 euros |
| Saldo pendiente: 290,40 − 200 | 90,40 euros |

En este conjunto de datos, el historial del Ibiza contiene **una orden cerrada, 3,5 horas de trabajo y 290,40 euros facturados**. El resumen de noviembre para Carmen muestra una factura, un importe total y medio de 290,40 euros y un saldo pendiente de 90,40 euros. Los datos de E1, E2 y E3 describen la evolución de OT01; no se cuentan como tres reparaciones diferentes.

## 6. Matrices de trazabilidad

Las tres matrices contienen las mismas **27 filas: RI01–RI06, RF01–RF09 y RN01–RN12**, definidos en el apartado 4. **X** indica una relación directa; **—** indica que no se identifica una relación directa en esta versión. Se marca el elemento que almacena la información, interviene en la consulta o expresa la regla. Los códigos de clases, asociaciones y restricciones se explican en sus leyendas. Una fila puede no tener ninguna marca en una matriz si el requisito no tiene relación directa con ese tipo de elemento.

### 6.1. Requisitos y entidades

| Requisito | PE | CL | VE | OT | ME | IN | RE | US | PR | FA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| RI01 | X | X | — | — | — | — | — | — | — | — |
| RI02 | — | X | X | — | — | — | — | — | — | — |
| RI03 | X | — | X | X | X | X | X | X | X | — |
| RI04 | — | — | — | X | — | — | X | X | — | — |
| RI05 | — | X | — | X | — | — | — | — | — | X |
| RI06 | — | — | — | X | — | — | — | — | X | — |
| RF01 | — | — | X | X | — | X | X | X | — | X |
| RF02 | X | — | — | X | X | X | — | — | — | — |
| RF03 | — | — | — | X | — | — | X | X | — | — |
| RF04 | X | X | X | X | — | — | — | — | X | — |
| RF05 | X | X | — | — | — | — | — | — | — | X |
| RF06 | X | X | X | X | — | — | — | — | — | — |
| RF07 | — | — | X | X | — | X | — | — | — | X |
| RF08 | X | X | X | — | — | — | — | — | — | — |
| RF09 | X | — | — | X | X | X | X | X | — | — |
| RN01 | — | X | — | — | — | — | — | — | — | — |
| RN02 | — | — | X | — | — | — | — | — | — | — |
| RN03 | — | — | X | — | — | — | — | — | — | — |
| RN04 | — | — | X | — | — | — | — | — | — | — |
| RN05 | — | — | — | X | — | — | — | — | X | — |
| RN06 | — | — | — | X | — | — | X | X | — | — |
| RN07 | — | — | — | X | — | X | — | — | — | — |
| RN08 | — | — | — | X | — | — | — | — | — | — |
| RN09 | — | — | — | X | — | — | — | — | — | X |
| RN10 | — | — | — | X | — | — | — | — | — | — |
| RN11 | — | — | — | — | — | — | — | — | X | X |
| RN12 | — | — | — | — | — | — | — | — | X | — |

**Leyenda:** **PE**: Persona; **CL**: Cliente; **VE**: Vehículo; **OT**: Orden de trabajo; **ME**: Mecánico; **IN**: Intervención; **RE**: Repuesto; **US**: Uso de repuesto; **PR**: Presupuesto; **FA**: Factura.

### 6.2. Requisitos y relaciones (asociaciones y generalizaciones)

| Requisito | A01 | A02 | A03 | A04 | A05 | A06 | A07 | A08 | A09 | A10 | G01 | G02 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| RI01 | — | — | — | — | — | — | — | — | — | — | X | — |
| RI02 | X | — | — | — | — | — | — | — | — | — | — | — |
| RI03 | — | X | X | X | X | X | X | X | — | — | — | X |
| RI04 | — | — | — | — | — | X | X | — | — | — | — | — |
| RI05 | — | — | — | — | — | — | — | — | X | X | — | — |
| RI06 | — | — | — | — | — | — | — | X | — | — | — | — |
| RF01 | — | X | X | — | — | X | X | — | X | — | — | — |
| RF02 | — | — | X | X | X | — | — | — | — | — | — | X |
| RF03 | — | — | — | — | — | X | X | — | — | — | — | — |
| RF04 | X | X | — | — | — | — | — | X | — | — | X | — |
| RF05 | — | — | — | — | — | — | — | — | — | X | X | — |
| RF06 | X | X | — | — | — | — | — | — | — | — | X | — |
| RF07 | — | X | X | — | — | — | — | — | X | — | — | — |
| RF08 | X | — | — | — | — | — | — | — | — | — | X | — |
| RF09 | — | — | X | X | — | X | X | — | — | — | — | X |
| RN01 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN02 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN03 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN04 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN05 | — | — | — | — | — | — | — | X | — | — | — | — |
| RN06 | — | — | — | — | — | X | X | — | — | — | — | — |
| RN07 | — | — | X | — | — | — | — | — | — | — | — | — |
| RN08 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN09 | — | — | — | — | — | — | — | — | X | — | — | — |
| RN10 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN11 | — | — | — | — | — | — | — | — | — | — | — | — |
| RN12 | — | — | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** **G01**: Persona se especializa en Cliente; **G02**: Persona se especializa en Mecánico. **A01**: Cliente posee Vehículo; **A02**: Vehículo registra Orden; **A03**: Orden incluye Intervención; **A04**: Mecánico realiza Intervención; **A05**: Orden tiene asignado Mecánico; **A06**: Orden registra Uso de repuesto; **A07**: Uso de repuesto emplea Repuesto; **A08**: Orden tiene Presupuesto; **A09**: Orden genera Factura; **A10**: Cliente recibe Factura.

### 6.3. Requisitos y restricciones

| Requisito | C01 | C02 | C03 | C04 | C05 | C06 | C07 | C08 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| RI01 | — | — | — | — | — | — | — | X |
| RI02 | — | — | — | — | — | — | — | — |
| RI03 | — | — | — | — | — | — | — | X |
| RI04 | — | — | X | — | — | — | — | — |
| RI05 | — | — | — | — | — | X | — | — |
| RI06 | — | — | — | — | — | X | — | — |
| RF01 | — | — | — | — | — | X | — | — |
| RF02 | — | — | — | — | — | — | — | — |
| RF03 | — | — | X | — | — | — | — | — |
| RF04 | — | — | — | — | — | X | X | — |
| RF05 | — | — | — | — | — | X | — | — |
| RF06 | — | — | — | — | — | — | — | — |
| RF07 | — | — | — | — | — | — | — | — |
| RF08 | — | — | — | — | — | — | — | — |
| RF09 | — | — | — | — | — | — | — | — |
| RN01 | X | — | — | — | — | — | — | — |
| RN02 | X | — | — | — | — | — | — | — |
| RN03 | X | — | — | — | — | — | — | — |
| RN04 | X | — | — | — | — | — | — | — |
| RN05 | — | X | — | — | — | — | — | — |
| RN06 | — | — | X | — | — | — | — | — |
| RN07 | — | — | — | X | — | — | — | — |
| RN08 | — | — | — | X | — | — | — | — |
| RN09 | — | — | — | — | X | — | — | — |
| RN10 | — | — | — | — | X | — | — | — |
| RN11 | — | — | — | — | — | X | — | — |
| RN12 | — | — | — | — | — | — | X | — |

**Leyenda:** **C01**: Identificadores; **C02**: Autorización; **C03**: Reservas; **C04**: Finalización; **C05**: Cierre; **C06**: Importes; **C07**: Caducidad. **C08**: Especialización completa y solapada de Persona.

En la matriz de entidades, **Persona** se marca cuando se utilizan sus datos heredados. La herencia se explica en el apartado 5.1; la matriz de relaciones recoge diez asociaciones y dos generalizaciones. Las restricciones se marcan cuando el requisito expresa o utiliza directamente la condición o el cálculo indicado.

Al calcular horas, materiales e importes, se obtienen primero los subtotales por orden y después se combinan, para evitar contar varias veces la misma factura o intervención.

**Base de trabajo:** entregable anterior del grupo y correcciones del profesor sobre el modelo conceptual, los escenarios y la trazabilidad. Los datos de los escenarios son ficticios.

## Referencias

- **Norma del Proyecto de IISSI-1**, documentación de la asignatura.
- **Plantilla del README del proyecto**, documentación de la asignatura.
- **Tema 4. Requisitos para sistemas de información**, material docente de IISSI-1.
- **Tema 5. Introducción al modelo conceptual**, material docente de IISSI-1.

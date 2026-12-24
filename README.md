# MDAS — Práctica 1: Patrones de Diseño (Equipo 13)

Repositorio de la **Práctica 1 (Bloque 1: Patrones de Diseño)** de la asignatura **Modelado y Diseño Avanzado de Software (MDAS)** en la Escuela Politécnica Superior de Córdoba (Universidad de Córdoba).

El proyecto recoge cinco ejercicios prácticos implementados en **Java**, organizados por semanas, que aplican patrones de diseño creacionales y estructurales a distintos dominios de negocio.

---

## Resumen de patrones implementados

| Semana | Patrón | Categoría | Dominio / Caso de uso | Directorio |
| :---: | :--- | :--- | :--- | :--- |
| **Semana 1** | **Abstract Factory** | Creacional | Creación de menús de restaurante (consumo en local vs. para llevar) | [`semana1/`](semana1/) |
| **Semana 2** | **Adapter** | Estructural | Extensión de un maquetador básico de ficheros de texto con operaciones avanzadas | [`semana2/`](semana2/) |
| **Semana 3** | **Composite** | Estructural | Control y estimación de consumo y coste energético en un campus universitario | [`semana3/`](semana3/) |
| **Semana 4** | **Bridge** | Estructural | Catálogo unificado de muebles desacoplado de múltiples proveedores | [`semana4/`](semana4/) |
| **Semana 5** | **Façade** | Estructural | Buscador unificado de viajes grupales (transporte, alojamiento y actividades) | [`semana5/`](semana5/) |

---

## Estructura del repositorio

```text
mdas-practica1-equipo13/
├── semana1/                      # Patrón Abstract Factory
│   └── src/
│       ├── Main.java
│       ├── entidades/            # Plato, TipoPlato, TipoAcompanamiento
│       ├── factorias/            # FactoriaAbstracta, FactoriaRestaurante, FactoriaLlevar
│       └── productos/            # Menu, MenuSemanal, MenuTemporada
├── semana2/                      # Patrón Adapter
│   ├── archivos_prueba/          # Ficheros de texto de ejemplo y salida
│   └── src/                      # MaquetadorAvanzado, AdaptadorMaquetador, MaquetadorBasico, Main
├── semana3/                      # Patrón Composite
│   └── src/                      # Contador, AparatoElectrico, Espacio, Main
├── semana4/                      # Patrón Bridge
│   └── src/
│       ├── Main.java
│       ├── catalogos/            # CatalogoAbstracto, CatalogoMesas, CatalogoSofas
│       ├── dominio/              # Producto, Mesa, Sofa
│       └── proveedores/          # IProveedor, EmpresaA_Sofas, EmpresaB_Mesas, EmpresaC_Multiproducto
└── semana5/                      # Patrón Façade
    └── src/
        ├── Main.java
        ├── facade/               # BuscadorViajesFacade
        ├── models/               # Records inmutables (Vuelo, Autobus, Hotel, Apartamento, Actividad, ViajeOpciones)
        └── subsistemas/          # ServicioVuelos, ServicioAutobuses, ServicioHoteles,
                                  # ServicioApartamento, OficinaTurismoFechas, OficinaTurismoEventos
```

---

## Detalle de las implementaciones

### Semana 1 — Patrón Abstract Factory ([`semana1/`](semana1/))

Sistema de generación de menús de restaurante que permite crear familias de menús (**menú semanal** y **menú de temporada**) adaptadas a la modalidad de consumo (**en restaurante** o **para llevar**) sin que el código cliente conozca su composición interna.

- **Componentes principales:**
  - `factorias`: interfaz [`FactoriaAbstracta`](semana1/src/factorias/FactoriaAbstracta.java) y factorías concretas [`FactoriaRestaurante`](semana1/src/factorias/FactoriaRestaurante.java) y [`FactoriaLlevar`](semana1/src/factorias/FactoriaLlevar.java).
  - `productos`: clase abstracta [`Menu`](semana1/src/productos/Menu.java) y productos concretos [`MenuSemanal`](semana1/src/productos/MenuSemanal.java) y [`MenuTemporada`](semana1/src/productos/MenuTemporada.java).
  - `entidades`: clase [`Plato`](semana1/src/entidades/Plato.java) y enumerados [`TipoPlato`](semana1/src/entidades/TipoPlato.java) y [`TipoAcompanamiento`](semana1/src/entidades/TipoAcompanamiento.java).
- **Decisiones de diseño:**
  - **Encapsulación de reglas por modalidad:** `FactoriaRestaurante` compone el menú semanal con entrante, plato principal (con acompañamiento) y postre; `FactoriaLlevar` omite el postre y aplica dinámicamente un **recargo del 2 %** al precio de cada plato.
  - **Integridad de datos con enumerados:** `TipoPlato` (`ENTRANTE`, `PRINCIPAL`, `POSTRE`, `TEMPORADA`) y `TipoAcompanamiento` (`ENSALADA`, `PATATAS`, `NINGUNO`) evitan valores inválidos en tiempo de compilación.
  - **Comportamiento común en `Menu`:** gestiona la lista de platos con un límite máximo de entre 1 y 3 platos (`asignarPlato`, `obtenerPlatos`) y delega el cálculo del importe total en `calcularPrecio()`.
  - **Organización modular:** separación por paquetes (`entidades`, `productos`, `factorias`).

<details>
<summary>Ver diagrama de clases (Abstract Factory)</summary>

```mermaid
classDiagram
    class FactoriaAbstracta {
        <<interface>>
        +crearMenuSemanal(TipoAcompanamiento) Menu
        +crearMenuTemporada() Menu
    }
    class FactoriaRestaurante {
        +crearMenuSemanal(TipoAcompanamiento) Menu
        +crearMenuTemporada() Menu
    }
    class FactoriaLlevar {
        -aplicarRecargoLlevar(Plato) Plato
        +crearMenuSemanal(TipoAcompanamiento) Menu
        +crearMenuTemporada() Menu
    }
    class Menu {
        <<abstract>>
        #List~Plato~ platos
        +calcularPrecio()* double
        +obtenerPlatos() List~Plato~
        +asignarPlato(Plato) void
    }
    class MenuSemanal {
        +calcularPrecio() double
    }
    class MenuTemporada {
        +calcularPrecio() double
    }
    class Plato {
        -String nombre
        -double precio
        -TipoPlato tipo
        -TipoAcompanamiento acompanamiento
        +asignarPrecio(double) void
        +getPrecio() double
    }

    FactoriaAbstracta <|.. FactoriaRestaurante
    FactoriaAbstracta <|.. FactoriaLlevar
    Menu <|-- MenuSemanal
    Menu <|-- MenuTemporada
    Menu "1" o-- "1..3" Plato
    FactoriaAbstracta ..> Menu : crea
```

</details>

---

### Semana 2 — Patrón Adapter ([`semana2/`](semana2/))

Adaptación de un componente legado de manipulación básica de ficheros de texto ([`MaquetadorBasico`](semana2/src/MaquetadorBasico.java)) a una interfaz de operaciones avanzadas ([`MaquetadorAvanzado`](semana2/src/MaquetadorAvanzado.java)) que permite unir ficheros, combinar párrafos alternos por rangos de líneas y dividir un archivo en múltiples partes.

- **Componentes principales:**
  - [`MaquetadorAvanzado`](semana2/src/MaquetadorAvanzado.java) (*Target*): interfaz con `unirFicheros`, `combinarFicheros` y `separarFichero`.
  - [`AdaptadorMaquetador`](semana2/src/AdaptadorMaquetador.java) (*Adapter*): implementa `MaquetadorAvanzado` delegando en una instancia inyectada de `MaquetadorBasico`.
  - [`MaquetadorBasico`](semana2/src/MaquetadorBasico.java) (*Adaptee*): provee las primitivas `anadirTexto`, `extraerParrafo` y `dividirFichero`.
- **Decisiones de diseño:**
  - **Composición sobre herencia:** `AdaptadorMaquetador` recibe `MaquetadorBasico` por inyección en el constructor, facilitando su instanciación y pruebas desde el cliente.
  - **Preservación del código legado:** `MaquetadorBasico` se mantiene cerrado a modificaciones funcionales y sus primitivas se componen desde el adaptador.
  - **Abstracción para el cliente:** el cliente interactúa únicamente contra `MaquetadorAvanzado`.
  - **Colecciones dinámicas:** uso de `List<int[]>` para especificar rangos de extracción de párrafos y `List<Integer>` para múltiples puntos de corte.

<details>
<summary>Ver diagrama de clases (Adapter)</summary>

```mermaid
classDiagram
    class MaquetadorAvanzado {
        <<interface>>
        +unirFicheros(File, File) void
        +combinarFicheros(File, File, List) void
        +separarFichero(File, List~Integer~) void
    }
    class AdaptadorMaquetador {
        -MaquetadorBasico maquetadorBasico
        +AdaptadorMaquetador(MaquetadorBasico)
        +unirFicheros(File, File) void
        +combinarFicheros(File, File, List) void
        +separarFichero(File, List~Integer~) void
    }
    class MaquetadorBasico {
        +anadirTexto(File, String) void
        +extraerParrafo(File, int, int) String
        +dividirFichero(File, int) void
    }

    MaquetadorAvanzado <|.. AdaptadorMaquetador
    AdaptadorMaquetador --> MaquetadorBasico : delega
```

</details>

---

### Semana 3 — Patrón Composite ([`semana3/`](semana3/))

Sistema de control energético universitario que representa en estructura de árbol tanto dispositivos individuales (proyectores, ordenadores, iluminación, máquinas expendedoras) como espacios contenedores (salas, edificios y campus completos), calculando de forma transparente su consumo en kWh y su coste económico.

- **Componentes principales:**
  - [`Contador`](semana3/src/Contador.java) (*Component*): interfaz común con `calcularConsumoEstimado()` y `calcularCosteTotal(double precioKWh)`.
  - [`AparatoElectrico`](semana3/src/AparatoElectrico.java) (*Leaf*): calcula su consumo como `consumoPorHora * horasEnUso` y su coste a partir del precio por kWh.
  - [`Espacio`](semana3/src/Espacio.java) (*Composite*): mantiene una colección `List<Contador>` y agrega recursivamente el consumo y coste de todos sus hijos.
- **Decisiones de diseño:**
  - **Transparencia en consultas:** el cliente invoca `calcularConsumoEstimado()` y `calcularCosteTotal(precioKWh)` del mismo modo sobre un aparato individual, una sala, un edificio o todo el campus.
  - **Anidamiento ilimitado:** `Espacio` puede contener tanto `AparatoElectrico` como otros `Espacio` (por ejemplo, `Campus` → `Edificio A` → `Aula 101` + aparatos comunes).
  - **Seguridad en tiempo de compilación:** los métodos estructurales (`agregarComponente` y `eliminarComponente`) están definidos exclusivamente en `Espacio`, evitando que puedan añadirse elementos hijos a un `AparatoElectrico`.

<details>
<summary>Ver diagrama de clases (Composite)</summary>

```mermaid
classDiagram
    class Contador {
        <<interface>>
        +calcularConsumoEstimado() double
        +calcularCosteTotal(double precioKWh) double
    }
    class AparatoElectrico {
        -String nombre
        -double consumoPorHora
        -double horasEnUso
        +calcularConsumoEstimado() double
        +calcularCosteTotal(double precioKWh) double
    }
    class Espacio {
        -String nombre
        -String tipoEspacio
        -List~Contador~ componentes
        +agregarComponente(Contador) void
        +eliminarComponente(Contador) void
        +calcularConsumoEstimado() double
        +calcularCosteTotal(double precioKWh) double
    }

    Contador <|.. AparatoElectrico
    Contador <|.. Espacio
    Espacio o-- "*" Contador : contiene
```

</details>

---

### Semana 4 — Patrón Bridge ([`semana4/`](semana4/))

Sistema de catálogo de muebles que desacopla las consultas de los catálogos de la empresa de los distintos proveedores externos (especializados en sofás, en mesas o multiproducto), permitiendo consultar, ordenar por precio y consolidar stock entre varias empresas.

- **Componentes principales:**
  - `catalogos` (*Abstracción*): [`CatalogoAbstracto`](semana4/src/catalogos/CatalogoAbstracto.java), [`CatalogoSofas`](semana4/src/catalogos/CatalogoSofas.java) y [`CatalogoMesas`](semana4/src/catalogos/CatalogoMesas.java).
  - `proveedores` (*Implementación*): interfaz [`IProveedor`](semana4/src/proveedores/IProveedor.java) y proveedores concretos [`EmpresaA_Sofas`](semana4/src/proveedores/EmpresaA_Sofas.java), [`EmpresaB_Mesas`](semana4/src/proveedores/EmpresaB_Mesas.java) y [`EmpresaC_Multiproducto`](semana4/src/proveedores/EmpresaC_Multiproducto.java).
  - `dominio`: clase abstracta [`Producto`](semana4/src/dominio/Producto.java) y especializaciones [`Sofa`](semana4/src/dominio/Sofa.java) y [`Mesa`](semana4/src/dominio/Mesa.java).
- **Decisiones de diseño:**
  - **Desacoplamiento e independencia evolutiva (OCP):** la jerarquía de catálogos y la de proveedores pueden extenderse de forma independiente (nuevos catálogos o nuevos proveedores) sin modificar el código existente.
  - **Agregación múltiple en la abstracción:** `CatalogoAbstracto` gestiona una colección dinámica `List<IProveedor>` (`agregarProveedor`), lo que permite combinar inventarios de varias empresas en tiempo de ejecución.
  - **Interfaz única de proveedor:** `IProveedor` declara tanto búsquedas comunes como específicas (`buscarSofaPorPlazas`, `buscarMesasPorDimensiones`, `obtenerTodoElStock`); los proveedores especializados devuelven listas vacías para las categorías que no comercializan.
  - **Consolidación de stock por identificador:** `buscarOrdenadoPorStock()` agrupa los productos de todos los proveedores mediante un `Map<String, Producto>` indexado por `id`, sumando las unidades de un mismo artículo disponible en más de una empresa y ordenando de mayor a menor stock.
  - **Jerarquía de dominio separada:** `Producto` centraliza los atributos comunes (`id`, `nombre`, `precio`, `unidades`, `material`, `color`), delegando los atributos específicos en `Sofa` (`plazas`) y `Mesa` (`dimensiones`).

<details>
<summary>Ver diagrama de clases (Bridge)</summary>

```mermaid
classDiagram
    class CatalogoAbstracto {
        <<abstract>>
        #List~IProveedor~ proveedores
        +agregarProveedor(IProveedor) void
        +buscarComun(String, double, double, String) List~Producto~
        +buscarOrdenadoPorPrecio() List~Producto~
        +buscarOrdenadoPorStock() List~Producto~
    }
    class CatalogoSofas {
        +buscarPorPlazas(int) List~Sofa~
    }
    class CatalogoMesas {
        +buscarPorDimensiones(String) List~Mesa~
    }
    class IProveedor {
        <<interface>>
        +buscarComun(String, double, double, String) List~Producto~
        +buscarSofaPorPlazas(int) List~Sofa~
        +buscarMesasPorDimensiones(String) List~Mesa~
        +obtenerTodoElStock() List~Producto~
    }
    class EmpresaA_Sofas
    class EmpresaB_Mesas
    class EmpresaC_Multiproducto
    class Producto {
        <<abstract>>
        #String id
        #String nombre
        #double precio
        #int unidades
        #String material
        #String color
    }
    class Sofa {
        -int plazas
    }
    class Mesa {
        -String dimensiones
    }

    CatalogoAbstracto <|-- CatalogoSofas
    CatalogoAbstracto <|-- CatalogoMesas
    CatalogoAbstracto o-- "*" IProveedor : delega
    IProveedor <|.. EmpresaA_Sofas
    IProveedor <|.. EmpresaB_Mesas
    IProveedor <|.. EmpresaC_Multiproducto
    Producto <|-- Sofa
    Producto <|-- Mesa
```

</details>

---

### Semana 5 — Patrón Façade ([`semana5/`](semana5/))

Buscador unificado de viajes grupales que oculta la interacción con seis subsistemas independientes de transporte, alojamiento y turismo detrás de una única fachada simplificada.

- **Componentes principales:**
  - `facade`: [`BuscadorViajesFacade`](semana5/src/facade/BuscadorViajesFacade.java), con el punto de entrada `buscarViajeGrupal(fechaInicio, fechaFin, origen, destino)`.
  - `subsistemas`:
    - **Transporte:** [`ServicioVuelos`](semana5/src/subsistemas/ServicioVuelos.java) y [`ServicioAutobuses`](semana5/src/subsistemas/ServicioAutobuses.java).
    - **Alojamiento:** [`ServicioHoteles`](semana5/src/subsistemas/ServicioHoteles.java) y [`ServicioApartamento`](semana5/src/subsistemas/ServicioApartamento.java).
    - **Actividades:** [`OficinaTurismoFechas`](semana5/src/subsistemas/OficinaTurismoFechas.java) y [`OficinaTurismoEventos`](semana5/src/subsistemas/OficinaTurismoEventos.java).
  - `models`: `record` inmutables [`Vuelo`](semana5/src/models/Vuelo.java), [`Autobus`](semana5/src/models/Autobus.java), [`Hotel`](semana5/src/models/Hotel.java), [`Apartamento`](semana5/src/models/Apartamento.java), [`Actividad`](semana5/src/models/Actividad.java) y [`ViajeOpciones`](semana5/src/models/ViajeOpciones.java).
- **Decisiones de diseño:**
  - **Interfaz simplificada única:** el cliente interactúa exclusivamente con `BuscadorViajesFacade.buscarViajeGrupal(...)` sin acoplarse a ninguno de los seis subsistemas internos.
  - **Separación en tres bloques funcionales:** transporte, alojamiento y actividades turísticas se consultan y consolidan desde la fachada.
  - **Absorción de interfaces heterogéneas:** las dos oficinas de turismo requieren parámetros distintos (`buscarPorFecha` por intervalo de fechas frente a `buscarPorTipoEvento` por categoría); la fachada resuelve cómo invocar cada una (consultando por defecto eventos `"Cultural"`), liberando al cliente de esa lógica.
  - **Transferencia inmutable de resultados:** uso de `record` de Java y del objeto contenedor `ViajeOpciones` para devolver de forma limpia y segura todos los resultados consolidados.

<details>
<summary>Ver diagrama de clases (Façade)</summary>

```mermaid
classDiagram
    class BuscadorViajesFacade {
        -ServicioVuelos servicioVuelos
        -ServicioAutobuses servicioAutobuses
        -ServicioHoteles servicioHoteles
        -ServicioApartamento servicioApartamento
        -OficinaTurismoFechas oficinaTurismoFechas
        -OficinaTurismoEventos oficinaTurismoEventos
        +buscarViajeGrupal(LocalDate, LocalDate, String, String) ViajeOpciones
    }
    class ServicioVuelos {
        +buscarVuelo(String, String, LocalDate) List~Vuelo~
    }
    class ServicioAutobuses {
        +buscarAutobus(String, String, LocalDate) List~Autobus~
    }
    class ServicioHoteles {
        +buscarHotel(String, LocalDate, LocalDate) List~Hotel~
    }
    class ServicioApartamento {
        +buscarApartamento(String, LocalDate) List~Apartamento~
    }
    class OficinaTurismoFechas {
        +buscarPorFecha(LocalDate, LocalDate) List~Actividad~
    }
    class OficinaTurismoEventos {
        +buscarPorTipoEvento(String) List~Actividad~
    }
    class ViajeOpciones {
        <<record>>
    }

    BuscadorViajesFacade --> ServicioVuelos
    BuscadorViajesFacade --> ServicioAutobuses
    BuscadorViajesFacade --> ServicioHoteles
    BuscadorViajesFacade --> ServicioApartamento
    BuscadorViajesFacade --> OficinaTurismoFechas
    BuscadorViajesFacade --> OficinaTurismoEventos
    BuscadorViajesFacade ..> ViajeOpciones : devuelve
```

</details>

---

## Requisitos y ejecución

- **Requisitos:** JDK 16 o superior (recomendado **JDK 17 LTS** o **JDK 21 LTS**, necesario por el uso de `record` y `Stream.toList()`).

Cada semana es un módulo independiente y puede compilarse y ejecutarse desde la raíz del repositorio:

```bash
# Semana 1 — Abstract Factory
javac -d out/semana1 $(find semana1/src -name '*.java')
java -cp out/semana1 Main

# Semana 2 — Adapter (genera/actualiza los ficheros de prueba en semana2/archivos_prueba/)
javac -d out/semana2 $(find semana2/src -name '*.java')
java -cp out/semana2 Main

# Semana 3 — Composite
javac -d out/semana3 $(find semana3/src -name '*.java')
java -cp out/semana3 Main

# Semana 4 — Bridge
javac -d out/semana4 $(find semana4/src -name '*.java')
java -cp out/semana4 Main

# Semana 5 — Façade
javac -d out/semana5 $(find semana5/src -name '*.java')
java -cp out/semana5 Main
```

---

## Equipo y contribuyentes

Este repositorio ha sido desarrollado de forma colaborativa por el **Equipo 13**:

| Nombre | Usuario de GitHub | Principales contribuciones |
| :--- | :--- | :--- |
| **Sergio Sampedro Guerrero** | [@i22sagus](https://github.com/i22sagus) | Estructura de paquetes y entidades en **Semana 1** (`Plato`, `TipoPlato`, `TipoAcompanamiento`); `MaquetadorBasico` y correcciones de escritura en **Semana 2**; cliente `Main` en **Semana 3**; capa de dominio en **Semana 4** (`Producto`, `Mesa`, `Sofa`); modelos (`record`) y subsistemas de transporte (`ServicioVuelos`, `ServicioAutobuses`) en **Semana 5**. |
| **José Trujillo Medina** | [@i22trmej](https://github.com/i22trmej) | Jerarquía de factorías (`FactoriaAbstracta`, `FactoriaRestaurante`, `FactoriaLlevar`) y `Main` en **Semana 1**; interfaz `MaquetadorAvanzado` y base de `Main` en **Semana 2**; `Espacio` y actualización de `AparatoElectrico` en **Semana 3**; interfaz y proveedores (`IProveedor`, `EmpresaA_Sofas`, `EmpresaB_Mesas`, `EmpresaC_Multiproducto`) en **Semana 4**; fachada `BuscadorViajesFacade` y `Main` en **Semana 5**. |
| **Jorge González Vidal** | [@i82govij](https://github.com/i82govij) | Jerarquía de menús (`Menu`, `MenuSemanal`, `MenuTemporada`) en **Semana 1**; `AdaptadorMaquetador` y pruebas en `Main` en **Semana 2**; interfaz `Contador` y base de `AparatoElectrico` en **Semana 3**; jerarquía de catálogos (`CatalogoAbstracto`, `CatalogoMesas`, `CatalogoSofas`), mejoras en proveedores y `Main` en **Semana 4**; subsistemas de alojamiento y turismo (`ServicioHoteles`, `ServicioApartamento`, `OficinaTurismoFechas`, `OficinaTurismoEventos`) en **Semana 5**. |

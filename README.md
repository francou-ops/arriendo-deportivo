# Arriendo deportivo

Aplicación de escritorio para gestionar el arriendo de equipamiento deportivo. Permite administrar categorías, equipos y clientes, registrar arriendos, procesar devoluciones, controlar el stock y ver gráficos con los datos de la base.

Proyecto Final, Evaluación 3, Programación II, Universidad Católica de Temuco.

## Tecnologías

- Python 3.13 o superior
- SQLAlchemy ORM con SQLite
- Tkinter para la interfaz gráfica
- Matplotlib para los gráficos
- Patrón de diseño Factory Method

## Instalación y ejecución

Todos los comandos se ejecutan desde la carpeta del proyecto, porque la base de datos `arriendos.db` se crea en la carpeta desde donde se abre la aplicación.

### Opción 1: con pip

```bash
python -m venv .venv
```

Activar el entorno en macOS o Linux:

```bash
source .venv/bin/activate
```

Activar el entorno en Windows:

```bash
.venv\Scripts\activate
```

Instalar las dependencias y abrir la aplicación:

```bash
pip install -r requirements.txt
```

```bash
python main.py
```

### Opción 2: con uv

```bash
uv sync
```

```bash
uv run python main.py
```

Tkinter viene incluido con Python. En algunas distribuciones de Linux hay que instalarlo aparte, por ejemplo con el paquete `python3-tk`.

## Base de datos

La aplicación crea las tablas de SQLite al iniciar y guarda los datos en `arriendos.db`. El archivo se crea en la carpeta desde la que ejecutas los comandos. Los datos se conservan al cerrar y volver a abrir la aplicación.

### Cargar datos de ejemplo

Desde la carpeta del proyecto, ejecuta uno de estos comandos para cargar 3 categorías, 5 equipos, 3 clientes y 7 arriendos.

Con `uv`:

```bash
uv run python seeder.py
```

Con el entorno virtual activado:

```bash
python seeder.py
```

Si ya existe alguna categoría, el seeder muestra «La base ya tiene datos.» y omite la carga. Para empezar con una base vacía, cierra la aplicación, renombra `arriendos.db` a `arriendos_respaldo.db` y vuelve a abrirla. Puedes ejecutar el seeder de nuevo sobre esa base vacía.

## Modelo de datos

| Entidad | Atributos | Relaciones |
|---|---|---|
| `Categoria` | `id`, `nombre` (único), `descripcion` | Una categoría tiene muchos equipos |
| `Equipo` | `id`, `nombre`, `tipo`, `categoria_id`, `precio_diario`, `stock_total`, `stock_disponible` | Pertenece a una categoría y tiene muchos arriendos |
| `Cliente` | `id`, `nombre`, `correo` (único), `telefono` | Un cliente tiene muchos arriendos |
| `Arriendo` | `id`, `equipo_id`, `cliente_id`, `fecha_inicio`, `fecha_fin_prevista`, `cantidad`, `estado`, `costo_total` | Pertenece a un equipo y a un cliente |

Atributos agregados a los mínimos de la pauta:

- `Equipo.tipo`: guarda el tipo de equipo (`balon`, `raqueta`, `bicicleta` o `proteccion`) que usa el Factory Method.
- `Arriendo.costo_total`: guarda el costo al registrar el arriendo, para que el historial no cambie si después se edita el precio del equipo.

### Reglas de negocio

| Regla | Dónde se controla |
|---|---|
| `precio_diario > 0` | Validación en Python y `CheckConstraint` en la base |
| `stock_total >= 0` y `stock_disponible >= 0` | Validación en Python y `CheckConstraint` |
| El stock disponible no puede ser mayor que el total | `CheckConstraint`; al editar un equipo se mantienen las unidades arrendadas |
| La cantidad arrendada debe ser positiva y no superar el stock disponible | `registrar_arriendo` |
| El arriendo y el descuento de stock se guardan en la misma transacción | `registrar_arriendo` (un solo `commit`) |
| No se puede arrendar con un equipo o cliente inexistente | `registrar_arriendo` y claves foráneas activadas en `conexion.py` |
| La fecha de término no puede ser anterior a la de inicio | `registrar_arriendo` y `CheckConstraint` |
| Solo se devuelven arriendos activos, sin devoluciones duplicadas | `devolver_arriendo` |
| La devolución restituye exactamente las unidades arrendadas | `devolver_arriendo` |
| No se eliminan categorías con equipos, ni equipos o clientes con arriendos | `eliminar.py`, que informa al usuario |
| Estado del arriendo: `ACTIVO` o `DEVUELTO` | `CheckConstraint` |

## Estructura del proyecto

| Archivo | Contenido |
|---|---|
| `main.py` | Punto de entrada: crea las tablas y abre la ventana |
| `conexion.py` | Conexión a SQLite y activación de claves foráneas |
| `models.py` | Modelos ORM y sus relaciones |
| `crear_tablas.py` | Crea las tablas en la base |
| `insertar.py`, `actualizar.py`, `eliminar.py`, `consultar.py` | CRUD de categorías, clientes y equipos, y consultas |
| `arriendos.py` | Registro y devolución de arriendos |
| `factory.py` | Factory Method para los tipos de equipo |
| `graficos.py` | Gráficos de Matplotlib |
| `interfaz.py` | Ventana principal con pestañas |
| `vista_categorias.py`, `vista_clientes.py`, `vista_equipos.py`, `vista_arriendos.py`, `vista_graficos.py` | Pantallas de cada sección |
| `estilos.py` | Colores y estilos de la interfaz |
| `seeder.py` | Datos de ejemplo |

## Interfaz

La ventana tiene 5 pestañas:

| Pestaña | Qué permite hacer |
|---|---|
| Categorías | Crear, editar, eliminar y listar categorías |
| Clientes | Crear, editar, eliminar y listar clientes |
| Equipos | Crear, editar, eliminar y listar equipos; filtrar solo los disponibles |
| Arriendos | Registrar arriendos, procesar devoluciones y ver el historial o solo los activos |
| Gráficos | Ver los arriendos por categoría y los equipos con más arriendos |

Cada pestaña recarga sus datos desde la base al abrirla, y los errores se muestran con mensajes claros.

### Capturas

![Pestaña Categorías](capturas/categorias.png)

![Pestaña Clientes](capturas/clientes.png)

![Pestaña Equipos](capturas/equipos.png)

![Pestaña Arriendos](capturas/arriendos.png)

![Pestaña Gráficos](capturas/graficos.png)

## Gráficos

`graficos.py` genera dos gráficos con los datos reales de la base:

- **Arriendos por categoría.**
- **Equipos con mayor número de arriendos** (los 5 primeros).

Ambos cuentan operaciones de arriendo, no unidades: un arriendo de 3 balones suma 1. También incluyen los arriendos devueltos. Los equipos se agrupan por ID, porque dos equipos pueden tener el mismo nombre. `vista_graficos.py` los muestra dentro de la ventana con `FigureCanvasTkAgg`.

## Factory Method

### Por qué se usa

Cada tipo de equipo calcula su costo de forma distinta. Con Factory Method, el código de arriendos no necesita saber qué clase concreta está usando: pide el tipo a la fábrica y llama a `calcular_costo`. Para agregar un tipo nuevo se crea su clase y su fábrica, y se registra en `FABRICAS`, sin cambiar el código de arriendos.

### Partes del patrón

| Parte | Clases |
|---|---|
| Producto | `TipoEquipo` |
| Productos concretos | `Balon`, `Raqueta`, `Bicicleta`, `Proteccion` |
| Creador | `FabricaEquipo` |
| Creadores concretos | `FabricaBalon`, `FabricaRaqueta`, `FabricaBicicleta`, `FabricaProteccion` |

### Conexión con la base de datos

`Equipo.tipo` guarda el tipo como texto (por ejemplo, `bicicleta`). Al crear o editar un equipo, la fábrica valida el tipo y guarda su nombre normalizado. Al registrar un arriendo, `calcular_costo_arriendo` lee ese valor, `crear_tipo_equipo` lo convierte en el objeto correcto y el resultado se guarda en `Arriendo.costo_total`.

```python
arriendo.costo_total = round(calcular_costo_arriendo(arriendo))
```

### Reglas de costo

Los días se cuentan incluyendo el día de inicio y el de término, por lo que un arriendo de un solo día cuenta como 1 día. El costo se redondea a pesos enteros.

| Tipo | Fórmula |
|---|---|
| Balón | `precio_diario * dias * cantidad` |
| Raqueta | `precio_diario * dias * cantidad` |
| Bicicleta | `(precio_diario * dias + 10000) * cantidad` (garantía de $10.000 por unidad) |
| Protección | `precio_diario * dias * cantidad * 0.8` (descuento de 20%) |

## Pruebas

Pruebas mínimas de demostración de la pauta, realizadas desde la interfaz con la base vacía:

| Paso | Acción | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Crear categoría y equipo con stock total 5 | Stock disponible 5 | ✅ |
| 2 | Crear cliente y registrar arriendo de 2 unidades | Stock disponible 3; arriendo ACTIVO | ✅ |
| 3 | Intentar arrendar 4 unidades adicionales | Operación rechazada; stock sigue en 3 | ✅ |
| 4 | Devolver el arriendo de 2 unidades | Stock disponible 5; estado DEVUELTO | ✅ |
| 5 | Intentar devolver el mismo arriendo | Operación rechazada; stock sigue en 5 | ✅ |
| 6 | Cerrar y reabrir la aplicación; mostrar gráficos | Datos persistentes y gráficos basados en la BD | ✅ |

Otras validaciones probadas:

- Fechas con formato incorrecto o con término anterior al inicio.
- Cantidad en cero, negativa o con texto.
- Equipo o cliente inexistente.
- Eliminar una categoría que tiene equipos.
- Reducir el stock total por debajo de las unidades arrendadas.
- Editar el precio de un equipo no cambia el costo de arriendos ya registrados.

## Fuentes consultadas

- Claude (Anthropic), asistente de IA: fuente de información sobre Factory Method, Tkinter y Matplotlib, y apoyo en la redacción del README.
- Documentación de Tkinter: https://docs.python.org/3/library/tkinter.html
- Documentación de los widgets `ttk` (`Notebook`, `Treeview`, `Combobox`): https://docs.python.org/3/library/tkinter.ttk.html
- Matplotlib, gráficos dentro de Tkinter: https://matplotlib.org/stable/gallery/user_interfaces/embedding_in_tk_sgskip.html
- Matplotlib, gráficos de barras horizontales: https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.barh.html
- Documentación de SQLAlchemy ORM: https://docs.sqlalchemy.org/en/21/orm/

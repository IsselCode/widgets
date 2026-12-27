# Muestra datos y agrega filtros

Crea un directorio de clientes, un inventario o un listado de pedidos. Puedes comparar registros en una tabla, mostrar un estado de un vistazo y dejar que la persona reduzca los resultados a lo que necesita.

![Directorio de clientes con opciones Todos, Activos y Archivados sobre una tabla de registros.](../images/desktop-light-v4.png)

## Elige cómo presentar los registros

| Si necesitas… | Puedes usar… |
| --- | --- |
| Comparar valores en varias columnas | Una tabla con encabezados visibles y filas desplazables. [Tabla](../referencia/widgets/issel-table-widget.md) |
| Mostrar un estado breve como Activo o Archivado | Una etiqueta destacada en la tabla o junto al nombre. [Etiquetas de estado](../referencia/widgets/issel-pill.md) |
| Dejar que la persona acote los resultados | Una barra horizontal con filtros como Todos, Activos y Archivados. [Barra de filtros](../referencia/widgets/issel-filter-bar.md) |
| Indicar que la consulta sigue en curso | Marcadores de carga con la forma del contenido o un indicador de progreso. [Shimmer](../referencia/widgets/issel-shimmer.md) · [Progreso circular](../referencia/widgets/issel-circular-progress-indicator.md) |

La app proporciona los registros y aplica la búsqueda o el filtro seleccionado. Si la consulta termina sin coincidencias, puedes mostrar un mensaje y una acción para limpiar el filtro. Si falla, puedes ofrecer un botón para volver a intentar.

## Usa el espacio disponible

Una tabla funciona bien cuando hay espacio para comparar columnas. Para mostrar los mismos datos en un teléfono, puedes convertir cada registro en una fila con su nombre y su estado. Si las columnas son esenciales, puedes conservar la tabla con desplazamiento horizontal. [Ejemplo de tabla adaptable](../ejemplos/03-componentes-reutilizables.md)

El formulario de clientes muestra cómo conectar un listado con la selección de un registro y las acciones de guardado de la app. [Ejemplo completo](../ejemplos/02-formulario-clientes.md)

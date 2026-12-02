# Reporte CRM en Power BI: ventas, clientes y campañas A/B

Reporte de Power BI para una empresa de retail que responde tres preguntas: cuánto y qué se vende, quiénes compran y si vuelven, y si las campañas de marketing generan compras que no habrían ocurrido sin ellas.

Los datos son ficticios y se crearon para práctica.

![Hoja Ventas](capturas/ventas.png)

## Hallazgos principales

- **Ventas:** $2,672.30 en 30 pedidos entregados, con un margen bruto de 39.2 % y un ticket promedio de $89.08.
- **Clientes:** el 80 % de los compradores volvió a comprar en algún mes posterior a su primera compra, y la proporción de recurrentes crece de 50 % en marzo a 83 % en octubre.
- **Campañas:** los clientes que recibieron una campaña convirtieron 66.7 % frente a 37.5 % del grupo de control, un **uplift de +29.2 puntos porcentuales** y **$573.90 de importe incremental** atribuible a las campañas.

## Hojas del reporte

| Hoja | Qué responde | Contenido |
|---|---|---|
| **Ventas** | Cuánto se vende, qué productos y con qué margen | KPIs de ventas y margen, top 10 de productos, ventas por categoría y canal, evolución mensual frente al mes anterior y matriz categoría > producto |
| **Clientes** | Quién compra y si vuelve a comprar | Compradores, clientes nuevos y recurrentes, ventas por ciudad, compradores por canal preferido y detalle por cliente con días desde la última compra |
| **Campañas** | Si las campañas generan compras adicionales | Embudo de contacto a compra, conversión de Tratamiento vs. Control por campaña, uplift y ranking de campañas por impacto |

| Clientes | Campañas |
|---|---|
| ![Hoja Clientes](capturas/clientes.png) | ![Hoja Campañas](capturas/campanas.png) |

## Modelo de datos

Modelo en estrella con dos tablas de hechos que comparten las dimensiones de fecha y clientes.

| Tabla | Tipo | Contenido |
|---|---|---|
| `Fact_Ventas` | Hechos | Líneas de pedido (unión de pedidos y su detalle): cantidad, precio, descuento, canal y estado |
| `Fact_Contactos_Campana` | Hechos | Cada contacto de una campaña: si respondió, si compró después, importe y grupo del experimento |
| `Dim_Clientes` | Dimensión | Ciudad, canal preferido, fecha de registro y estado |
| `Dim_Productos` | Dimensión | Categoría, precio de lista y costo unitario |
| `Dim_Campana` | Dimensión | Canal, vigencia e incentivo de cada campaña |
| `Dim_Fecha` | Dimensión | Calendario generado en Power Query |

## Medidas DAX

El modelo tiene 39 medidas en la tabla `Medidas`, organizadas en tres carpetas. Algunas de las más relevantes:

- **Ventas:** las ventas, el costo y el margen consideran solo pedidos entregados, para no contar pedidos cancelados, devueltos o pendientes. Incluye la variación frente al mes anterior y el acumulado del año.
- **Clientes:** un cliente es **recurrente** si en algún mes del periodo compró teniendo una compra anterior. Con un solo mes seleccionado responde "¿quiénes ya habían comprado antes?", y con todo el periodo, "¿quiénes volvieron a comprar?". La primera compra se busca en todo el historial e ignora los filtros de producto y categoría.
- **Campañas (prueba A/B):** la conversión de cada grupo se calcula siempre sobre su propio grupo, aunque el usuario filtre por grupo. El **uplift** es la diferencia de conversión entre Tratamiento y Control, y el **importe incremental** compara el importe por contacto de cada grupo, para no favorecer al grupo más grande.

## Tecnologías

- **SQL Server:** base de datos de origen (`SQLCRM_Practica`).
- **Power Query:** limpieza, unión de pedidos con su detalle y tabla calendario.
- **DAX:** medidas de negocio e inteligencia de tiempo.
- **Power BI Desktop**, en formato **PBIP** (proyecto de texto), con un tema visual propio.

## Cómo abrirlo

1. Clona el repositorio y abre `Proyecto_CRM.pbip` con Power BI Desktop.
2. Para actualizar los datos se necesita la base `SQLCRM_Practica` en un SQL Server. Cambia el nombre del servidor en Transformar datos > Configuración del origen de datos.

## Estructura

```
Proyecto_CRM.pbip                 Archivo que abre el proyecto
Proyecto_CRM.SemanticModel/       Modelo: tablas, relaciones, Power Query y medidas (archivos .tmdl)
Proyecto_CRM.Report/              Reporte: hojas, visuales y tema
capturas/                         Imágenes del reporte
```

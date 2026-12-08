# RetailPro – Proyecto de Data Analytics

## Descripción

RetailPro es un proyecto de análisis de datos orientado a estudiar el comportamiento comercial de una empresa, utilizando información de ventas, clientes, productos y categorías.

El objetivo es organizar los datos, realizar consultas SQL y desarrollar análisis que permitan obtener información útil para la toma de decisiones.

## Objetivos

- Analizar la facturación y el comportamiento de las ventas.
- Identificar los productos con mayor facturación.
- Relacionar información de clientes, productos y categorías.
- Preparar los datos para su visualización.
- Construir indicadores y medidas para el análisis comercial.

## Herramientas utilizadas

- SQL Server.
- SQL Server Management Studio (SSMS).
- Power BI.
- DAX.
- GitHub.

## Archivos del proyecto

- `ventas_tech_db.sql`: creación y carga de la base de datos.
- `m4_consultas_negocio.sql`: consultas de análisis comercial.
- `m5_consultas_joins.sql`: consultas para relacionar las tablas.
- `Pipeline_ETL_Tarulli_Florencia.pbix`: archivo de Power BI del proyecto.

## Cómo ejecutar los scripts SQL

1. Abrir SQL Server Management Studio.
2. Conectarse al servidor de SQL Server.
3. Abrir el archivo `ventas_tech_db.sql`.
4. Ejecutar el script para crear y cargar la base de datos.
5. Abrir y ejecutar `m4_consultas_negocio.sql` para analizar los resultados comerciales.
6. Ejecutar `m5_consultas_joins.sql` para consultar información relacionada entre las tablas.

## Análisis en Power BI

El proyecto utiliza Power BI para preparar y visualizar la información comercial.

Se desarrollaron relaciones entre tablas, medidas DAX e indicadores para analizar las ventas, los resultados acumulados y la comparación entre períodos.

## Resultado del proyecto

El trabajo permite integrar SQL y Power BI para transformar datos en información útil para el análisis comercial y la toma de decisiones.

## Autora

Florencia Tarulli

Proyecto realizado como parte de la formación en Data Analytics.
## Resultados principales del análisis SQL

En el análisis correspondiente a marzo de 2024 se obtuvieron los siguientes resultados:

- Facturación total: $6.444.
- Cantidad de pedidos: 10.
- Ticket promedio: $644,40.
- Producto con mayor facturación: ID 1, con $3.600, equivalente al 55,9% de las ventas totales.

Estos resultados permiten identificar los productos con mayor participación en la facturación y aportan información para la toma de decisiones comerciales.

## Modelo de datos

El proyecto utiliza un modelo relacional compuesto por cinco tablas principales:

- **Clientes:** contiene la información de los clientes.
- **Categorías:** organiza los productos por tipo.
- **Productos:** almacena los datos y precios de los productos.
- **Territorios:** identifica las regiones y zonas de venta.
- **Ventas:** registra las operaciones comerciales realizadas.

Las relaciones entre estas tablas permiten integrar la información y realizar consultas para analizar las ventas desde distintas perspectivas.

## Próximos pasos

Como continuación del proyecto, se propone:

- Ampliar el análisis incorporando nuevos períodos de ventas.
- Profundizar el análisis por región, categoría y canal de venta.
- Mejorar las visualizaciones del dashboard en Power BI.
- Utilizar los indicadores obtenidos para identificar oportunidades de mejora comercial.

El objetivo es seguir desarrollando el proyecto para obtener información cada vez más completa y útil para la toma de decisiones.

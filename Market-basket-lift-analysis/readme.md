# 📊 Análisis de Insights de Ventas con SQL

Este proyecto consiste en un análisis exploratorio de datos (EDA) sobre un dataset de tickets de ventas, utilizando **SQL** como herramienta principal. El objetivo es extraer insights accionables del negocio siguiendo un enfoque estructurado: de lo general a lo específico.

## 🎯 Objetivo

Realizar un análisis integral del negocio que permita responder preguntas clave sobre ventas, tendencias, productos, clientes y pedidos, facilitando la toma de decisiones basada en datos.

## 🧭 Metodología

El análisis sigue un enfoque progresivo en cuatro grandes bloques:

1. **Entendimiento de los datos**
2. **Ventas y tendencia**
3. **Productos y secciones**
4. **Clientes y pedidos**

## 📁 Contenido del análisis

### 0. Entendiendo los datos
- Exploración inicial de la tabla `tickets` para comprender su estructura y contenido.

### 1. Ventas y tendencia
- **Ingreso total** generado por el negocio.
- **Tendencia mensual de ingresos** para identificar estacionalidad y crecimiento.

### 2. Productos y secciones
- **Rendimiento por departamento** y **por sección**.
- **Top 10 productos más vendidos** (por cantidad).
- **Top 10 productos con mayor ingreso** generado.

### 3. Clientes y pedidos
- **Top 20 clientes** por ingresos.
- **Compra media por cliente**.
- **Total de pedidos** realizados.
- **Valor promedio por pedido**.

## 🛠️ Herramientas utilizadas

- **SQL** (SQLite) — consultas con `SELECT`, `SUM`, `AVG`, `COUNT`, `GROUP BY`, `ORDER BY`, `LIMIT`, subconsultas y funciones de fecha como `strftime`.

## 📌 Insights clave

*(Completá esta sección con los hallazgos más relevantes que hayas obtenido al ejecutar las consultas, por ejemplo:)*

- El ingreso total del período analizado fue de **$X**.
- El mes con mayor ingreso fue **YYYY-MM**, con **$X**.
- El departamento **X** concentra la mayor parte de las ventas.
- El producto **X** es el más vendido en cantidad, mientras que **Y** genera más ingresos.
- El valor promedio por pedido es de **$X**, y la compra media por cliente es de **$X**.

## 📎 Anexo: Chuleta de sintaxis SQL

El repositorio incluye una guía rápida con la sintaxis básica de una consulta SQL:

```sql
SELECT          -- Campos a extraer
    id_cliente, SUM(ventas) AS ventas_cliente
FROM            -- Tabla de origen
    ventas
WHERE           -- Filtros (opcional)
    pais = 'ESPAÑA'
GROUP BY        -- Agrupación (opcional)
    id_cliente
ORDER BY        -- Orden de salida
    ventas_cliente DESC
LIMIT           -- Cantidad máxima de filas
    10;

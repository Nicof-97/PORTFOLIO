# Análisis de canasta de compra y venta cruzada

¿Qué producto conviene sugerir cuando un cliente agrega cilantro orgánico a su pedido? En la muestra, el **25,4 % de los pedidos con cilantro orgánico también incluyó limones**. La presencia de limones fue 3,6 veces más frecuente en esos pedidos que en el conjunto de la muestra.

Una prueba comercial posible sería sugerir limones a una parte de los clientes que agregan cilantro y comparar sus compras con las de un grupo de control. El cilantro aparece en el 3,5 % de los pedidos analizados, un dato importante para estimar el alcance de la prueba.

## Cómo se hizo el análisis

El análisis de ventas en SQL abarca ingresos mensuales, desempeño por departamento y sección, productos más vendidos y valor promedio por pedido. Para estudiar las compras conjuntas, el notebook agrupa los productos por pedido y calcula con Python el soporte, la confianza y el *lift* de las combinaciones. La tabla final vincula las reglas con los identificadores de producto, sección y departamento.

[Ver el notebook](notebooks/TPE_MarketBasketAnalysis_colab.ipynb) · [Leer el informe de ventas](Informe%20de%20situacion/An%C3%A1lisis%20de%20Insights.docx) · [Abrir Power BI (puede requerir acceso)](https://app.powerbi.com/groups/me/reports/ec40b2cb-b0d6-4919-902b-10ab9fc0558c?ctid=58a87e73-fe24-4b16-ab92-6a065fa3f682&pbi_source=linkShare)

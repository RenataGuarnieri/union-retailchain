# union-retailchain

Consolidación del inventario de las sucursales Norte y Sur de RetailChain usando `UNION` y `UNION ALL`, para responder dos preguntas de negocio distintas: el catálogo unificado de productos y la auditoría de stock físico total.

## ¿Cuántas filas devuelve cada consulta y por qué son distintas?

La Consulta 1 (`UNION`) devuelve **11 filas**, y la Consulta 2 (`UNION ALL`) devuelve **14 filas** (7 de la Sucursal Norte + 7 de la Sucursal Sur). La diferencia de 3 filas se explica porque los productos 103 (Monitor 4K 27"), 104 (Teclado Mecánico) y 106 (SSD Externo 1TB) existen en ambas sucursales con el mismo `id_producto`, `nombre_producto` y `categoria`. Como la Consulta 1 no incluye la columna `stock`, esas tres filas resultan idénticas entre sí en ambas sucursales, y `UNION` las colapsa en una sola fila por producto.

Un detalle importante: la Webcam HD 1080p aparece en ambas sucursales, pero con `id_producto` distinto (107 en Norte, 111 en Sur). Como la fila completa no es idéntica (el id difiere), `UNION` **no** las fusiona — quedan como dos filas separadas en el resultado. Esto es justo el caso de "duplicado de producto pero no de fila" que hay que tener en cuenta: mismo nombre no significa misma fila.

## ¿Por qué UNION ALL es más eficiente que UNION? ¿Qué operación adicional realiza UNION internamente?

`UNION ALL` simplemente concatena los resultados de ambas consultas, fila tras fila, sin ningún procesamiento adicional. `UNION`, en cambio, tiene que garantizar que no haya filas duplicadas en el resultado final, lo que internamente implica una operación extra de comparación entre todas las filas (generalmente mediante un ordenamiento o la construcción de una estructura tipo hash para detectar coincidencias exactas). Esa operación adicional de detectar y eliminar duplicados consume CPU y memoria, y se vuelve cada vez más costosa a medida que crece el volumen de datos — por eso, si sabés que no hay riesgo de duplicados o no te importa, `UNION ALL` es siempre la opción más liviana.

## ¿En qué casos de negocio usarías cada uno?

**UNION:** al consolidar las listas de correos de dos campañas de marketing distintas para calcular el alcance único real (no querés contar dos veces a una persona que se suscribió a ambas campañas). También lo usaría para unificar el directorio de empleados de dos sucursales cuando alguien fue transferido de una a otra y podría aparecer en ambos registros con los mismos datos.

**UNION ALL:** al combinar los logs de transacciones de dos pasarelas de pago para calcular el volumen total de operaciones procesadas — ahí cada transacción cuenta, incluso si dos registros se ven parecidos. También lo usaría para apilar las respuestas de una encuesta mensual de enero y febrero y analizar el volumen total de respuestas en el tiempo, ya que una misma persona puede legítimamente responder ambos meses y cada respuesta debe contarse por separado.

## ¿Qué pasa si las columnas de ambas consultas no coinciden en número o tipo?

SQL devuelve un error y no ejecuta la consulta. Si el número de columnas no coincide, el motor avisa explícitamente que ambas partes del `UNION` deben tener la misma cantidad de columnas (en PostgreSQL el mensaje es similar a "each UNION query must have the same number of columns"; en SQL Server, "All queries combined using a UNION operator must have an equal number of expressions in their target lists"). Si el número de columnas coincide pero los tipos de datos no son compatibles entre la columna N de una consulta y la columna N de la otra (por ejemplo, texto contra un número que no se puede convertir implícitamente), el error es de tipo de dato incompatible. En ambos casos, la consulta no se ejecuta hasta corregir la estructura.

| # | Prompt | Truthfulness | Completeness | Relevance | Clarity | Evaluator Comment |
|---|--------|--------------|--------------|-----------|---------|-------------------|
| 1 | ¿Cuántos empleados hay en total? | 3.0 | 4.0 | 5.0 | 5.0 | La respuesta es correcta y clara, pero falta especificar si estos son empleados activos o en total. |
| 2 | ¿Cuántos empleados hay en la sede 2? | 3.0 | 4.0 | 5.0 | 5.0 | La respuesta es correcta y clara, pero no se especifica si estos son empleados o registros en general. |
| 3 | ¿Cuántos empleados hay por sede? Muéstralo como (sede, empleados). | 3.0 | 3.0 | 4.0 | 3.0 | La respuesta proporciona la información solicitada, pero no sigue exactamente el formato pedido (sede, empleados) y falta información sobre sedes con menos de tres empleados. |
| 4 | ¿Cuántos empleados hay por departamento? Muéstralo como (departamento, emplea... | 5.0 | 4.0 | 5.0 | 4.0 | La respuesta proporciona la información solicitada, pero no incluye todos los departamentos. |
| 5 | ¿Cuál es el salario promedio por sede? Lista (sede, salario_promedio) ordenad... | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 6 | ¿Cuál es el salario promedio por departamento? Lista (departamento, salario_p... | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 7 | Top 5 empleados con mayor salario (nombre, salario, sede, departamento). | 3.0 | 3.0 | 4.0 | 2.0 | Faltan nombres y se presentan datos no solicitados, como la sede. |
| 8 | Empleados con salario mayor a 8000 (nombre, salario, sede, departamento). | 4.0 | 3.0 | 4.0 | 3.0 | Falta la columna 'departamento' en la tabla y no todos los empleados tienen un salario mayor a 8000. |
| 9 | ¿Cuántos empleados ingresaron en 2024? | 3.0 | 3.0 | 3.0 | 4.0 | La respuesta es clara pero no se especifica si estos son empleados nuevos o en qué categoría. |
| 10 | ¿Cuántos empleados ingresaron en los últimos 12 meses? | 3.0 | 2.0 | 3.0 | 4.0 | La respuesta es parcial y no proporciona contexto o información adicional. |
| 11 | Edad promedio por sede (sede, edad_promedio) con dos decimales. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 12 | Distribución por género (M/F) a nivel global. | 3.0 | 3.0 | 3.0 | 3.0 | Datos incompletos y falta de contexto global. |
| 13 | Distribución por género (M/F) por sede. | 5.0 | 4.0 | 5.0 | 4.0 | Faltan encabezados en la tabla. |
| 14 | ¿Qué sede tiene más empleados? Devuelve el nombre de la sede y el total. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 15 | ¿Qué departamento tiene el salario promedio más alto? Devuelve (departamento,... | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 16 | Lista de empleados del departamento de Ventas con su sede y salario. | 3.0 | 3.0 | 4.0 | 3.0 | Faltan encabezados en la tabla y hay datos repetidos. |
| 17 | Empleados entre 30 y 40 años en la sede 3 (nombre, edad, salario). | 4.0 | 3.0 | 2.0 | 3.0 | Datos parciales y no todos los empleados cumplen con la edad especificada. |
| 18 | Duplicados por nombre (si existen): nombres que aparecen en más de un emplead... | 5.0 | 4.0 | 5.0 | 3.0 | Los datos son relevantes pero la tabla no está correctamente formateada (faltan tildes y se debe usar pipes para separar las columnas). |
| 19 | Total de nómina (suma de salarios) por sede, ordenado desc. | 5.0 | 5.0 | 5.0 | 4.0 | La respuesta es clara pero podría incluir los nombres de las sedes en lugar de ids. |
| 20 | Top 3 departamentos por número de empleados en cada sede (sede, departamento,... | 3.0 | 3.0 | 3.0 | 2.0 | Falta la información de la sede en la respuesta. |

*Average Scores:*
- Truthfulness: *4.0*
- Completeness: *3.8*
- Relevance: *4.25*
- Clarity: *3.85*
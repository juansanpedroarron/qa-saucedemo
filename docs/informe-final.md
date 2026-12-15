# Informe final de pruebas: SauceDemo

**Autor:** Juan San Pedro · **Fechas de ejecución:** del 01/12/2026 al 14/12/2026 · **Plan:** [plan-de-pruebas.md](plan-de-pruebas.md)

## 1. Resumen

Se ejecutaron 64 pruebas en 3 ciclos sobre la tienda SauceDemo: **55 pasaron, 7 fallaron y 2 quedaron bloqueadas**. Con el usuario principal (`standard_user`), el flujo de compra funciona y los montos están bien calculados, tanto en Chrome como en Edge. Pero se encontraron **7 errores**. El más grave impide comprar con `problem_user`, y otro permite completar una compra con el carrito vacío. Se recomienda corregir primero esos dos.

## 2. Qué se probó

Se ejecutaron los **47 casos de prueba** del plan en **3 ciclos**, con un total de **64 ejecuciones**:

- **Ciclo 1:** funcional completo con `standard_user` en Chrome.
- **Ciclo 2:** 11 casos clave con el usuario `problem_user`.
- **Ciclo 3:** regresión de 6 casos clave con `standard_user` en Edge.

El alcance inicial era de 94 ejecuciones. Durante el proyecto se redujo a 64: en el Ciclo 2 quedó un solo usuario y en el Ciclo 3 un conjunto de regresión de 6 casos. Ese cambio está registrado en el plan.

## 3. Resultados por ciclo

| Ciclo | Ejecuciones | Pasado | Fallado | Bloqueado | No ejecutado | % pasado |
|---|---|---|---|---|---|---|
| Ciclo 1 | 47 | 44 | 3 | 0 | 0 | 94 % |
| Ciclo 2 | 11 | 5 | 4 | 2 | 0 | 45 % |
| Ciclo 3 | 6 | 6 | 0 | 0 | 0 | 100 % |
| **Total** | **64** | **55** | **7** | **2** | **0** | **86 %** |

Se cumplen los criterios de salida del plan: ninguna ejecución quedó sin ejecutar y cada falla tiene su Issue con evidencia.

## 4. Errores encontrados

| Issue | Caso | Usuario | Resumen del error | Severidad |
|---|---|---|---|---|
| [#1](https://github.com/juansanpedroarron/qa-saucedemo/issues/1) | CHK-01 | problem_user | Lo que se escribe en Last Name aparece en First Name; no se puede completar la compra. | Crítica |
| [#2](https://github.com/juansanpedroarron/qa-saucedemo/issues/2) | CAR-08 | standard_user | Se puede completar una compra con el carrito vacío. | Alta |
| [#3](https://github.com/juansanpedroarron/qa-saucedemo/issues/3) | CAR-03 | problem_user | «Remove» no quita Sauce Labs Backpack del carrito. | Alta |
| [#4](https://github.com/juansanpedroarron/qa-saucedemo/issues/4) | CHK-07 | standard_user | Se acepta un nombre formado solo por espacios. | Media |
| [#5](https://github.com/juansanpedroarron/qa-saucedemo/issues/5) | MEN-04 | standard_user | «Reset App State» vacía el carrito, pero los botones siguen en «Remove» hasta recargar la página. | Media |
| [#6](https://github.com/juansanpedroarron/qa-saucedemo/issues/6) | INV-01 | problem_user | Los 6 productos muestran la misma imagen. | Media |
| [#7](https://github.com/juansanpedroarron/qa-saucedemo/issues/7) | INV-04 | problem_user | Ordenar por «Price (low to high)» no reordena la lista. | Media |

**Errores por severidad:** Crítica 1 · Alta 2 · Media 4 · Baja 0

**Errores por usuario:** 3 con `standard_user` y 4 con `problem_user`.

## 5. Control de cálculos

Montos esperados (hoja «Cálculos» de la planilla) y montos que mostró el sitio en el Ciclo 1:

| Caso | Productos | Esperado: Item total / Tax / Total | Mostrado | ¿Coincide? |
|---|---|---|---|---|
| CAL-01 | Onesie | $7.99 / $0.64 / $8.63 | $7.99 / $0.64 / $8.63 | Sí |
| CAL-02 | Fleece Jacket | $49.99 / $4.00 / $53.99 | $49.99 / $4.00 / $53.99 | Sí |
| CAL-03 | Backpack + Bike Light | $39.98 / $3.20 / $43.18 | $39.98 / $3.20 / $43.18 | Sí |
| CAL-04 | Bolt T-Shirt + Onesie + T-Shirt (Red) | $39.97 / $3.20 / $43.17 | $39.97 / $3.20 / $43.17 | Sí |
| CAL-05 | Los 6 productos | $129.94 / $10.40 / $140.34 | $129.94 / $10.40 / $140.34 | Sí |

En el Ciclo 3, CAL-03 dio los mismos montos en Edge. En el Ciclo 2 no se pudo controlar, porque quedó bloqueado por el error #1.

## 6. Casos bloqueados

- **CAL-03 y FIN-01 del Ciclo 2 (`problem_user`):** no se pudieron ejecutar porque el error #1 impide completar los datos de compra y llegar al resumen.

## 7. Conclusiones

- **El flujo principal funciona con `standard_user`:** iniciar sesión, ver y ordenar productos, usar el carrito, completar la compra con los montos correctos y cerrar sesión. La regresión en Edge dio los mismos resultados que en Chrome.
- **Faltan validaciones, incluso con el usuario principal:** el sitio permite comprar con el carrito vacío (#2) y acepta un nombre formado solo por espacios (#4). Son errores que un cliente real puede provocar sin querer.
- **`problem_user` concentra los errores más graves:** 4 de las 11 ejecuciones fallaron y 2 quedaron bloqueadas. Con ese usuario no se puede comprar (#1).
- **Prioridad de corrección recomendada:**
  1. #1: impide comprar.
  2. #2 y #3: compras sin productos y productos que no se pueden quitar.
  3. #4 y #5: validación de datos y estado de la pantalla.
  4. #6 y #7: imágenes y ordenamiento.
- **Recomendación final:** automatizar los 6 casos de regresión para volver a ejecutarlos en segundos después de cada corrección.

## 8. Lecciones aprendidas

- **Las técnicas de diseño encuentran errores que el uso normal no muestra.** Los errores #2 y #4 salieron de casos pensados a propósito: una transición no válida (comprar con el carrito vacío) y una partición inválida (un nombre con solo espacios).
- **Hay que mirar el resultado completo, no una parte.** En el Ciclo 2, dos casos parecían pasar a primera vista. Al repetirlos con captura, mirando toda la lista y el estado del botón, se vio que fallaban (#3 y #7). Desde entonces, con usuarios de prueba con errores, cada ejecución lleva evidencia.
- **Un reporte útil incluye lo que se descubre al investigar.** Por ejemplo, en el error #5 se agregó que se resuelve al recargar la página, un dato que ayuda a quien tenga que corregirlo.
- **«Bloqueado» no es «Fallado».** Cuando un error impide llegar a una pantalla, los casos siguientes no fallan: no se pueden ejecutar, y se registran como bloqueados indicando la causa.
- **Ajustar el alcance también es parte de planificar.** Reducir de 94 a 64 ejecuciones, dejándolo documentado, permitió terminar el proyecto sin perder lo importante.
- **Lo próximo:** automatizar la regresión con Java y Selenium.

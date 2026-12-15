# Plan de pruebas: SauceDemo

**Autor:** Juan San Pedro · **Versión:** 1.0 · **Fecha:** diciembre de 2026

## 1. Objetivo

Verificar que las funciones principales de la tienda online SauceDemo hacen lo que se espera: iniciar sesión, ver productos, usar el carrito y completar una compra con los montos bien calculados. Los errores encontrados se documentan para que se puedan reproducir.

## 2. Sistema bajo prueba

- **Sitio:** https://www.saucedemo.com (Swag Labs), una tienda de demostración de Sauce Labs pensada para practicar pruebas de software.
- **Versión:** la publicada en el sitio en las fechas de ejecución. Como el sitio es externo, puede cambiar sin aviso.

## 3. Alcance

**Se prueba:**

| Módulo | Qué incluye | Casos |
|---|---|---|
| Inicio de sesión | Validaciones, usuario bloqueado, acceso por URL sin sesión | LOG-01 a LOG-11 |
| Productos | Lista, ordenamiento y detalle | INV-01 a INV-06 |
| Carrito | Agregar, quitar, ver y continuar comprando | CAR-01 a CAR-08 |
| Datos de compra | Campos obligatorios y valores límite | CHK-01 a CHK-08 |
| Resumen y cálculos | Productos del resumen, Item total, Tax y Total | CAL-01 a CAL-06 |
| Finalizar compra | Finalizar, volver y cancelar | FIN-01 a FIN-03 |
| Menú | All Items, About, Logout y Reset App State | MEN-01 a MEN-04 |
| Pie de página | Links a redes sociales | PIE-01 |

En total son **47 casos de prueba**: 21 de prioridad alta y 6 que forman el conjunto de regresión.

**No se prueba:** rendimiento y carga, seguridad en profundidad, accesibilidad, versión móvil, la API, la automatización, las funciones experimentales que el sitio pueda agregar, ni los usuarios de prueba `error_user`, `visual_user` y `performance_glitch_user`.

## 4. Enfoque y técnicas

Pruebas **manuales y funcionales de caja negra**, diseñadas con:

- **Partición de equivalencia:** datos válidos e inválidos en el inicio de sesión y en los datos de compra.
- **Valores límite:** contraseña con un carácter de menos y de más, producto más barato y más caro, carrito con 1 y con 6 productos, y campos de un solo carácter.
- **Tabla de decisión:** las 6 reglas del inicio de sesión, en la hoja «Tabla de decisión».
- **Transición de estados:** carrito y compra, de E0 (carrito vacío) a E4 (compra completada), en la hoja «Transición de estados».
- **Control de cálculos:** Item total, Tax y Total contra el cálculo esperado, en la hoja «Cálculos».
- **Pruebas de regresión:** 6 casos clave (LOG-01, LOG-07, CAR-01, CHK-03, CAL-03 y FIN-01) que se vuelven a ejecutar ante cualquier cambio. En este proyecto se ejecutan, además, en un segundo navegador.

## 5. Usuarios y datos de prueba

El sitio ofrece usuarios de prueba, todos con la contraseña `secret_sauce`:

| Usuario | Uso en el proyecto |
|---|---|
| `standard_user` | Referencia del comportamiento esperado (Ciclos 1 y 3) |
| `locked_out_user` | Casos de usuario bloqueado |
| `problem_user` | Ciclo 2 |
| `error_user`, `visual_user`, `performance_glitch_user` | Fuera del alcance de esta versión |

Los productos, los precios y la tasa de impuesto están en la hoja «Datos de prueba» de la planilla.

## 6. Entorno

- **Sistema operativo:** Windows.
- **Navegadores:** Google Chrome (Ciclos 1 y 2) y Microsoft Edge (Ciclo 3), en su última versión. La versión exacta se anota en cada ejecución.
- **Herramientas:** Excel para los casos y la ejecución, GitHub Issues para los errores y Recortes de Windows para las capturas.

## 7. Ciclos de ejecución

| Ciclo | Qué se ejecuta | Usuario | Navegador | Ejecuciones |
|---|---|---|---|---|
| Ciclo 1: funcional | Los 47 casos | `standard_user` | Chrome | 47 |
| Ciclo 2: otro usuario | 11 casos clave | `problem_user` | Chrome | 11 |
| Ciclo 3: regresión | Los 6 casos de regresión | `standard_user` | Edge | 6 |
| **Total** | | | | **64** |

## 8. Criterios de entrada y de salida

**Entrada:** el sitio está disponible, los casos están diseñados y revisados, y la planilla de ejecución está lista.

**Salida:**
- el 100 % de las ejecuciones tiene estado Pasado, Fallado o Bloqueado (ninguna queda en «No ejecutado»);
- cada ejecución fallada tiene su Issue con evidencia;
- el informe final está escrito.

## 9. Gestión de errores

Cada error se reporta como un **Issue de GitHub** con la plantilla «Reporte de error». La plantilla incluye caso de prueba, usuario, navegador, pasos, resultado esperado y obtenido, severidad y captura.

| Severidad | Cuándo se usa |
|---|---|
| Crítica | Impide completar una compra o iniciar sesión. |
| Alta | Una función importante da un resultado incorrecto, por ejemplo un monto mal calculado. |
| Media | Una función falla, pero hay otra forma de lograr lo mismo. |
| Baja | Error visual o de texto que no afecta el uso. |

Como el sitio es de demostración, nadie corrige los errores. Por eso los Issues quedan abiertos como registro.

## 10. Supuestos y riesgos

- **No hay un documento de requisitos.** Se toma como esperado el comportamiento con `standard_user` y lo habitual en una tienda online. Los casos que dependen de un supuesto lo dicen en su resultado esperado (CAR-08 y CHK-07).
- **Impuesto:** se supone Tax = Item total × 8 %, redondeado a 2 decimales. La regla sale del código público del sitio (github.com/saucelabs/sample-app-web).
- **Riesgos:** el sitio puede cambiar o no estar disponible. El carrito se guarda en el navegador, así que conviene usar «Reset App State» o cerrar sesión entre casos para empezar limpio.

## 11. Entregables

- Este plan de pruebas.
- La planilla `casos/casos-de-prueba-saucedemo.xlsx`, con casos, ejecución, cálculos y resumen.
- Los Issues de GitHub con los errores encontrados.
- Las capturas en la carpeta `evidencias/`.
- El informe final, en `docs/informe-final.md`.

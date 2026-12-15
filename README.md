# Pruebas manuales de SauceDemo

Proyecto de QA: planificación, diseño, ejecución y reporte de pruebas manuales sobre [SauceDemo](https://www.saucedemo.com), una tienda online de demostración pensada para practicar testing.

## Qué incluye

- **Plan de pruebas** con alcance, técnicas, ciclos, criterios de salida y gestión de errores.
- **47 casos de prueba** diseñados con partición de equivalencia, valores límite, tabla de decisión y transición de estados.
- **Control de cálculos** del resumen de compra: Item total, impuesto y total contra el cálculo esperado.
- **64 ejecuciones en 3 ciclos:** funcional, un usuario con comportamiento distinto y regresión en un segundo navegador.
- **Errores reportados como Issues**, con pasos para reproducir, severidad y evidencia.
- **Informe final** con resultados y conclusiones.

## Resultados

| Ciclo | Ejecuciones | Pasado | Fallado | Bloqueado |
|---|---|---|---|---|
| Ciclo 1: funcional (`standard_user`, Chrome) | 47 | 44 | 3 | 0 |
| Ciclo 2: otro usuario (`problem_user`, Chrome) | 11 | 5 | 4 | 2 |
| Ciclo 3: regresión (`standard_user`, Edge) | 6 | 6 | 0 | 0 |
| **Total** | **64** | **55** | **7** | **2** |

**7 errores encontrados** (1 crítico, 2 altos y 4 medios), cada uno reportado como [Issue](https://github.com/juansanpedroarron/qa-saucedemo/issues) con pasos para reproducirlo, severidad y evidencia. Los más importantes:

- Con `problem_user` no se puede completar una compra: lo que se escribe en Last Name aparece en First Name.
- Se puede completar una compra con el carrito vacío.

Los montos de la compra (subtotal, impuesto y total) coinciden con el cálculo esperado en todos los casos probados. El detalle está en el [informe final](docs/informe-final.md).

## Cómo revisar el proyecto

1. [Plan de pruebas](docs/plan-de-pruebas.md): qué se prueba y cómo.
2. [Planilla de casos y ejecución](casos/casos-de-prueba-saucedemo.xlsx), que tiene estas hojas:
   - «Casos de prueba»: el diseño de cada caso.
   - «Ejecución»: los resultados de cada ciclo.
   - «Cálculos»: el control de montos.
   - «Tabla de decisión» y «Transición de estados»: las técnicas aplicadas.
   - «Resumen»: los números finales.
3. [Issues](https://github.com/juansanpedroarron/qa-saucedemo/issues): los errores encontrados.
4. [Informe final](docs/informe-final.md): resultados y conclusiones.

## Estructura

```
├── docs/
│   ├── plan-de-pruebas.md
│   └── informe-final.md
├── casos/
│   └── casos-de-prueba-saucedemo.xlsx
├── evidencias/                 capturas de las ejecuciones
└── .github/ISSUE_TEMPLATE/     plantilla para reportar errores
```

## Herramientas

Excel · GitHub Issues · Google Chrome y Microsoft Edge · Recortes de Windows

## Autor

**Juan San Pedro**, QA Tester Junior y Desarrollador Java Junior.
[LinkedIn](https://www.linkedin.com/in/juansanpedro) · [GitHub](https://github.com/juansanpedroarron)

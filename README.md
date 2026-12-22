# Dólar, inflación (IPC), ICL, UVA y CER en Google Sheets — PiezaLabs Índices AR

Fórmulas para traer los índices de Argentina a una celda de Google Sheets y actualizar montos, sin copiar y pegar
de ningún sitio. Son las funciones del complemento gratis **PiezaLabs Índices AR** (Google Workspace Marketplace).
Este repo junta la referencia y ejemplos listos para copiar; el complemento se instala desde la ficha oficial:

**[Instalar PiezaLabs Índices AR](https://workspace.google.com/marketplace/app/piezalabs_%C3%ADndices_ar/870238040768)** ·
[Sitio y guías](https://indices.piezalabs.com/?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme) · [Ayuda completa](https://indices.piezalabs.com/ayuda?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-ayuda)

| Función | Qué devuelve | Fuente |
|---|---|---|
| `DOLAR(tipo; [fecha]; [campo])` | cotización en pesos: `"oficial"` (por defecto), `"blue"`, `"mep"`, `"ccl"`, `"mayorista"`, `"tarjeta"`, `"cripto"`; `campo` `"venta"` (por defecto) o `"compra"` | cotizaciones publicadas |
| `IPC([mes]; [tipo])` | inflación mensual en % (`"variacion"`, por defecto) o nivel del índice (`"indice"`, base dic-2016 = 100) | INDEC, nivel general nacional |
| `ICL([fecha])` | Índice para Contratos de Locación | BCRA (diario) |
| `UVA([fecha])` | valor en pesos de la Unidad de Valor Adquisitivo | BCRA (diario) |
| `CER([fecha])` | Coeficiente de Estabilización de Referencia | BCRA (diario) |
| `AJUSTAR(monto; desde; [hasta]; indice)` | `monto × índice(hasta) ÷ índice(desde)`, redondeado a centavos; `indice` `"ipc"`, `"icl"`, `"uva"` o `"cer"` | las de arriba |

## Ejemplos para copiar

Con la configuración regional **Argentina** (Archivo › Configuración), Google Sheets separa los argumentos con
punto y coma (`;`). Si tu planilla está en configuración de Estados Unidos, cambiá `;` por `,`.

```
=DOLAR("blue")                                  cotización del dólar blue (venta) del momento
=DOLAR("oficial"; "01/07/2026")                 cierre del oficial de ese día
=DOLAR("blue"; A2; "compra")                    compra del blue en la fecha de A2
=B2 / DOLAR("blue"; A2)                         pasa a dólares el monto en pesos de B2 a la fecha de A2
=IPC()                                          inflación del último mes publicado
=IPC("2026-10")                                 inflación de octubre de 2026
=ICL("01/11/2026")                              ICL de ese día
=C5 * UVA("01/12/2026")                         convierte C5 UVAs a pesos
=AJUSTAR(350000; "01/03/2026"; "01/09/2026"; "icl")   alquiler actualizado por ICL
=AJUSTAR(B2; A2; ; "ipc")                       monto de B2 actualizado por IPC desde A2 hasta hoy
```

Fechas: una celda con fecha (`A2`), `"DD/MM/AAAA"` o `"AAAA-MM-DD"`. Vacía = hoy (hora de Argentina). No uses
`HOY()` ni `AHORA()` como argumento: Google Sheets no recalcula bien las funciones personalizadas con argumentos que
cambian solos. Con `"ipc"`, `AJUSTAR` usa mes vencido (de 01/01 a 01/04 aplica la inflación de enero, febrero y marzo).
Si un día no tiene dato (feriado), se usa el último publicado de hasta 7 días antes; una fecha todavía no publicada da
un error que dice cuál es el último dato disponible.

### Planilla de alquileres por ICL

| | A | B | C | D |
|---|---|---|---|---|
| 1 | Inquilino | Alquiler inicial | Inicio del contrato | Alquiler actualizado |
| 2 | Depto 1 | 350000 | 01/03/2026 | `=AJUSTAR(B2; C2; ; "icl")` |
| 3 | Depto 2 | 420000 | 01/06/2026 | `=AJUSTAR(B3; C3; ; "icl")` |

Paso a paso: [calcular el aumento del alquiler por ICL en Google Sheets](https://indices.piezalabs.com/ajustar-alquiler-por-icl-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-icl).

### ¿Mi sueldo le ganó a la inflación?

| | A | B | C |
|---|---|---|---|
| 1 | Mes | Sueldo | Sueldo de enero actualizado por IPC |
| 2 | 01/01/2026 | 1200000 | `=AJUSTAR($B$2; $A$2; A2; "ipc")` |
| 3 | 01/06/2026 | 1450000 | `=AJUSTAR($B$2; $A$2; A3; "ipc")` |

Si B3 es mayor que C3, el sueldo de junio le ganó a la inflación acumulada (con mes vencido: la de enero a mayo). Guía:
[sueldo vs. inflación en Google Sheets](https://indices.piezalabs.com/sueldo-vs-inflacion-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-sueldo).

### Más guías
- [Dólar blue, MEP y CCL en Google Sheets](https://indices.piezalabs.com/dolar-blue-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-dolar) y [dólar histórico](https://indices.piezalabs.com/dolar-historico-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-historico)
- [Lista de precios en dólares](https://indices.piezalabs.com/lista-de-precios-en-dolares-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-precios)
- [Actualizar un monto por inflación](https://indices.piezalabs.com/actualizar-por-inflacion-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-inflacion)
- [Cuota del crédito UVA en pesos](https://indices.piezalabs.com/valor-uva-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-uva) · [coeficiente CER](https://indices.piezalabs.com/cer-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-cer)
- [¿El plazo fijo le gana a la inflación?](https://indices.piezalabs.com/plazo-fijo-vs-inflacion-en-google-sheets?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-plazo-fijo)

## Gratis y Pro
Gratis: 100 consultas por día y por planilla, sin registro. El plan Pro sube el límite a 5.000 consultas por día
([detalle y precio](https://indices.piezalabs.com/?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-pro#pro)). El complemento no lee el contenido
de tus celdas: sólo consulta el valor del índice (ver [privacidad](https://indices.piezalabs.com/privacidad?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-privacidad)).

## Aviso
Los resultados son un cálculo aritmético con los datos publicados por cada fuente. Antes de usarlos en un contrato,
una liquidación o un reclamo, revisá qué índice, fechas y método establece el contrato o la norma aplicable, y
verificá el valor contra la fuente oficial. No es asesoramiento financiero, contable ni legal.

Contacto: indices-sheets@piezalabs.com · Hecho por [PiezaLabs](https://piezalabs.com/?utm_source=github&utm_medium=referral&utm_campaign=n007&utm_content=readme-marca).
Los textos y ejemplos de este repo tienen licencia MIT (ver `LICENSE`); el complemento y su código no forman parte del repo.

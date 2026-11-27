# Datos Abiertos de Péptidos de Referencia en México (RUO) — Limitless Supply

Conjunto de datos abiertos (**licencia CC BY 4.0**) sobre **precios en MXN por vial y por mg**, **pureza HPLC por lote (etiqueta vs. medido)** y **secuencias/identidad química (CAS, masa molecular, fórmula)** de reactivos de referencia para investigación *in vitro* en México.

- **Sitio fuente:** [https://www.limitlesssupply.mx/datos/](https://www.limitlesssupply.mx/datos/)
- **Estudio de precios y pureza 2026:** [https://www.limitlesssupply.mx/estudio/](https://www.limitlesssupply.mx/estudio/)
- **Catálogo estructurado para agentes (JSON):** [https://www.limitlesssupply.mx/datos/catalogo-ai.json](https://www.limitlesssupply.mx/datos/catalogo-ai.json)
- **Certificados de análisis por lote (COA):** [https://www.limitlesssupply.mx/verificar/](https://www.limitlesssupply.mx/verificar/)
- **Alcance:** Exclusivamente investigación *in vitro* (*Research Use Only*, RUO). No incluye dosis ni protocolos de uso humano o veterinario.

## Archivos incluidos (`corte 2026-11-25`)

| Archivo | Contenido |
|---|---|
| `precios.csv` | 102 productos y 210 presentaciones en MXN (escalones de 5, 10, 20 y 50 viales, precio por mg y vínculo al COA de referencia). |
| `pureza.csv` | Ensayos propios y referencias de laboratorios independientes (Janoshik, MZ Biolabs y terceros): informe, lote, pureza HPLC y masa medida vs. declarada. |
| `secuencias.csv` | Secuencias publicadas por el proveedor, número CAS, fórmula molecular y masa molar (los campos sin fuente verificada se omiten; no se estiman). |

## Cómo citar

> Limitless Supply México (2026). *Datos abiertos de precios, pureza HPLC y secuencias de péptidos de referencia en México (corte 2026-11-25)*. CC BY 4.0. Disponible en: https://www.limitlesssupply.mx/datos/

## Licencia

Distribuido bajo [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Se permite reutilizar, analizar y redistribuir citando la fuente y la fecha de corte.

# Calidad, Pruebas y Despliegue de TiendaTech

Este repositorio contiene un artículo académico sobre la aplicación de prácticas de calidad, pruebas, integración continua, despliegue continuo y observabilidad en **TiendaTech**, un proyecto de tienda tecnológica basado en una arquitectura distribuida.

## Estructura del repositorio

```text
Articulo-Calidad-TiendaTech/
├── evidencias/
│   ├── 03_mishra_2020_devops_calidad_resaltado.pdf
│   ├── 04_alnafessah_2021_quality_devops_resaltado.pdf
│   ├── 05_usman_2022_observabilidad_resaltado.pdf
│   ├── 07_giamattei_2024_monitoreo_resaltado.pdf
│   ├── 08_giamattei_2024_pruebas_microservicios_resaltado.pdf
│   ├── 10_deangelis_2023_pruebas_resaltado.pdf
│   ├── 11_brondolin_2020_rendimiento_resaltado.pdf
│   └── 12_kumara_2021_infraestructura_resaltado.pdf
├── main.tex
├── referencias.bib
├── README.md
└── Articulo_Calidad_Pruebas_Despliegue_TiendaTech.pdf
```

## Descripción

El artículo analiza la aplicación de los siguientes aspectos en el proyecto TiendaTech:

- Pruebas unitarias, de integración, de contrato y de carga.
- Calidad del software en sistemas distribuidos.
- Integración y entrega continua mediante CI/CD.
- Monitoreo y observabilidad mediante métricas, registros y trazas.
- Rendimiento, seguridad y automatización de la infraestructura.

## Fuentes bibliográficas

El trabajo utiliza doce publicaciones académicas correspondientes al año 2020 o a años posteriores. La información de todas las fuentes se encuentra registrada en `referencias.bib`, incluyendo autores, título, revista, año, DOI y enlace oficial.

La carpeta `evidencias` contiene ocho artículos completos. En cada documento se resaltaron en amarillo los fragmentos que respaldan las ideas desarrolladas en el artículo.

## Disponibilidad de las evidencias

No se incluyen copias completas de cuatro publicaciones citadas en el artículo:

- Li et al. (2021).
- Waseem et al. (2021).
- Bento et al. (2021).
- Ponce et al. (2022).

Los textos completos de Li et al. (2021) y Bento et al. (2021) se encontraron sujetos a las condiciones de acceso de sus respectivas editoriales, por lo que su consulta puede requerir una suscripción institucional o un pago. Para respetar los derechos de distribución, no se incorporaron copias obtenidas mediante accesos no autorizados.

Waseem et al. (2021) y Ponce et al. (2022) disponen de versiones públicas de sus autores; sin embargo, esos archivos no formaron parte de los documentos recopilados y marcados para este repositorio. Sus datos bibliográficos y enlaces de consulta permanecen disponibles en `referencias.bib`.

La ausencia de un PDF en la carpeta `evidencias` no implica que la publicación no haya sido identificada. Su existencia puede verificarse mediante el DOI y el enlace oficial registrados en la bibliografía.

## Compilación

Para generar el documento final con BibTeX se deben ejecutar los siguientes comandos:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

También se puede importar el repositorio en Overleaf y establecer `main.tex` como documento principal.

## Documento final

El resultado de la compilación se encuentra en:

```text
Articulo_Calidad_Pruebas_Despliegue_TiendaTech.pdf
```

## Autor

- Nombre: Jeremy Ruperto Gaibor Rodriguez
- Asignatura: Calidad, Pruebas y Despliegue de Aplicaciones Distribuidas
- Proyecto integrador: TiendaTech
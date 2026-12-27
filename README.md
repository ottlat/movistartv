# MovistarTV EPG

Guía electrónica de programación (EPG) consolidada para Movistar Perú, Colombia, Chile y Argentina.

## Fuentes incluidas

- Movistar Perú
- Movistar Colombia
- Movistar Chile
- Movistar Argentina

Este repositorio es independiente.

## Salida

- `epg.xml`: guía en formato XMLTV.
- `epg.xml.gz`: versión comprimida para reproductores IPTV.

## Guía EPG

El link de la guia EPG, es de uso exclusivo del autor.

## Funcionamiento

Consulta los catálogos y horarios de las cuatro fuentes Movistar, conserva identificadores diferenciados por país (`movistar.pe.*`, `movistar.co.*`, `movistar.cl.*`, `movistar.ar.*`) y normaliza las marcas de tiempo a UTC (`+0000`). La validación registra el resumen de canales, programas, duplicados y solapamientos.

La actualización automática se ejecuta cada tres horas y publica la guía en GitHub Pages, rama `gh-pages`. La disponibilidad y cobertura dependen de las fuentes de origen.

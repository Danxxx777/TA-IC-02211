# TA-IC-02 · NewSQL frente a NoSQL

**Autor:** Byron Daniel Loor Mendoza
Aplicaciones Distribuidas (ISR-701) · Semana 10 · Universidad Técnica Estatal de Quevedo

El primer avance reúne la ficha comparativa de Google Spanner y Apache Cassandra. Examina el modelo de datos, la fragmentación, la replicación, la consistencia, CAP y PACELC, las transacciones y los casos de uso.

- [Ficha en LaTeX](ficha.tex).
- [Bibliografía IEEE](referencias.bib).
- [Bitácora](BITACORA.md).

## Compilación

Desde la raíz, con Tectonic y acceso a su paquete de recursos en el primer uso:

```powershell
tectonic ficha.tex
```

La salida es `ficha.pdf`. La ficha usa biblatex con el estilo IEEE y el backend BibTeX. También compila con la secuencia `pdflatex ficha`, `bibtex ficha` y dos ejecuciones más de `pdflatex ficha`.

## Próximo avance

Análisis de las consultas y escrituras de Reservas y Agenda en CLAB.

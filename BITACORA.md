# Bitácora · TA-IC-02

**Autor:** Byron Daniel Loor Mendoza

## 30 de diciembre de 2026 · Ficha comparativa y fuentes

- Selección de Google Spanner y Apache Cassandra para comparar replicación por consenso con consistencia ajustable por operación.
- Organización de la ficha en los siete criterios del enunciado. La comparación distingue las tres réplicas de la configuración regional base de Spanner del factor de replicación configurable por espacio de claves en Cassandra.
- Revisión de CAP y PACELC para escrituras fuertes en Spanner y operaciones con niveles `ONE` y `QUORUM` en Cassandra. La disponibilidad depende de las réplicas alcanzables para cada clave.
- Registro de la documentación oficial de ambos sistemas y de los artículos de Abadi y de Lakshman y Malik en formato IEEE.

**Apoyo de IA.** Codex colaboró en la búsqueda y el contraste de fuentes, la preparación de la ficha en LaTeX y la verificación de compilación.

**Siguiente avance.** Aplicar la comparación a las consultas de disponibilidad y a la creación y cancelación de reservas en CLAB.

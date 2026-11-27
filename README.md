# Quipus

Base de datos simplificada de la selección curatorial del Hackatón Global del Quipu: **600 unidades del inventario y 52 706 cuerdas documentadas**. Incluye los niveles registrados en el Open Khipu Repository (OKR), desde cuerdas superiores hasta subsidiarias. Las unidades sin cuerdas asignables se conservan en el inventario.

| Archivo | Contenido |
| --- | --- |
| [`reto.sqlite`](https://github.com/open-quipu/quipus/raw/refs/heads/main/reto.sqlite) | Base SQLite con dos tablas: `quipu` y `cuerda`. |
| [`cuerda.csv`](https://github.com/open-quipu/quipus/raw/refs/heads/main/cuerda.csv) | Las mismas filas de `cuerda`, en UTF-8 con BOM. Las celdas vacías corresponden a `NULL`. |
| [`SHA256SUMS`](./SHA256SUMS) | Huellas de los archivos publicados. |

## Primera consulta

Abre `reto.sqlite` con `sqlite3 reto.sqlite` o con un visor de SQLite. Este ejemplo muestra las cuerdas de nivel 1 del quipu `KH0002` (`QU0001`, ficha 1):

```sql
SELECT orden_registrado, valor_total, patron_cromatico
FROM cuerda
WHERE codigo_qu = 'QU0001' AND indice_ficha = 1 AND nivel_okr = 1
ORDER BY orden_registrado, id_cuerda;
```

`quipu.codigo_qu` vincula el inventario con `cuerda.codigo_qu`. `indice_ficha` corresponde a la posición en `quipu.codigos_kh`, empezando en 1. Para reconstruir subsidiarias, sigue `id_cuerda_padre` y lee el ordinal entre cuerdas que comparten padre. `espaciado_grupo_cm` copia `SPACING` del grupo del OKR; se repite en sus cuerdas y se lee una vez por grupo. Las referencias de grupo se conservan como aparecen en la fuente.

## Fuente, atribución y reproducción

Las mediciones proceden del [Open Khipu Repository 2.1.0](https://doi.org/10.5281/zenodo.18025748) y sus contribuyentes. La selección curatorial se basa en el trabajo de Alejo Rojas para Ecosistema del Quipu. `url_imagen` enlaza a imágenes de [Khipu Field Guide](https://www.khipufieldguide.com/); las imágenes pertenecen a sus respectivas fuentes.

El código y las instrucciones para reproducir ambos archivos están en [`open-quipu/quipus-processing`](https://github.com/open-quipu/quipus-processing).

Licencia [MIT](./LICENSE). Se conserva el [aviso de licencia original del OKR](./LICENSE-OKR.txt).

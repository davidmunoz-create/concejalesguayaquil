# Candidatos a concejal de Guayaquil por circunscripción, seccionales 2026

Visor para consultar las listas de candidatos a concejal de Guayaquil en las elecciones seccionales del 29 de noviembre de 2026. Se elige la circunscripción (urbana 1, 2, 3 o rural), aparecen las listas que participan y, al tocar una, se despliegan sus candidatos en orden, con su suplente.

## Archivos

- `index.html`: el visor. Es un solo archivo con los datos incluidos, no necesita servidor ni otras dependencias.
- `datos/candidatos-concejales-guayaquil-2026.csv`: la base completa en tabla (circunscripción, lista, organización política, posición, candidato principal y suplente).

## Datos

- Fuente: Consejo Nacional Electoral (CNE), portal Voto Informado (https://votoinformado.cne.gob.ec/).
- Fecha de consulta: 16 de noviembre de 2026.
- Cobertura: tres circunscripciones urbanas y una rural, 21 listas y 80 candidaturas principales con sus suplentes.
- Los nombres se mantienen como los registró el CNE para la papeleta, sin tildes.

## Publicarlo con GitHub Pages

1. Suba `index.html`, `README.md` y la carpeta `datos` a la raíz del repositorio.
2. En el repositorio, entre a Settings > Pages.
3. En Source elija "Deploy from a branch", la rama `main` y la carpeta `/ (root)`. Guarde.
4. En uno o dos minutos el visor quedará en `https://davidmunoz-create.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Incrustarlo en una nota

```html
<iframe src="https://davidmunoz-create.github.io/NOMBRE-DEL-REPOSITORIO/" width="100%" height="1050" style="border:0; max-width:720px; display:block; margin:0 auto;" title="Candidatos a concejal de Guayaquil por circunscripción" loading="lazy"></iframe>
```

Elaborado por David Muñoz, Ecuavisa Digital.

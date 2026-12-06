# Casa Ferrería

Comparador interactivo de la vivienda unifamiliar de La Ferrería (Aguda, Xixón). Muestra lado a lado dos versiones de la casa, en **plano**, **maqueta 3D** y **visita virtual**:

- **Versión A**: plano actual de los arquitectos.
- **Versión B**: propuesta alternativa.

![Vista previa](capturas/mosaico.jpg)

## Cómo verlo

Abre `index.html` en el navegador. Arriba eliges **Plano**, **Maqueta** o **Visita**. En pantallas anchas se ven las dos versiones a la vez; en el móvil se cambia entre A y B con un botón.

`visita.html` también funciona por separado. La versión y la vista se eligen con el final de la dirección:

| Dirección | Qué abre |
|---|---|
| `visita.html#a-plano` | Plano de la versión A |
| `visita.html#b-maqueta` | Maqueta de la versión B |
| `visita.html#b-visita` | Visita virtual de la versión B |

Dentro de la visita:

- Arrastra para mirar alrededor.
- Toca el suelo para ir andando hasta ese punto.
- Toca un círculo blanco para saltar a otra estancia.
- Usa el menú **Ir a…** para ir directamente a cada estancia.
- El botón **Medidas** muestra u oculta las cotas.

## Publicarlo con GitHub Pages

1. Sube esta carpeta a un repositorio nuevo, con `index.html` en la raíz.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
4. Al cabo de un minuto la página estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

Para la vista previa al compartir el enlace, `index.html` usa `capturas/mosaico.jpg`. Algunas redes solo leen direcciones completas; si no aparece, cambia en `index.html` la línea `og:image` por la dirección completa de la imagen en tu página de GitHub Pages.

## Contenido

```
index.html         Comparador (portada)
visita.html        Plano, maqueta 3D y visita virtual (Three.js r128 desde CDN)
capturas/          Imágenes de vista previa
.nojekyll          Hace que GitHub Pages sirva los archivos tal cual
```

No hace falta instalar ni compilar nada. Solo necesita conexión a internet para cargar Three.js y las fuentes.

## Notas

- Las superficies de la versión A son las del plano de los arquitectos. Las de la versión B y las cotas de la visita son aproximadas, medidas sobre el modelo.
- Es un modelo orientativo y no sustituye a los planos del proyecto.

# Boletín del Instituto de Derecho Bancario y Fintech — Publicación en GitHub Pages

Este paquete contiene el **Boletín N.º 1 (agosto de 2026)** completo, listo para publicar
en el GitHub del Consejo Profesional de la Abogacía.

## Contenido

```
index.html                      → portada con el listado de todos los boletines
.nojekyll                       → archivo vacío; indica a GitHub que publique los archivos tal cual
LEEME.md                        → estas instrucciones
n1/index.html                   → Boletín N.º 1 (todo incluido: imágenes, estilos y textos)
n1/acuba-bbva.pdf               → fallo
n1/santander-urquiza.pdf        → fallo
n1/psp-utilidad-practica.pdf    → doctrina
n1/leonelli-nube.pdf            → doctrina
n1/lecce-codigos-de-respaldo.pdf→ trabajo técnico (Dr. Lecce)
n1/lecce-hash.pdf               → trabajo técnico (Dr. Lecce)
```

Cada número va en su propia carpeta (`n1`, `n2`, `n3`…). Así los números siguientes se
agregan sin tocar los anteriores.

## Pasos para publicarlo

1. **Descomprimir** el ZIP en la computadora. Tiene que quedar una carpeta con
   `index.html`, `.nojekyll`, `LEEME.md` y la carpeta `n1`.
   (El archivo `.nojekyll` empieza con punto y puede estar oculto: en Windows, activar
   "Ver → Elementos ocultos"; en Mac, `Cmd + Shift + .`.)

2. **Crear el repositorio** (si todavía no existe) en la cuenta del Consejo:
   *New repository* → nombre sugerido `boletin-idbf` → **Public** → *Create repository*.
   GitHub Pages gratuito requiere que el repositorio sea público.

3. **Subir los archivos**: en el repositorio, *Add file → Upload files*, y arrastrar
   **el contenido** de la carpeta descomprimida (no la carpeta contenedora), incluida la
   carpeta `n1` entera y el `.nojekyll`. Confirmar con *Commit changes*.
   - Verificar que en la raíz del repositorio queden `index.html` y la carpeta `n1/`,
     y que dentro de `n1/` estén el `index.html` y los 6 PDF.
   - Alternativa por línea de comandos:
     ```
     git clone https://github.com/CUENTA-DEL-CONSEJO/boletin-idbf.git
     # copiar dentro el contenido descomprimido
     git add -A && git commit -m "Boletín N.º 1" && git push
     ```

4. **Activar GitHub Pages**: *Settings → Pages* → en *Build and deployment*,
   *Source*: **Deploy from a branch** → *Branch*: **main** y carpeta **/ (root)** → *Save*.

5. **Esperar 1 a 3 minutos** y abrir las direcciones:
   - Portada: `https://CUENTA-DEL-CONSEJO.github.io/boletin-idbf/`
   - Boletín N.º 1: `https://CUENTA-DEL-CONSEJO.github.io/boletin-idbf/n1/`

   (Reemplazar `CUENTA-DEL-CONSEJO` por el usuario u organización de GitHub, y
   `boletin-idbf` por el nombre real del repositorio si se eligió otro.)

## Control final

- En el boletín, cada fallo y trabajo de doctrina tiene al pie el botón
  **«Leer el documento completo ↗»**; probar que abran los PDF.
- No hay que editar ninguna dirección dentro de los archivos: el boletín detecta solo
  en qué cuenta y carpeta está publicado.
- El fallo «Tapia Araya c/ Starbucks» no lleva PDF a propósito (material con derechos
  de editorial): su título aparece sin enlace. Es correcto.
- Si se usa un dominio propio (por ejemplo, del Consejo), se configura en
  *Settings → Pages → Custom domain*; tampoco requiere cambios en los archivos.

## Números siguientes

Para el N.º 2: crear la carpeta `n2/` con su `index.html` y sus PDF, y en el
`index.html` de la raíz duplicar el bloque del N.º 1 (está marcado con un comentario),
cambiando `n1` por `n2`, la fecha y la imagen de tapa.

## Dirección anterior

El N.º 1 se publicó primero en `https://estudioccyfa-pixel.github.io/boletin-idbf`.
Una vez verificado el nuevo sitio, esa publicación anterior puede darse de baja o
dejarse como respaldo.

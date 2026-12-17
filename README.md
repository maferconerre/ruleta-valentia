# Ruleta de la valentía · Agenda 2027

Página web de la ruleta del mes de **julio (Valentía)**. Se abre desde el QR impreso en la agenda.

Está pensada en **formato historia (9:16)**: en el celular ocupa toda la pantalla, sin scroll. En la compu se ve como un celular centrado.

## Qué hay en esta carpeta

```
ruleta-valentia/
├── index.html        ← la página (diseño, ruleta y textos)
├── assets/
│   ├── fondo.jpg          ← ilustración de fondo
│   └── logo-saikoma.png   ← logo (abajo de todo)
└── README.md         ← estas instrucciones
```

## Cómo publicarla gratis con GitHub Pages

1. Entrá a [github.com](https://github.com) con tu cuenta (o creá una).
2. Arriba a la derecha tocá **+ → New repository**.
   - **Repository name:** `ruleta-valentia`
   - Marcá **Public**.
   - Tocá **Create repository**.
3. En la página del repositorio nuevo, tocá **uploading an existing file**.
4. Arrastrá **el archivo `index.html` y la carpeta `assets`** (no la carpeta `ruleta-valentia` entera, sino lo que tiene adentro). Tocá **Commit changes**.
5. Andá a **Settings → Pages**.
   - En **Source** elegí **Deploy from a branch**.
   - En **Branch** elegí **main** y la carpeta **/ (root)**. Tocá **Save**.
6. Esperá uno o dos minutos y recargá esa misma página: arriba va a aparecer el link, que tiene esta forma:

   `https://TU-USUARIO.github.io/ruleta-valentia/`

7. Abrí el link en el celular para probarla, y pasáselo a Claude para generar el QR definitivo de la agenda.

> Importante: no cambies el nombre del repositorio ni lo borres después de imprimir, porque el QR dejaría de funcionar.

## Cómo cambiar las actividades

Abrí `index.html` (en GitHub: tocá el archivo → ícono del lápiz) y buscá la lista `ACTIVIDADES`. Cambiá los textos entre comillas, guardá con **Commit changes**, y en un minuto la página se actualiza sola. Si cambiás alguna, avisá para actualizar también la ruleta impresa.

## Cómo probarla en tu compu antes de subirla

Hacé doble clic en `index.html`: se abre en el navegador y funciona igual.

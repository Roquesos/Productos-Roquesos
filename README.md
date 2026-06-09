# 🧀 Roquesos – Sitio Web

Sitio web completo con catálogo de productos, carrito y pedido por WhatsApp.

---

## 🚀 Cómo publicarlo gratis en GitHub Pages

### Paso 1 – Crear una cuenta en GitHub
Entrá a [github.com](https://github.com) y creá una cuenta gratuita si no tenés.

### Paso 2 – Crear un repositorio nuevo
1. Hacé click en el botón verde **"New"** (o **"Nuevo"**).
2. Nombre del repositorio: `roquesos` (o el que quieras).
3. Dejalo en **Public** (público).
4. Hacé click en **"Create repository"**.

### Paso 3 – Subir los archivos
1. En la página del repositorio, hacé click en **"uploading an existing file"** (o "subir archivo").
2. Arrastrá los dos archivos:
   - `index.html`
   - `productos.json`
3. Hacé click en **"Commit changes"** (botón verde abajo).

### Paso 4 – Activar GitHub Pages
1. Andá a **Settings** (Configuración) del repositorio.
2. En el menú izquierdo, buscá **"Pages"**.
3. En **"Branch"**, seleccioná `main` y la carpeta `/ (root)`.
4. Hacé click en **"Save"**.
5. Esperá 1-2 minutos y tu sitio va a estar en:
   ```
   https://TU-USUARIO.github.io/roquesos/
   ```

¡Listo! 🎉

---

## ✏️ Cómo editar los productos (sin saber programar)

Todo el catálogo está en el archivo **`productos.json`**. Lo podés editar directamente en GitHub:

1. Abrí el repositorio en GitHub.
2. Hacé click en `productos.json`.
3. Hacé click en el ícono del **lápiz** (✏️) arriba a la derecha.
4. Editá lo que necesites.
5. Hacé click en **"Commit changes"** al terminar.

Los cambios se ven en el sitio en menos de 1 minuto.

---

## 📦 Estructura del archivo `productos.json`

### Agregar un producto nuevo

Copiá uno de los bloques existentes dentro de `"productos": [...]` y modificalo:

```json
{
  "id": 9,
  "nombre": "Nombre del producto",
  "categoria": "quesos",
  "peso": "200 g",
  "precio": 4500,
  "descripcion": "Descripción breve del producto.",
  "imagen": "URL de la foto",
  "destacado": true
}
```

> ⚠️ El `"id"` debe ser un número único. Si el último producto tiene id 8, el nuevo debe tener id 9.

> ⚠️ No te olvides de agregar una **coma** al final del bloque anterior.

### Categorías disponibles
| id | Nombre |
|----|--------|
| `quesos` | Quesos |
| `fiambres` | Fiambres |
| `frescos` | Frescos |
| `conservas` | Conservas |
| `aceites` | Aceites |

Para agregar una categoría nueva, agregala en la sección `"categorias": [...]`:
```json
{ "id": "pastas", "nombre": "Pastas", "emoji": "🍝" }
```

### Cambiar precios
Buscá el producto por nombre y cambiá el número en `"precio"`. No uses puntos ni comas, solo el número:
```json
"precio": 4500
```

### Cambiar la foto de un producto
Reemplazá la URL en `"imagen"`. Podés usar:
- Una URL de internet (Unsplash, etc.)
- Subir tu propia foto a GitHub y usar la URL que te da (o a Imgur, Google Drive público, etc.)

### Cambiar datos de contacto
Al final del JSON, en `"config"`:
```json
"config": {
  "whatsapp": "5491173602038",
  "nombre_negocio": "Roquesos Distribuidora Gastronómica",
  "instagram": "@roquesos.distribuidora",
  "telefono": "11 7360-2038",
  "email": "roquesos.distribuidora@gmail.com",
  "zonas_envio": "CABA • GBA Norte • Consultar al interior"
}
```

El número de WhatsApp tiene que estar en formato internacional: `549` + número sin el 0 ni el 15.

---

## ❓ Preguntas frecuentes

**¿Puedo usar mis propias fotos?**
Sí. Subí la foto a GitHub (o a un servicio como [Imgur](https://imgur.com)) y usá esa URL en el campo `"imagen"`.

**¿El sitio funciona en el celular?**
Sí, el diseño es responsive y funciona bien en móvil.

**¿Cómo funciona el carrito?**
El cliente agrega productos, ve el resumen con precios y al confirmar se abre WhatsApp con el pedido ya escrito listo para enviarte.

**¿Necesito pagar algo?**
No. GitHub Pages es completamente gratis para sitios estáticos como este.

---

*Ante cualquier duda, guardá una copia del archivo antes de editar.*

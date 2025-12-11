# INSTRUCCIONES IMPORTANTES - YRdesserts

## ⚠️ ANTES DE PUBLICAR

### 1. CONFIGURAR WHATSAPP (OBLIGATORIO)

Abre el archivo: `js/main.js`

Busca esta línea (línea 8):
```javascript
whatsappNumber: '18091234567', // Replace with actual WhatsApp number
```

Reemplázala con tu número real:
```javascript
whatsappNumber: '18091234567', // TU NÚMERO AQUÍ
```

**IMPORTANTE**: El número debe estar en formato internacional:
- SIN espacios
- SIN guiones
- SIN símbolos
- CON código de país

Ejemplos:
- ✅ Correcto: `18091234567` (República Dominicana)
- ✅ Correcto: `18291234567` (República Dominicana)
- ❌ Incorrecto: `809-123-4567`
- ❌ Incorrecto: `+1 809 123 4567`
- ❌ Incorrecto: `(809) 123-4567`

### 2. AGREGAR TUS FOTOS DE POSTRES

La carpeta `img/` está lista para recibir tus fotos. Coloca las imágenes en:

```
img/products/flanes/          → Fotos de flanes
img/products/carlota/         → Fotos de carlota
img/products/pudines/         → Fotos de pudines
img/products/tortas/          → Fotos de tortas
img/products/gelatinas/       → Fotos de gelatinas
img/products/tres-leches/     → Fotos de tres leches
img/products/cheesecakes/     → Fotos de cheesecakes
img/products/brownies/        → Fotos de brownies
img/hero/                     → Foto principal de la página de inicio
img/gallery/                  → Fotos para la sección "Momentos Dulces"
```

**Nombres de archivos importantes** (deben coincidir con el HTML):
- `flan-vainilla.jpg`
- `flan-coco.jpg`
- `flan-chocolate.jpg`
- `flan-queso.jpg`
- `carlota-limon.jpg`
- `carlota-fresa.jpg`
- `carlota-oreo.jpg`
- `tres-leches-clasico.jpg`
- `tres-leches-chocolate.jpg`
- `cheesecake-clasico.jpg`
- `cheesecake-fresa.jpg`
- `cheesecake-oreo.jpg`
- `brownie-clasico.jpg`
- `brownie-nueces.jpg`
- Y más...

### 3. ACTUALIZAR REDES SOCIALES

Busca en TODOS los archivos HTML (index.html, postres.html, historia.html, menu.html, contacto.html):

```html
<!-- Instagram -->
<a href="#" class="social-icon" title="Instagram">
```

Reemplaza `#` con tu link real:
```html
<a href="https://instagram.com/yrdesserts" class="social-icon" title="Instagram">
```

Haz lo mismo para:
- Facebook
- TikTok

### 4. ACTUALIZAR INFORMACIÓN DE CONTACTO

Busca y reemplaza en TODOS los archivos HTML:

- `+1 809-123-4567` → Tu número real
- `info@yrdesserts.com` → Tu email real

### 5. PROBAR ANTES DE PUBLICAR

**Opción A - Servidor Local** (Recomendado):
```bash
npx -y http-server ./ -p 8080
```
Luego abre: http://localhost:8080

**Opción B - Abrir directamente**:
Doble clic en `index.html`

**PRUEBA ESTO**:
1. ✅ Haz clic en "Pedir por WhatsApp" → Debe abrir WhatsApp con el mensaje correcto
2. ✅ Prueba los filtros en la página de Postres
3. ✅ Verifica que todas las imágenes se vean bien
4. ✅ Prueba en tu celular (responsive)
5. ✅ Revisa que los enlaces de redes sociales funcionen

## 🚀 PUBLICAR EN INTERNET

### Opción 1: Netlify (MÁS FÁCIL - GRATIS)

1. Ve a https://www.netlify.com
2. Crea una cuenta (gratis)
3. Arrastra la carpeta YRPOSTRES completa
4. ¡Listo! Tu sitio estará en línea en segundos

### Opción 2: GitHub Pages (GRATIS)

1. Crea cuenta en https://github.com
2. Crea un nuevo repositorio
3. Sube todos los archivos
4. Ve a Settings → Pages
5. Activa GitHub Pages
6. Tu sitio estará en: `tu-usuario.github.io/nombre-repo`

## 📋 CHECKLIST FINAL

Antes de publicar, verifica:

- [ ] Número de WhatsApp configurado en `js/main.js`
- [ ] Fotos de productos agregadas en `img/products/`
- [ ] Enlaces de redes sociales actualizados
- [ ] Email y teléfono actualizados en todas las páginas
- [ ] Probado localmente y todo funciona
- [ ] Probado en celular (responsive)
- [ ] Botones de WhatsApp funcionan correctamente

## ❓ PROBLEMAS COMUNES

### WhatsApp no abre
- Verifica que el número esté en formato correcto (sin espacios ni guiones)
- Asegúrate de incluir el código de país

### Las imágenes no se ven
- Verifica que los nombres de archivo coincidan exactamente
- Asegúrate de que las imágenes estén en las carpetas correctas
- Los nombres son case-sensitive (mayúsculas/minúsculas importan)

### El sitio se ve raro en celular
- El sitio ya es responsive, pero asegúrate de probar en un celular real
- Usa las herramientas de desarrollador del navegador (F12) para simular móvil

## 📞 CONTACTO

Si tienes dudas, revisa el archivo `README.md` para más detalles.

---

**¡Éxito con tu negocio de postres! 🍰✨**

# YRdesserts - Sitio Web de Repostería Artesanal

Sitio web completo para YRdesserts, una repostería artesanal especializada en postres caseros dominicanos.

## 🎨 Características

- **Diseño Moderno**: Paleta de colores naranja/terracota (#D84315) y beige (#FFF3E0)
- **Totalmente Responsivo**: Optimizado para móviles, tablets y desktop
- **Integración WhatsApp**: Botones de pedido directo en cada producto
- **5 Páginas Completas**:
  - Inicio (Hero, momentos dulces, productos destacados)
  - Nuestros Postres (catálogo completo con filtros)
  - Nuestra Historia (misión, valores, proceso)
  - Menú (precios y tamaños)
  - Contacto (formulario, redes sociales, FAQ)

## 📁 Estructura del Proyecto

```
YRPOSTRES/
├── index.html              # Página de inicio
├── postres.html           # Catálogo de productos
├── historia.html          # Nuestra historia
├── menu.html              # Menú con precios
├── contacto.html          # Página de contacto
├── css/
│   └── style.css          # Estilos completos
├── js/
│   └── main.js            # JavaScript (WhatsApp, filtros, etc.)
└── img/                   # Carpeta de imágenes
    ├── hero/              # Imágenes del hero
    ├── products/          # Imágenes de productos
    │   ├── flanes/
    │   ├── carlota/
    │   ├── pudines/
    │   ├── tortas/
    │   ├── gelatinas/
    │   ├── tres-leches/
    │   ├── cheesecakes/
    │   └── brownies/
    └── gallery/           # Galería de momentos dulces
```

## 🚀 Cómo Usar

### 1. Configurar WhatsApp

Edita el archivo `js/main.js` y actualiza el número de WhatsApp:

```javascript
const CONFIG = {
  whatsappNumber: '18091234567', // Reemplaza con tu número real
  businessName: 'YRdesserts'
};
```

**Formato del número**: Sin espacios, guiones ni símbolos. Incluye código de país.
- Ejemplo: `18091234567` para República Dominicana

### 2. Agregar Imágenes de Productos

Coloca tus fotos de postres en las carpetas correspondientes dentro de `img/products/`:

- `img/products/flanes/` - Fotos de flanes
- `img/products/carlota/` - Fotos de carlota
- `img/products/pudines/` - Fotos de pudines
- `img/products/tortas/` - Fotos de tortas
- `img/products/gelatinas/` - Fotos de gelatinas
- `img/products/tres-leches/` - Fotos de tres leches
- `img/products/cheesecakes/` - Fotos de cheesecakes
- `img/products/brownies/` - Fotos de brownies

**Recomendaciones para las fotos**:
- Formato: JPG o PNG
- Tamaño recomendado: 800x800px mínimo
- Peso: Menos de 500KB por imagen (optimiza para web)
- Iluminación: Natural y cálida
- Fondo: Neutro (blanco, beige, madera clara)

### 3. Actualizar Enlaces de Redes Sociales

En cada archivo HTML (index.html, postres.html, etc.), busca la sección de redes sociales en el footer y actualiza los enlaces:

```html
<a href="TU_LINK_DE_INSTAGRAM" class="social-icon" title="Instagram">
  <i class="fab fa-instagram"></i>
</a>
<a href="TU_LINK_DE_FACEBOOK" class="social-icon" title="Facebook">
  <i class="fab fa-facebook-f"></i>
</a>
<a href="TU_LINK_DE_TIKTOK" class="social-icon" title="TikTok">
  <i class="fab fa-tiktok"></i>
</a>
```

### 4. Personalizar Textos

Puedes editar los textos en cada archivo HTML según tus necesidades:
- Descripción de productos en `postres.html`
- Historia de la empresa en `historia.html`
- Precios en `menu.html`
- Información de contacto en `contacto.html`

### 5. Probar Localmente

Para ver el sitio en tu navegador:

1. **Opción 1 - Servidor Local** (recomendado):
```bash
npx -y http-server ./ -p 8080
```
Luego abre: http://localhost:8080

2. **Opción 2 - Abrir directamente**:
Haz doble clic en `index.html`

## 📱 Funcionalidades de WhatsApp

Cada botón "Pedir por WhatsApp" hace lo siguiente:

1. Abre WhatsApp (web o app)
2. Dirige al número configurado
3. Pre-llena el mensaje: "Hola YRdesserts, me gustaría pedir: [Nombre del Postre]"
4. El cliente puede agregar detalles antes de enviar

## 🎨 Paleta de Colores

- **Primario (Naranja)**: #D84315
- **Secundario (Beige)**: #FFF3E0
- **Acento (Marrón)**: #3E2723
- **Blanco**: #FFFFFF

## 🔧 Personalización Avanzada

### Cambiar Colores

Edita las variables CSS en `css/style.css`:

```css
:root {
  --color-primary: #D84315;        /* Naranja principal */
  --color-secondary: #FFF3E0;      /* Beige de fondo */
  --color-accent: #3E2723;         /* Marrón para textos */
}
```

### Agregar Nuevos Productos

En `postres.html`, copia y pega una tarjeta de producto existente y modifica:

```html
<div class="card product-card" data-category="CATEGORIA">
  <div class="card-image">
    <img src="img/products/CATEGORIA/nombre-producto.jpg" alt="Nombre del Producto" data-lightbox>
  </div>
  <div class="card-content">
    <h3 class="card-title">Nombre del Producto</h3>
    <p class="card-description">Descripción del producto</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-whatsapp" style="width: 100%;" data-whatsapp-product="Nombre del Producto">
      <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
    </button>
  </div>
</div>
```

## 📞 Información de Contacto a Actualizar

Busca y reemplaza en todos los archivos HTML:

- `+1 809-123-4567` → Tu número real
- `info@yrdesserts.com` → Tu email real
- Horarios de atención
- Zona de entrega

## 🌐 Publicar en Internet

### Opción 1: Netlify (Gratis y Fácil)

1. Crea una cuenta en [Netlify](https://www.netlify.com)
2. Arrastra la carpeta YRPOSTRES a Netlify
3. ¡Listo! Tu sitio estará en línea

### Opción 2: GitHub Pages (Gratis)

1. Crea un repositorio en GitHub
2. Sube todos los archivos
3. Activa GitHub Pages en la configuración
4. Tu sitio estará en: `tu-usuario.github.io/nombre-repo`

## 📝 Notas Importantes

- **Imágenes**: Recuerda agregar tus propias fotos de productos
- **WhatsApp**: Configura el número correcto antes de publicar
- **SEO**: Los meta tags ya están incluidos, solo personaliza las descripciones
- **Responsive**: El sitio ya está optimizado para móviles
- **Navegadores**: Compatible con Chrome, Firefox, Safari, Edge

## 🆘 Soporte

Si necesitas ayuda:
1. Revisa este README
2. Verifica que el número de WhatsApp esté en el formato correcto
3. Asegúrate de que las imágenes estén en las carpetas correctas

## 📄 Licencia

Este sitio web fue creado para YRdesserts. Todos los derechos reservados © 2025.

---

**¡Listo para endulzar el mundo digital! 🍰**

# 🛒 Control de Gastos Supermercado

App web PWA para controlar gastos del supermercado, comparar precios entre supermercados y analizar el gasto por categorías.

---

## 📁 Estructura del proyecto

```
gastos-supermercado/
├── index.html        ← App completa (HTML + CSS + JS en un solo archivo)
├── manifest.json     ← Configuración PWA (nombre, icono, colores)
├── sw.js             ← Service Worker (funciona offline, cacheo)
├── icon-192.png      ← Icono app 192×192
├── icon-512.png      ← Icono app 512×512
├── netlify.toml      ← Configuración de despliegue en Netlify
└── README.md         ← Este archivo
```

---

## 🚀 Despliegue en GitHub + Netlify (paso a paso)

### PASO 1 — Crear repositorio en GitHub

1. Ve a [github.com](https://github.com) e inicia sesión
2. Pulsa **"New"** (botón verde, arriba a la izquierda)
3. Nombre del repositorio: `gastos-supermercado`
4. Déjalo en **Public** (necesario para Netlify gratuito)
5. **NO** marques "Add README" (ya lo tienes)
6. Pulsa **"Create repository"**

### PASO 2 — Subir los archivos a GitHub

En la página del repositorio vacío:

1. Pulsa **"uploading an existing file"** (o el botón "Add file → Upload files")
2. Arrastra los **6 archivos** del proyecto:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `netlify.toml`
3. Escribe un mensaje de commit, ej: `Primera versión`
4. Pulsa **"Commit changes"**

### PASO 3 — Conectar Netlify con GitHub

1. Ve a [netlify.com](https://netlify.com) y crea cuenta gratuita (puedes usar tu cuenta GitHub para registrarte)
2. En el dashboard, pulsa **"Add new site → Import an existing project"**
3. Elige **"Deploy with GitHub"** y autoriza el acceso
4. Selecciona el repositorio `gastos-supermercado`
5. En la configuración de build:
   - **Build command:** (déjalo vacío)
   - **Publish directory:** `.`  (un punto)
6. Pulsa **"Deploy site"**

Netlify tardará ~30 segundos. Te dará una URL del tipo:
```
https://nombre-aleatorio.netlify.app
```

### PASO 4 — Personalizar el dominio (opcional)

En Netlify → Site settings → Domain management:
- Puedes cambiar el nombre a algo como: `gastos-super-arancha.netlify.app`
- O conectar un dominio propio si tienes uno

---

## 🔄 Cómo actualizar la app

Cada vez que hagas cambios y los subas a GitHub, Netlify los despliega **automáticamente en 1-2 minutos**.

Para actualizar desde GitHub web:
1. Ve al repositorio
2. Haz clic en el archivo que quieres modificar (`index.html`)
3. Pulsa el icono del lápiz (editar)
4. Haz tus cambios
5. Pulsa **"Commit changes"**

Netlify detecta el commit y actualiza la app. Arancha verá los cambios en su próxima visita (o la app le avisará si tiene el SW activo).

---

## 📱 Cómo instala Arancha la app en su móvil

### Android (Chrome):
1. Abre la URL en Chrome
2. Aparece un banner "Instalar app" en la pantalla → pulsa "Instalar"
3. La app aparece en el escritorio como app nativa

### iPhone (Safari):
1. Abre la URL en **Safari** (obligatorio, no Chrome en iOS)
2. Pulsa el botón de compartir (cuadrado con flecha hacia arriba)
3. Selecciona **"Añadir a pantalla de inicio"**
4. Pulsa "Añadir"

---

## 🛠 Funcionalidades

- ✅ Múltiples perfiles de usuario
- ✅ Registro rápido (solo total) o detallado (producto a producto)
- ✅ OCR de ticket: foto, captura o PDF (DIA, Carrefour, Mercadona, Ahorramas, fruterías…). Detecta productos, total y promociones; endereza sola las fotos giradas y entiende las líneas de báscula (kg · €/kg · €)
- ✅ Recibos PDF de **Uber Eats** (DIA, BM…): productos con cantidad, cada cargo (envío, tasa, bolsa…) en su línea y las promos como descuento; el total es lo cobrado
- ✅ 12 categorías: Fruta, Verdura, Carne, Pescado, Lácteos, Panadería, Bebidas, Limpieza, Higiene, Congelados, Despensa, Otros
- ✅ Categoría automática: recuerda la que diste antes a cada producto; si no, la deduce por palabras clave o por el tipo de tienda
- ✅ 28 supermercados (Mercadona, Carrefour, DIA, Lidl, Aldi, Alcampo, Eroski, Consum, Ahorramas, El Corte Inglés, Hipercor, BM, Lupa, Gadis, Froiz, Covirán, Condis, Caprabo, Bonpreu, Spar, Masymas, HiperDino, Supeco, Costco, Makro…)
- ✅ Comercio de barrio: mercado municipal, carnicería, pollería, charcutería, pescadería, frutería, panadería, droguería y tienda de barrio
- ✅ Dashboard: gasto semanal, mensual, ticket promedio, total del período
- ✅ Estadísticas: tendencia mensual, por categoría, por supermercado
- ✅ Comparador automático de precios entre supermercados
- ✅ Exportar Excel (hojas Compras y Productos) e importar Excel (solo totales por compra)
- ✅ Copia de seguridad completa (.json): perfiles, compras con todos sus productos y avisos. Al restaurar se fusiona sin borrar nada
- ✅ Lista de la compra con casillas por categoría: tocar = comprado, «comprado hace poco» y «lo que más compráis» para volver a añadir con un toque
- ✅ Al guardar un ticket, la app propone tachar de la lista lo que aparece en él (entiende abreviaturas tipo «CR.DENT», «PAPEL HIG.»)
- ✅ Hogar compartido en la nube (Firebase): entrando con Google, la lista de la compra y los gastos se sincronizan en tiempo real entre todos los móviles de la familia (iPhone y Android). Se invita por correo de Google. Sin cobertura sigue funcionando y sincroniza al volver
- ✅ Funciona offline (Service Worker)
- ✅ Instalable como PWA en móvil y escritorio

---

## 📋 Roadmap (próximas versiones)

- [ ] Importar PDF / email de pedidos online
- [ ] Comparación de precios en tiempo real con supermercados
- [ ] Notificaciones de alerta de precio

---

Hecho con ❤️ por Alberto · Beta tester: Arancha

---

## ☁️ Hogar compartido (Firebase)

- Proyecto Firebase: `gastos-super` · Firestore en `eur3` (Europa) · acceso con Google.
- Datos: `hogares/{id}` (nombre, dueño, miembros, invitaciones) y dentro `trips`, `profiles`, `alerts`, `shop`.
- Reglas de seguridad: [`firestore.rules`](firestore.rules). Se publican pegándolas en Firebase → Firestore Database → Reglas.
- El inicio de sesión pasa por `/__/auth` del propio dominio de Netlify (proxy en `netlify.toml`), porque Safari bloquea el de `firebaseapp.com`.
- Sin iniciar sesión la app funciona igual que antes, solo en el móvil.

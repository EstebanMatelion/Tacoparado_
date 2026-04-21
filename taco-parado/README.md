# 🌮 Taco Parado · Sistema de Carnets en la Nube

Sistema completo de fidelización con base de datos en Supabase, panel de admin para el equipo y página pública de perfil para clientes.

## 📦 Archivos

- **`index.html`** — Panel de administración (login + CRUD de clientes + exportación)
- **`perfil.html`** — Página pública que abre cuando un cliente escanea su QR

## 🚀 Despliegue gratis en Vercel (5 minutos)

### Paso 1 — Crea una cuenta en Vercel
1. Ve a [vercel.com](https://vercel.com) y regístrate con GitHub, GitLab o email
2. Es gratis para proyectos personales

### Paso 2 — Sube los archivos
**Opción A (la más fácil — sin GitHub):**
1. En el dashboard de Vercel, clic en **"Add New... → Project"**
2. Baja hasta encontrar **"Deploy without Git"** o arrastra una carpeta
3. Crea una carpeta local llamada `taco-parado` con los dos archivos (`index.html` y `perfil.html`) dentro
4. Arrastra la carpeta entera a Vercel
5. Clic en **"Deploy"**
6. En 30 segundos tendrás una URL como `https://taco-parado-xxx.vercel.app`

**Opción B (con GitHub — recomendado para cambios futuros):**
1. Crea un repo nuevo en GitHub llamado `taco-parado`
2. Sube los dos archivos
3. En Vercel: **"Add New → Project → Import Git Repository"**
4. Selecciona tu repo → **Deploy**
5. Cada vez que cambies el código en GitHub, Vercel lo actualiza solo

### Paso 3 — Verifica tu app
- Abre `https://tu-app.vercel.app` → verás el login
- Entra con el usuario que creaste en Supabase (Authentication → Users)
- Crea tu primer cliente
- Clic en **"VER"** → clic en **"COPIAR URL"** del perfil público
- Pégala en otra pestaña (sin estar logueado) → debería mostrar el perfil del miembro 🎉

### Paso 4 (opcional) — Dominio propio
Si tienes o compras `tacoparado.co` (~$10 USD/año en Namecheap, GoDaddy, etc.):
1. En Vercel: **Settings → Domains → Add**
2. Escribe `tacoparado.co`
3. Vercel te dará registros DNS (A y CNAME) para copiar en tu registrador de dominio
4. En 5-60 minutos ya funciona

---

## 🔐 Seguridad

✅ **Ya configurado:**
- Los clientes pueden VER perfiles públicos (para que el QR funcione)
- Solo usuarios autenticados pueden crear/editar/eliminar (RLS de Supabase)
- La `anon key` es pública y segura — lo que protege son las políticas SQL

⚠️ **Nunca hagas:**
- No compartas la `service_role key` (la que dice "secret" en Settings → API)
- No subas las credenciales de Supabase a un repo público sin verificar RLS

---

## 👥 Agregar más usuarios al equipo

1. Entra a tu proyecto de Supabase
2. Ve a **Authentication → Users → Add user → Create new user**
3. Define email y contraseña
4. Listo — esa persona ya puede entrar al panel

---

## 🔄 Sincronización en tiempo real

El panel escucha cambios en la base de datos. Si un compañero crea un cliente desde otra PC, aparece en tu pantalla automáticamente en segundos.

---

## 📊 Monitoreo y límites del plan gratuito

En [app.supabase.com](https://app.supabase.com) → tu proyecto → Settings → Usage puedes ver:

- Base de datos: **500 MB** gratis (cabe muchísimo texto — ~250,000 clientes)
- Storage (imágenes): **1 GB** gratis (~2,000 imágenes a 500KB c/u)
- Requests API: **500,000/mes** gratis
- Usuarios activos autenticación: **50,000/mes** gratis

Si algún día te quedas corto, el plan Pro cuesta $25 USD/mes.

---

## 🧾 Backup

Desde **Ajustes → Exportar JSON** descargas todos los datos en un archivo.
Te recomiendo hacerlo una vez al mes y guardarlo en Google Drive o Dropbox.

---

## ❓ Problemas comunes

**"Error al iniciar sesión"** → Verifica que creaste el usuario en Supabase → Authentication → Users

**El QR no abre el perfil** → Verifica que la URL base en Ajustes termine en `/perfil.html?id=` (o que esté vacío para usar la URL automática)

**La imagen no sube** → Asegúrate de haber creado el bucket `personajes` como público en Supabase → Storage

**No se ven los datos cuando alguien más crea un cliente** → Recarga la página; el realtime solo funciona si la pestaña está activa

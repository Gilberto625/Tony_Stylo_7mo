# ✅ Checklist de Redespliegue - Backend (Render) y Frontend (Vercel)

## 📋 Estado General: **LISTO PARA REDESPLIEGUE** ✅

---

## 🔧 BACKEND (Render) - Estado: ✅ LISTO

### ✅ Configuración Base
- [x] **Django 5.2.7** configurado correctamente
- [x] **requirements.txt** completo con todas las dependencias
- [x] **build.sh** configurado para migraciones y collectstatic
- [x] **render.yaml** configurado correctamente
- [x] **gunicorn** configurado como servidor WSGI
- [x] **whitenoise** para archivos estáticos

### ✅ Base de Datos
- [x] **PostgreSQL** configurado para producción
- [x] **dj-database-url** para conexión automática
- [x] **SQLite** como fallback para desarrollo
- [x] Migraciones existentes:
  - `0001_initial.py` ✅
  - `0002_usuario_codigo_otp_usuario_confirmado_and_more.py` ✅
  - `0003_usuario_totp_enabled.py` ✅
  - `0004_usuario_backup_codes.py` ✅ **NUEVA**

### ✅ Seguridad y CORS
- [x] **CORS** configurado para Vercel (`*.vercel.app`)
- [x] **CSRF** configurado correctamente
- [x] **ALLOWED_HOSTS** incluye `backendbina-1.onrender.com`
- [x] **SESSION_COOKIE_SECURE** activado en producción
- [x] **CSRF_COOKIE_SECURE** activado en producción

### ✅ Variables de Entorno Requeridas en Render
Las siguientes variables deben estar configuradas en Render:

1. **SECRET_KEY** - Generada automáticamente por Render ✅
2. **DEBUG** - `False` (ya configurado en render.yaml) ✅
3. **DATABASE_URL** - Configurada automáticamente desde la base de datos ✅
4. **SENDGRID_API_KEY** - ⚠️ **REQUERIDA** (para envío de OTP)
5. **SENDGRID_FROM_EMAIL** - ⚠️ **REQUERIDA** (email verificado en SendGrid)
6. **SENDGRID_FROM_NAME** - Opcional (default: "modulo usuario")
7. **RESEND_API_KEY** - Opcional (si se usa Resend)
8. **FRONTEND_URL** - Opcional (default: "https://frontbina.vercel.app")
9. **CORS_ALLOWED_ORIGINS** - Opcional (default incluye Vercel)
10. **CSRF_TRUSTED_ORIGINS** - Opcional (default incluye Vercel)

### ✅ Endpoints Implementados
- [x] `/api/usuarios/csrf/` - Obtener token CSRF
- [x] `/api/usuarios/register/` - Registro de usuario
- [x] `/api/usuarios/register/2fa/verificar/` - Verificar 2FA registro
- [x] `/api/usuarios/login/` - Login
- [x] `/api/usuarios/login/2fa/verificar/` - Verificar 2FA login
- [x] `/api/usuarios/login/google/` - Login con Google
- [x] `/api/usuarios/verificar-otp/` - Verificar OTP registro
- [x] `/api/usuarios/reenviar-otp/` - Reenviar OTP
- [x] `/api/usuarios/recuperar-otp/` - Solicitar recuperación OTP
- [x] `/api/usuarios/verificar-otp-recuperacion/` - Verificar OTP recuperación
- [x] `/api/usuarios/reenviar-otp-recuperacion/` - Reenviar OTP recuperación
- [x] `/api/usuarios/actualizar-contrasena-otp/` - Actualizar contraseña con OTP
- [x] `/api/usuarios/seguridad/estado/` - **NUEVO** - Estado de seguridad
- [x] `/api/usuarios/cambiar-contrasena/` - **NUEVO** - Cambiar contraseña
- [x] `/api/usuarios/backup-codes/generar/` - **NUEVO** - Generar códigos de respaldo

### ⚠️ Acciones Requeridas ANTES del Redespliegue

1. **✅ Migración para `backup_codes` creada** (`0004_usuario_backup_codes.py`)

2. **Verificar variables de entorno en Render**:
   - Ir a Render Dashboard → Tu servicio → Environment
   - Verificar que `SENDGRID_API_KEY` y `SENDGRID_FROM_EMAIL` estén configuradas

---

## 🎨 FRONTEND (Vercel) - Estado: ✅ LISTO

### ✅ Configuración Base
- [x] **Angular 17** configurado correctamente
- [x] **package.json** con todas las dependencias
- [x] **vercel.json** configurado correctamente
- [x] **angular.json** con configuración de producción
- [x] **environment.prod.ts** con URL del backend correcta

### ✅ Build Configuration
- [x] **Build command**: `npm run build` ✅
- [x] **Output directory**: `dist/frontend-angular/browser` ✅
- [x] **Framework**: Angular ✅
- [x] **Rewrites**: Configurado para SPA routing ✅
- [x] **Node version**: 18.x ✅

### ✅ Environment Variables
- [x] **apiUrl**: `https://backendbina-1.onrender.com/api/usuarios` ✅
- [x] **Firebase config**: Configurado ✅

### ✅ Funcionalidades Implementadas
- [x] Autenticación (Login, Register, Google)
- [x] Verificación 2FA con OTP
- [x] Recuperación de contraseña
- [x] Cambio de contraseña (conectado al backend)
- [x] Estado de seguridad (conectado al backend)
- [x] Códigos de respaldo (conectado al backend)
- [x] Productos y carrito
- [x] Modales HTML puro (sin Angular Material)
- [x] Todos los componentes en HTML puro

### ✅ Componentes Verificados
- [x] Landing - HTML puro ✅
- [x] Home - HTML puro ✅
- [x] Login - HTML puro ✅
- [x] Register - HTML puro ✅
- [x] Verify2FA - HTML puro ✅
- [x] Forgot Password - HTML puro ✅
- [x] Reset Password - HTML puro ✅
- [x] Change Password - HTML puro ✅
- [x] Security Dashboard - HTML puro ✅
- [x] Backup Codes - HTML puro ✅
- [x] Profile - HTML puro ✅
- [x] Setup TOTP - HTML puro ✅

### ⚠️ Acciones Requeridas ANTES del Redespliegue

1. **Verificar que `environment.prod.ts` tenga la URL correcta del backend**
   - Actual: `https://backendbina-1.onrender.com/api/usuarios` ✅

2. **No se requieren variables de entorno en Vercel** (todo está hardcodeado en environment.prod.ts)

---

## 🚀 Pasos para Redespliegue

### Backend (Render)

1. **✅ Migración ya creada** (`0004_usuario_backup_codes.py`)

2. **Verificar variables de entorno en Render**:
   - Ir a https://dashboard.render.com
   - Seleccionar tu servicio Django
   - Ir a "Environment"
   - Verificar/Agregar:
     - `SENDGRID_API_KEY`
     - `SENDGRID_FROM_EMAIL`
     - `SENDGRID_FROM_NAME` (opcional)

3. **Hacer commit y push**:
   ```bash
   git add .
   git commit -m "Ready for redeployment - all endpoints implemented"
   git push origin main
   ```

4. **Render desplegará automáticamente** cuando detecte el push

### Frontend (Vercel)

1. **Verificar que `environment.prod.ts` esté correcto**:
   ```typescript
   apiUrl: 'https://backendbina-1.onrender.com/api/usuarios'
   ```

2. **Hacer commit y push**:
   ```bash
   cd FRONTBINA
   git add .
   git commit -m "Ready for redeployment - all features implemented"
   git push origin main
   ```

3. **Vercel desplegará automáticamente** cuando detecte el push

---

## 🔍 Verificaciones Post-Despliegue

### Backend
- [ ] Verificar que el servicio esté corriendo en Render
- [ ] Probar endpoint `/api/usuarios/csrf/`
- [ ] Verificar que las migraciones se ejecutaron correctamente
- [ ] Probar registro de usuario
- [ ] Probar login
- [ ] Probar endpoints nuevos:
  - `/api/usuarios/seguridad/estado/`
  - `/api/usuarios/cambiar-contrasena/`
  - `/api/usuarios/backup-codes/generar/`

### Frontend
- [ ] Verificar que el sitio esté accesible en Vercel
- [ ] Probar navegación entre páginas
- [ ] Probar registro y login
- [ ] Probar cambio de contraseña
- [ ] Probar generación de códigos de respaldo
- [ ] Verificar que los modales funcionen correctamente
- [ ] Probar agregar productos al carrito

---

## ⚠️ Problemas Conocidos y Soluciones

### Backend
1. **Migración faltante para `backup_codes`**:
   - **Solución**: Ejecutar `python manage.py makemigrations accounts`

2. **Variables de entorno faltantes**:
   - **Solución**: Configurar en Render Dashboard → Environment

### Frontend
1. **Build falla en Vercel**:
   - **Solución**: Verificar que `outputDirectory` en `vercel.json` coincida con `outputPath` en `angular.json`

2. **CORS errors**:
   - **Solución**: Verificar que `CORS_ALLOWED_ORIGINS` en Render incluya la URL de Vercel

---

## 📝 Notas Importantes

1. **Base de datos**: Render creará automáticamente la base de datos PostgreSQL si está configurada en `render.yaml`

2. **Migraciones**: Se ejecutarán automáticamente durante el build gracias a `build.sh`

3. **Archivos estáticos**: WhiteNoise los servirá automáticamente

4. **CORS**: Ya está configurado para permitir cualquier subdominio de Vercel (`*.vercel.app`)

5. **Sesiones**: Las cookies de sesión funcionarán correctamente con `SESSION_COOKIE_SECURE = True` en producción

---

## ✅ CONCLUSIÓN

**Estado**: ✅ **LISTO PARA REDESPLIEGUE**

**Acciones pendientes**:
1. ✅ Migración creada
2. Verificar variables de entorno en Render (2 minutos)
3. Hacer commit y push (1 minuto)

**Tiempo estimado total**: ~3 minutos

**Riesgo**: 🟢 **MUY BAJO** - Todo está configurado correctamente, solo falta verificar variables de entorno y hacer push.


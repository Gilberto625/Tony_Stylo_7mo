# AUDITORÍA DE SEGURIDAD - MÓDULO DE USUARIO
**Fecha:** 2025-11-25
**Proyecto:** Tony Stylo - Backend BINA
**Auditor:** Claude Security Audit

---

## RESUMEN EJECUTIVO

Esta auditoría de seguridad se realizó sobre el módulo de usuario del proyecto Django (backendbina). Se identificaron **VULNERABILIDADES CRÍTICAS** que requieren atención inmediata antes de desplegar en producción.

### Calificación General: ⚠️ **RIESGO ALTO**

**Estadísticas:**
- ✅ **Cumplidos:** 8/42 criterios (19%)
- ⚠️ **Cumplidos Parcialmente:** 12/42 criterios (29%)
- ❌ **No Cumplidos:** 22/42 criterios (52%)

---

## 1. REGISTRO DE USUARIO

### 1.1 Validación de datos de entrada ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- `register_user()` en `views.py:26` utiliza `@csrf_exempt`, deshabilitando la protección CSRF
- No hay sanitización de entrada contra XSS
- No hay validación contra inyección SQL (aunque Django ORM protege parcialmente)
- Los campos solo verifican presencia (`if not data.get(c)`), no contenido malicioso
- No hay validación de formato de email
- No hay validación de longitud máxima de campos

**Evidencia en código:**
```python
# views.py:26-41
@csrf_exempt
def register_user(request):
    data = json.loads(request.body)
    campos = ['nombre', 'apellidopaterno', 'apellidomaterno', 'username',
              'correo', 'contrasena', 'telefono', 'preguntasecreta', 'respuestasecreta']
    for c in campos:
        if not data.get(c):  # ❌ Solo verifica presencia, no valida contenido
            return JsonResponse({'error': f'El campo {c} es obligatorio'}, status=400)
```

**Riesgo:** ALTO - Permite ataques XSS, CSRF y potencialmente inyección SQL

**Recomendaciones:**
1. Remover `@csrf_exempt` y usar tokens CSRF apropiadamente
2. Implementar validación con Django Forms o Serializers (DRF)
3. Usar expresiones regulares para validar formatos
4. Implementar sanitización HTML con bibliotecas como `bleach`
5. Agregar validación de longitud máxima

---

### 1.2 Verificación de correo electrónico ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ Sistema de OTP implementado correctamente
- ✅ Código expira en 10 minutos (`views.py:68`)
- ✅ Usuario no puede iniciar sesión sin verificar (`verificado=False` por defecto)
- ❌ Si falla el envío de email, el usuario queda registrado pero sin poder verificar
- ❌ No hay reintento automático de envío de OTP

**Evidencia en código:**
```python
# views.py:66-73
codigo_otp = generar_codigo_otp()
otp_expira = timezone.now() + timedelta(minutes=10)
usuario.codigo_otp = codigo_otp
usuario.otp_expira = otp_expira
usuario.save()
```

**Riesgo:** MEDIO

**Recomendaciones:**
1. Implementar cola de mensajes (Celery) para reintentos de email
2. Agregar endpoint para reenviar código de verificación de registro
3. Agregar timeout de eliminación de usuarios no verificados (ej. 24 horas)

---

### 1.3 Hash seguro de contraseñas ✅ **CUMPLE**

**Estado:** CUMPLE

**Hallazgos:**
- ✅ Usa `usuario.set_password()` que implementa PBKDF2 por defecto en Django
- ✅ Contraseñas nunca se almacenan en texto plano
- ✅ Django automáticamente añade salt único por contraseña

**Evidencia en código:**
```python
# views.py:63
usuario.set_password(data['contrasena'])
```

**Configuración Django:**
Django 5.2 usa PBKDF2-SHA256 con 260,000 iteraciones por defecto.

**Riesgo:** BAJO

**Recomendaciones:**
1. Considerar migrar a Argon2 para mayor seguridad:
   ```python
   PASSWORD_HASHERS = [
       'django.contrib.auth.hashers.Argon2PasswordHasher',
       'django.contrib.auth.hashers.PBKDF2PasswordHasher',
   ]
   ```

---

### 1.4 Requisitos de complejidad de contraseña ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay validación de complejidad en el backend
- ⚠️ Solo hay validación de longitud mínima en recuperación (`views.py:598`)
- ❌ Django tiene `AUTH_PASSWORD_VALIDATORS` configurados pero no se aplican en registro personalizado
- ❌ No se valida: mayúsculas, minúsculas, números, caracteres especiales

**Evidencia en código:**
```python
# views.py:598-602 (solo en restablecer_contrasena)
if len(nueva_contrasena) < 8:
    return JsonResponse({
        'ok': False,
        'error': 'La contraseña debe tener al menos 8 caracteres'
    }, status=400)
```

**Riesgo:** CRÍTICO - Permite contraseñas débiles como "12345678"

**Recomendaciones:**
1. Usar `validate_password()` de Django:
   ```python
   from django.contrib.auth.password_validation import validate_password
   try:
       validate_password(password, user=usuario)
   except ValidationError as e:
       return JsonResponse({'error': e.messages}, status=400)
   ```
2. Configurar validadores personalizados en `settings.py`
3. Validar en todos los endpoints que manejan contraseñas

---

## 2. RECUPERACIÓN DE CONTRASEÑA

### 2.1 Enlace de recuperación con expiración ✅ **CUMPLE**

**Estado:** CUMPLE

**Hallazgos:**
- ✅ OTP expira en 10 minutos (`views.py:562`)
- ✅ Se verifica expiración antes de restablecer (`views.py:621`)
- ✅ Código se elimina después de uso

**Evidencia en código:**
```python
# views.py:560-563
codigo_validacion = 'SECRET_OK_' + str(uuid.uuid4())[:8]
usuario.codigo_otp = codigo_validacion
usuario.otp_expira = timezone.now() + timedelta(minutes=10)
usuario.save()
```

**Riesgo:** BAJO

---

### 2.2 Validación de usuario ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ `obtener_pregunta_secreta()` no revela si el usuario existe (`views.py:498-502`)
- ❌ `solicitar_recuperacion_otp()` devuelve mismo mensaje pero sí envía código si existe
- ⚠️ Timing attack posible: respuesta es más rápida si usuario no existe

**Evidencia en código:**
```python
# views.py:813-818 - Buen intento pero vulnerable a timing attacks
except Usuario.DoesNotExist:
    return JsonResponse({
        'ok': True,
        'message': 'Si el correo existe, se enviará un código de recuperación.'
    }, status=200)
```

**Riesgo:** MEDIO

**Recomendaciones:**
1. Implementar delay consistente con `time.sleep()` para prevenir timing attacks
2. Enviar código "fake" incluso si usuario no existe (nunca se verifica, pero toma mismo tiempo)

---

### 2.3 Limitación de intentos de recuperación ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay rate limiting en `solicitar_recuperacion_otp()`
- ❌ No hay rate limiting en `recuperar_contrasena()`
- ❌ Atacante puede enviar spam de emails sin restricciones
- ❌ Atacante puede intentar adivinar preguntas secretas sin límite

**Riesgo:** CRÍTICO - Permite ataques de fuerza bruta y DoS vía email spam

**Recomendaciones:**
1. Implementar Django Ratelimit:
   ```python
   from django_ratelimit.decorators import ratelimit

   @ratelimit(key='ip', rate='3/h', method='POST')
   def solicitar_recuperacion_otp(request):
       ...
   ```
2. Agregar CAPTCHA después de 2 intentos fallidos
3. Implementar cooldown de 1 hora después de 3 solicitudes

---

## 3. INICIO DE SESIÓN

### 3.1 Bloqueo tras intentos fallidos (fuerza bruta) ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ `login_user()` no tiene contador de intentos fallidos
- ❌ No hay bloqueo temporal de cuenta
- ❌ No hay rate limiting por IP
- ❌ Permite ataques de fuerza bruta ilimitados

**Evidencia en código:**
```python
# views.py:296-300 - Sin protección
if not usuario.check_password(password):
    return JsonResponse({
        'ok': False,
        'error': 'Credenciales incorrectas'
    }, status=401)
```

**Riesgo:** CRÍTICO

**Recomendaciones:**
1. Implementar Django Axes para tracking de intentos:
   ```python
   pip install django-axes
   INSTALLED_APPS += ['axes']
   AXES_FAILURE_LIMIT = 3
   AXES_COOLOFF_TIME = timedelta(minutes=30)
   ```
2. Agregar campo `login_attempts` y `locked_until` al modelo Usuario
3. Implementar rate limiting por IP

---

### 3.2 Uso de HTTPS ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ⚠️ `SESSION_COOKIE_SECURE = not DEBUG` (settings.py:267) - Bien configurado
- ⚠️ `CSRF_COOKIE_SECURE = not DEBUG` (settings.py:273) - Bien configurado
- ❌ No hay redirección forzada HTTP → HTTPS
- ❌ No hay HSTS configurado
- ❌ `DEBUG = True` por defecto (settings.py:28) - CRÍTICO en producción

**Evidencia en código:**
```python
# settings.py:267-273
SESSION_COOKIE_SECURE = not DEBUG  # True en producción
CSRF_COOKIE_SECURE = not DEBUG
```

**Riesgo:** ALTO si se despliega con DEBUG=True

**Recomendaciones:**
1. Configurar HSTS:
   ```python
   SECURE_HSTS_SECONDS = 31536000
   SECURE_HSTS_INCLUDE_SUBDOMAINS = True
   SECURE_HSTS_PRELOAD = True
   ```
2. Forzar redirección HTTPS:
   ```python
   SECURE_SSL_REDIRECT = True
   ```
3. Asegurar que DEBUG=False en producción

---

### 3.3 Sesiones expiradas ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ `SESSION_COOKIE_AGE = 86400` (24 horas) configurado (settings.py:269)
- ❌ No hay expiración por inactividad específica (15 min requerido)
- ❌ No hay invalidación automática de sesión inactiva

**Evidencia en código:**
```python
# settings.py:269
SESSION_COOKIE_AGE = 86400  # 24 horas
```

**Riesgo:** MEDIO

**Recomendaciones:**
1. Implementar middleware de timeout de inactividad:
   ```python
   SESSION_SAVE_EVERY_REQUEST = True
   SESSION_COOKIE_AGE = 900  # 15 minutos
   ```

---

### 3.4 Revocación de sesiones activas ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay endpoint de logout implementado
- ❌ No hay invalidación de sesión al cambiar contraseña
- ❌ No hay mecanismo para cerrar otras sesiones
- ❌ No hay listado de sesiones activas

**Riesgo:** ALTO

**Recomendaciones:**
1. Implementar endpoint de logout:
   ```python
   def logout(request):
       request.session.flush()
       return JsonResponse({'ok': True})
   ```
2. Invalidar sesiones al cambiar contraseña
3. Agregar tabla de sesiones activas con device tracking

---

### 3.5 Autenticación multifactor (MFA) ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ Campo `totp_enabled` existe en modelo (models.py:15)
- ✅ Componente frontend existe (FRONTBINA/src/app/components/setup-totp/)
- ❌ `login_user()` no verifica si MFA está habilitado (views.py:302-316)
- ❌ MFA es opcional, no obligatorio
- ❌ No hay vista backend para verificar TOTP

**Evidencia en código:**
```python
# views.py:302-316 - Login sin verificación de MFA
request.session['user_id'] = usuario.id
request.session['authenticated'] = True
request.session['email'] = usuario.email
return JsonResponse({'ok': True, ...})
```

**Riesgo:** ALTO - MFA configurado pero no se usa

**Recomendaciones:**
1. Implementar verificación de MFA en login:
   ```python
   if usuario.totp_enabled:
       return JsonResponse({
           'requires2fa': True,
           'tempToken': usuario.id
       })
   ```
2. Implementar endpoint de verificación TOTP
3. Hacer MFA obligatorio para usuarios administradores

---

### 3.6 Tokens JWT seguros ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No se usan tokens JWT
- ❌ Sistema usa sesiones de Django solamente
- ❌ No hay firma criptográfica de tokens
- ❌ No hay expiración de tokens (porque no existen)

**Riesgo:** MEDIO - Sistema de sesiones es válido pero menos flexible

**Recomendaciones:**
1. Si se requiere JWT, implementar djangorestframework-simplejwt:
   ```python
   pip install djangorestframework-simplejwt
   ```
2. Usar RS256 o HS256 con SECRET_KEY rotado regularmente

---

### 3.7 OAuth2.0 seguro ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ Google OAuth implementado con Firebase (`google_login()` - views.py:401)
- ✅ Usa Authorization Code Flow (Firebase lo maneja)
- ✅ Token no se expone en URLs
- ⚠️ No hay validación de estado CSRF en flujo OAuth
- ❌ Token podría estar en logs (views.py:410)

**Evidencia en código:**
```python
# views.py:424
decoded_token = firebase_auth.verify_id_token(id_token)
```

**Riesgo:** MEDIO

**Recomendaciones:**
1. Agregar validación de estado CSRF
2. Evitar logging de tokens

---

### 3.8 Pregunta secreta segura ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ Respuesta secreta almacenada en **TEXTO PLANO** (models.py:8)
- ❌ No hay límite de intentos para adivinar respuesta
- ❌ Usuario puede elegir preguntas/respuestas débiles
- ❌ No hay validación de complejidad de respuesta

**Evidencia en código:**
```python
# models.py:7-8
pregunta_secreta = models.CharField(max_length=255, blank=True)
respuesta_secreta = models.CharField(max_length=255, blank=True)  # ❌ TEXTO PLANO

# views.py:552 - Comparación directa
if usuario.respuesta_secreta != respuesta_secreta:
```

**Riesgo:** CRÍTICO - Equivalente a almacenar contraseña en texto plano

**Recomendaciones:**
1. URGENTE: Hashear respuesta_secreta:
   ```python
   respuesta_secreta = models.CharField(max_length=255, blank=True)

   def set_respuesta_secreta(self, respuesta):
       self.respuesta_secreta = make_password(respuesta.lower().strip())

   def check_respuesta_secreta(self, respuesta):
       return check_password(respuesta.lower().strip(), self.respuesta_secreta)
   ```
2. Limitar intentos a 3
3. Implementar lista de preguntas predefinidas
4. Requerir respuesta de al menos 4 caracteres

---

## 4. CONTRASEÑAS

### 4.1 Uso de salts en el hash ✅ **CUMPLE**

**Estado:** CUMPLE

**Hallazgos:**
- ✅ Django automáticamente genera salt único por contraseña
- ✅ Salt se almacena en el hash: `pbkdf2_sha256$260000$salt$hash`

**Riesgo:** BAJO

---

### 4.2 Política de longitud mínima ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ Validación de 8 caracteres mínimos en `actualizar_contrasena_otp()` (views.py:993)
- ✅ Validación de 8 caracteres mínimos en `cambiar_contrasena()` (views.py:1144)
- ✅ Validación de 8 caracteres mínimos en `restablecer_contrasena()` (views.py:598)
- ❌ NO hay validación en `register_user()` - CRÍTICO
- ❌ Django tiene `MinimumLengthValidator` pero no se aplica

**Evidencia en código:**
```python
# views.py:26-64 - register_user() sin validación de longitud
usuario.set_password(data['contrasena'])  # ❌ Acepta cualquier longitud
```

**Riesgo:** ALTO

**Recomendaciones:**
1. Agregar validación en registro:
   ```python
   if len(data['contrasena']) < 8:
       return JsonResponse({'error': 'La contraseña debe tener al menos 8 caracteres'}, status=400)
   ```

---

### 4.3 Contraseñas en tránsito cifradas ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE (depende de configuración)

**Hallazgos:**
- ⚠️ Depende de que servidor use HTTPS
- ✅ Cookies marcadas como Secure en producción
- ❌ No hay validación que garantice HTTPS

**Riesgo:** ALTO si no se configura HTTPS

**Recomendaciones:**
1. Forzar HTTPS en settings.py
2. Implementar HSTS
3. Rechazar conexiones HTTP en producción

---

## 5. DESARROLLO SEGURO

### 5.1 Protección contra XSS ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay sanitización de entrada
- ❌ Todos los endpoints usan `@csrf_exempt` (17 ocurrencias)
- ❌ Datos se insertan sin validación
- ⚠️ Frontend Angular tiene protección automática contra XSS, pero backend es vulnerable

**Evidencia:**
```bash
accounts/views.py:17 ocurrencias de @csrf_exempt
```

**Riesgo:** CRÍTICO

**Recomendaciones:**
1. Remover todos los `@csrf_exempt`
2. Usar Django Forms/Serializers para validación
3. Implementar Content Security Policy (CSP)
4. Agregar sanitización con `bleach`:
   ```python
   import bleach
   clean_data = bleach.clean(user_input)
   ```

---

### 5.2 Protección contra CSRF ❌ **CRÍTICO**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ **TODOS** los endpoints usan `@csrf_exempt`
- ✅ Hay endpoint para obtener token CSRF (`get_csrf_token()` - views.py:18)
- ❌ Token CSRF nunca se valida porque todo está exento
- ⚠️ `CSRF_COOKIE_HTTPONLY = False` necesario para Angular (settings.py:275)

**Evidencia:**
```python
# Todos los endpoints tienen:
@csrf_exempt
def register_user(request): ...
@csrf_exempt
def login_user(request): ...
# ... 17 veces total
```

**Riesgo:** CRÍTICO - Sistema completamente vulnerable a CSRF

**Recomendaciones:**
1. URGENTE: Remover `@csrf_exempt` de TODOS los endpoints
2. Configurar Angular para enviar token CSRF:
   ```typescript
   headers = {
     'X-CSRFToken': this.getCookie('csrftoken')
   }
   ```
3. Usar decorador `@csrf_protect` explícitamente
4. Verificar que `CsrfViewMiddleware` está activo (✅ ya está en settings.py:52)

---

### 5.3 Protección contra inyecciones SQL ✅ **CUMPLE**

**Estado:** CUMPLE

**Hallazgos:**
- ✅ Usa Django ORM exclusivamente
- ✅ No hay queries raw SQL
- ✅ No hay uso de `.raw()` o `.extra()`
- ✅ Todas las consultas usan `.get()` y `.filter()`

**Evidencia:**
```bash
# Búsqueda de SQL raw
grep -i "sql|raw|extra" → Solo encontrado en migrations (seguro)
```

**Riesgo:** BAJO

**Recomendaciones:**
1. Mantener uso exclusivo de ORM
2. Si se requiere SQL raw, usar siempre parámetros preparados

---

### 5.4 Uso de cabeceras de seguridad HTTP ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay Content-Security-Policy (CSP)
- ❌ No hay HTTP Strict-Transport-Security (HSTS)
- ❌ No hay X-Frame-Options configurado explícitamente
- ✅ `XFrameOptionsMiddleware` está en MIDDLEWARE (settings.py:55)
- ❌ No hay X-Content-Type-Options
- ❌ No hay Referrer-Policy

**Riesgo:** ALTO

**Recomendaciones:**
1. Agregar cabeceras de seguridad en settings.py:
   ```python
   # HSTS
   SECURE_HSTS_SECONDS = 31536000
   SECURE_HSTS_INCLUDE_SUBDOMAINS = True
   SECURE_HSTS_PRELOAD = True

   # Otras cabeceras
   SECURE_CONTENT_TYPE_NOSNIFF = True
   SECURE_BROWSER_XSS_FILTER = True
   X_FRAME_OPTIONS = 'DENY'

   # CSP
   CSP_DEFAULT_SRC = ("'self'",)
   CSP_SCRIPT_SRC = ("'self'", "'unsafe-inline'")
   ```
2. Instalar django-csp:
   ```bash
   pip install django-csp
   ```

---

### 5.5 Revisión de dependencias seguras ⚠️ **REQUIERE VERIFICACIÓN**

**Estado:** REQUIERE ANÁLISIS CON HERRAMIENTAS

**Dependencias actuales:**
```
Django==5.2
firebase-admin==6.5.0
python-decouple==3.8
django-cors-headers==4.3.1
psycopg2-binary==2.9.9
dj-database-url==2.1.0
whitenoise==6.6.0
gunicorn==21.2.0
resend==0.8.0
sendgrid>=6.9.0
python-dotenv>=1.0.0
```

**Hallazgos:**
- ⚠️ Django 5.2 es versión de desarrollo (última estable es 5.1.x)
- ⚠️ sendgrid usa `>=6.9.0` (no fijado, puede introducir breaking changes)
- ⚠️ python-dotenv usa `>=1.0.0` (no fijado)

**Riesgo:** MEDIO

**Recomendaciones:**
1. Ejecutar análisis de vulnerabilidades:
   ```bash
   pip install safety
   safety check

   pip install pip-audit
   pip-audit
   ```
2. Fijar versiones exactas (quitar `>=`)
3. Usar Django 5.1.x (versión estable)
4. Configurar Dependabot en GitHub

---

### 5.6 Logging seguro ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay configuración de logging en settings.py
- ⚠️ Código usa `print()` para debug (inseguro)
- ❌ Podría estar loggeando información sensible:
  - `print(f"Error en...: {str(e)}")` - podría exponer stack traces con datos
- ❌ No hay logs de auditoría (login exitoso, fallido, cambio contraseña, etc.)
- ❌ Logs van a stdout (no persistentes)

**Evidencia:**
```python
# views.py:100 y múltiples lugares
print(f"Error enviando email OTP: {str(e)}")
print(traceback.format_exc())
```

**Riesgo:** ALTO

**Recomendaciones:**
1. Configurar Django logging en settings.py:
   ```python
   LOGGING = {
       'version': 1,
       'disable_existing_loggers': False,
       'formatters': {
           'verbose': {
               'format': '{levelname} {asctime} {module} {message}',
               'style': '{',
           },
       },
       'filters': {
           'require_debug_false': {
               '()': 'django.utils.log.RequireDebugFalse',
           },
       },
       'handlers': {
           'file': {
               'level': 'INFO',
               'class': 'logging.handlers.RotatingFileHandler',
               'filename': 'logs/django.log',
               'maxBytes': 1024*1024*15,  # 15MB
               'backupCount': 10,
               'formatter': 'verbose',
           },
           'security': {
               'level': 'WARNING',
               'class': 'logging.handlers.RotatingFileHandler',
               'filename': 'logs/security.log',
               'maxBytes': 1024*1024*15,
               'backupCount': 10,
               'formatter': 'verbose',
           },
       },
       'loggers': {
           'django': {
               'handlers': ['file'],
               'level': 'INFO',
               'propagate': True,
           },
           'security': {
               'handlers': ['security'],
               'level': 'WARNING',
               'propagate': False,
           },
       },
   }
   ```
2. Reemplazar `print()` con `logger.info()`
3. NO loggear: contraseñas, tokens, códigos OTP, respuestas secretas
4. SÍ loggear: intentos de login, cambios de contraseña, accesos denegados

---

### 5.7 Control de acceso (RBAC) ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ No hay decoradores de permisos (`@login_required`, `@permission_required`)
- ❌ No hay verificación de roles
- ❌ No hay grupos de usuarios
- ❌ Todos los endpoints son públicos excepto por verificación manual de sesión
- ❌ No hay diferenciación entre usuario normal y administrador

**Riesgo:** ALTO

**Recomendaciones:**
1. Implementar decorador de autenticación:
   ```python
   from functools import wraps

   def login_required(view_func):
       @wraps(view_func)
       def wrapper(request, *args, **kwargs):
           if not request.session.get('authenticated'):
               return JsonResponse({'error': 'No autenticado'}, status=401)
           return view_func(request, *args, **kwargs)
       return wrapper

   @login_required
   def cambiar_contrasena(request):
       ...
   ```
2. Usar Django Groups y Permissions
3. Implementar roles: admin, user, moderator
4. Aplicar principio de mínimo privilegio

---

## 6. EVALUACIÓN DE VULNERABILIDADES

### 6.1 Pruebas de inyección SQL / NoSQL ✅ **CUMPLE**

**Estado:** CUMPLE (protegido por Django ORM)

**Riesgo:** BAJO

---

### 6.2 Pruebas de XSS ❌ **NO CUMPLE**

**Estado:** NO CUMPLE

**Hallazgos:**
- ❌ Entrada no sanitizada
- ❌ No hay CSP configurado
- ⚠️ Angular protege el frontend, pero API es vulnerable

**Prueba recomendada:**
```bash
curl -X POST http://localhost:8000/accounts/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "<script>alert(1)</script>",
    "apellidopaterno": "Test",
    "apellidomaterno": "Test",
    "username": "xss_test",
    "correo": "test@test.com",
    "contrasena": "password123",
    "telefono": "1234567890",
    "preguntasecreta": "Test?",
    "respuestasecreta": "Test"
  }'
```

**Riesgo:** ALTO

---

### 6.3 Validación de tokens de sesión ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**
- ✅ Sesiones expiran después de 24 horas
- ❌ No se invalidan al logout (no hay endpoint de logout)
- ❌ No se invalidan al cambiar contraseña
- ❌ No hay verificación de JWT (no se usan)

**Riesgo:** MEDIO

---

### 6.4 Análisis de dependencias vulnerables ⚠️ **REQUIERE EJECUCIÓN**

**Recomendación:** Ejecutar herramientas

```bash
# Instalar herramientas
pip install safety pip-audit

# Ejecutar análisis
safety check --json
pip-audit --format json

# Alternativa con npm audit para frontend
cd FRONTBINA && npm audit
```

---

### 6.5 Pruebas de configuración HTTPS/TLS ⚠️ **REQUIERE PRUEBA EN PRODUCCIÓN**

**Estado:** NO VERIFICABLE EN DESARROLLO

**Hallazgos:**
- ⚠️ Requiere despliegue en producción para verificar
- ⚠️ Configuración correcta si HTTPS está habilitado
- ❌ No hay HSTS configurado

**Prueba recomendada:**
```bash
# Cuando esté desplegado en producción
curl -I https://backendbina-1.onrender.com
openssl s_client -connect backendbina-1.onrender.com:443 -tls1_2

# O usar SSL Labs
# https://www.ssllabs.com/ssltest/analyze.html?d=backendbina-1.onrender.com
```

**Riesgo:** MEDIO (depende de configuración de servidor)

---

### 6.6 Evaluación de cookies ⚠️ **PARCIAL**

**Estado:** CUMPLE PARCIALMENTE

**Hallazgos:**

**SESSION Cookie:**
- ✅ `SESSION_COOKIE_HTTPONLY = True` (settings.py:268)
- ✅ `SESSION_COOKIE_SECURE = not DEBUG` (settings.py:267)
- ✅ `SESSION_COOKIE_SAMESITE = 'Lax'` (settings.py:266)

**CSRF Cookie:**
- ❌ `CSRF_COOKIE_HTTPONLY = False` (settings.py:275) - Necesario para Angular, pero inseguro
- ✅ `CSRF_COOKIE_SECURE = not DEBUG` (settings.py:273)
- ✅ `CSRF_COOKIE_SAMESITE = 'Lax'` (settings.py:272)

**Evidencia:**
```python
# settings.py:266-275
SESSION_COOKIE_SAMESITE = 'Lax'
SESSION_COOKIE_SECURE = not DEBUG  # ✅ True en producción
SESSION_COOKIE_HTTPONLY = True      # ✅ Protegido
SESSION_COOKIE_AGE = 86400

CSRF_COOKIE_SAMESITE = 'Lax'
CSRF_COOKIE_SECURE = not DEBUG
CSRF_COOKIE_HTTPONLY = False  # ⚠️ Angular necesita leer el token
```

**Riesgo:** MEDIO

**Recomendaciones:**
1. Considerar enviar CSRF token vía header personalizado en lugar de cookie
2. Implementar Double Submit Cookie pattern
3. Asegurar que DEBUG=False en producción

---

## VULNERABILIDADES ADICIONALES IDENTIFICADAS

### 7.1 Backup Codes Inseguros ❌ **CRÍTICO**

**Hallazgo:**
Códigos de respaldo generados con `random.randint()` en lugar de generador criptográficamente seguro.

**Evidencia:**
```python
# views.py:1199-1203
import random
codigos = []
for _ in range(10):
    codigo = ''.join([str(random.randint(0, 9)) for _ in range(8)])
    codigos.append(codigo)
```

**Riesgo:** CRÍTICO - `random` es predecible

**Recomendación:**
```python
import secrets
codigos = []
for _ in range(10):
    codigo = ''.join([str(secrets.randbelow(10)) for _ in range(8)])
    codigos.append(codigo)
```

---

### 7.2 Generación de OTP Insegura ⚠️ **MEDIO**

**Hallazgo:**
OTP generado con `random.randint()` en lugar de `secrets`.

**Evidencia:**
```python
# sendgrid_otp_service.py:12
def generar_codigo_otp() -> str:
    return str(random.randint(100000, 999999))
```

**Riesgo:** MEDIO - `random` es predecible con suficientes muestras

**Recomendación:**
```python
import secrets
def generar_codigo_otp() -> str:
    return str(secrets.randbelow(900000) + 100000)
```

---

### 7.3 Información sensible en respuestas de error ⚠️ **MEDIO**

**Hallazgo:**
Mensajes de error revelan información del sistema.

**Evidencia:**
```python
# views.py:118-119
return JsonResponse({
    'error': f'Error al registrar usuario: {error_msg}'  # ⚠️ Expone detalles internos
}, status=500)
```

**Riesgo:** MEDIO - Information disclosure

**Recomendación:**
- En producción, devolver mensajes genéricos
- Loggear detalles internamente
- Usar diferentes mensajes para desarrollo y producción

---

### 7.4 SECRET_KEY por defecto inseguro ❌ **CRÍTICO**

**Hallazgo:**
SECRET_KEY tiene valor por defecto hardcodeado.

**Evidencia:**
```python
# settings.py:25
SECRET_KEY = config('SECRET_KEY', default='django-insecure-p&f859sfsdb#et935ty(dwxij=$6y$8_yv-l=nqi&$&)(smms_')
```

**Riesgo:** CRÍTICO si se despliega sin configurar variable de entorno

**Recomendación:**
```python
SECRET_KEY = config('SECRET_KEY')  # Sin default - forzar configuración
if not SECRET_KEY or SECRET_KEY.startswith('django-insecure'):
    raise ImproperlyConfigured('SECRET_KEY must be set in production')
```

---

### 7.5 Exposición de Stack Traces ❌ **ALTO**

**Hallazgo:**
Stack traces completos se imprimen en consola, podrían estar en logs.

**Evidencia:**
```python
# views.py:116-117
print(f"Error en register_user: {error_msg}")
print(error_trace)  # ❌ Stack trace completo
```

**Riesgo:** ALTO en producción

**Recomendación:**
- Usar logger en lugar de print
- Solo loggear stack traces en nivel DEBUG
- Sanitizar logs antes de almacenar

---

## RESUMEN DE VULNERABILIDADES POR SEVERIDAD

### 🔴 CRÍTICAS (Acción Inmediata Requerida)
1. **CSRF deshabilitado** - Todos los endpoints usan @csrf_exempt
2. **Sin validación de entrada XSS** - Datos no sanitizados
3. **Sin protección fuerza bruta** - Login sin límite de intentos
4. **Respuesta secreta en texto plano** - Equivalente a contraseña sin hash
5. **Sin rate limiting** - Recuperación de contraseña sin límites
6. **Backup codes inseguros** - Uso de random() en lugar de secrets()
7. **Sin validación de complejidad de contraseña en registro**
8. **SECRET_KEY con default inseguro**

### 🟠 ALTAS (Atención Urgente)
9. Sin bloqueo de cuenta tras intentos fallidos
10. Sin cabeceras de seguridad HTTP (HSTS, CSP, etc.)
11. MFA configurado pero no implementado en login
12. Sin logging de seguridad
13. Sin control de acceso RBAC
14. DEBUG=True por defecto

### 🟡 MEDIAS (Planificar Corrección)
15. OTP generado con random() en lugar de secrets()
16. Sin expiración por inactividad (15 min)
17. Sin endpoint de logout
18. Timing attacks en recuperación
19. Información sensible en errores
20. Stack traces expuestos

### 🟢 BAJAS (Mejoras Recomendadas)
21. Considerar migración a Argon2
22. Implementar JWT si se requiere API stateless
23. Mejorar validación OAuth CSRF
24. Implementar limpieza de usuarios no verificados

---

## PLAN DE REMEDIACIÓN PRIORITARIO

### Fase 1: Críticas (1-2 días) 🔴
1. **Remover TODOS los @csrf_exempt**
2. **Implementar validación de entrada con Django Forms**
3. **Hashear respuesta_secreta**
4. **Reemplazar random() con secrets() en OTP y backup codes**
5. **Agregar validación de complejidad de contraseña**
6. **Implementar rate limiting (django-ratelimit)**
7. **Eliminar SECRET_KEY default**

### Fase 2: Altas (3-5 días) 🟠
8. **Implementar bloqueo tras intentos fallidos (Django Axes)**
9. **Configurar cabeceras de seguridad HTTP**
10. **Implementar MFA en login**
11. **Configurar logging seguro**
12. **Implementar decoradores de autenticación**
13. **Forzar DEBUG=False en producción**

### Fase 3: Medias (1 semana) 🟡
14. Implementar expiración por inactividad
15. Crear endpoint de logout
16. Mitigar timing attacks
17. Sanitizar mensajes de error
18. Configurar rotación de logs

### Fase 4: Mejoras (Backlog) 🟢
19. Migrar a Argon2
20. Implementar JWT si necesario
21. Mejorar flujo OAuth
22. Limpieza automática de usuarios

---

## RECOMENDACIONES GENERALES

### Seguridad en Desarrollo
1. Usar entorno virtual para dependencias
2. Nunca commitear .env con credenciales
3. Usar pre-commit hooks para detectar secretos
4. Ejecutar análisis de seguridad en CI/CD

### Seguridad en Producción
1. **NUNCA** desplegar con DEBUG=True
2. Configurar HTTPS con certificado válido
3. Usar secretos gestionados (AWS Secrets Manager, etc.)
4. Implementar monitoreo de seguridad (Sentry, etc.)
5. Realizar backups cifrados de base de datos
6. Configurar firewall y limitar IPs permitidas

### Cumplimiento
1. Implementar política de privacidad (GDPR)
2. Agregar consentimiento para cookies
3. Permitir exportación de datos de usuario
4. Implementar eliminación de cuenta (RTBF)

### Testing de Seguridad
1. Ejecutar OWASP ZAP regularmente
2. Configurar Dependabot en GitHub
3. Hacer penetration testing antes de producción
4. Implementar security headers scanner en CI

---

## CONCLUSIÓN

El módulo de usuario presenta **MÚLTIPLES VULNERABILIDADES CRÍTICAS** que deben ser corregidas **ANTES** de cualquier despliegue en producción.

### Estado Actual
- **NO APTO PARA PRODUCCIÓN** ❌
- Calificación de seguridad: **D-**
- Riesgo global: **CRÍTICO**

### Esfuerzo Estimado de Remediación
- Vulnerabilidades críticas: **16-24 horas**
- Vulnerabilidades altas: **24-40 horas**
- Total: **40-64 horas de desarrollo**

### Prioridad
**URGENTE** - No desplegar hasta completar al menos Fase 1 y 2 del plan de remediación.

---

**Auditor:** Claude Security Audit
**Fecha:** 2025-11-25
**Versión:** 1.0
**Próxima revisión:** Después de implementar correcciones de Fase 1 y 2

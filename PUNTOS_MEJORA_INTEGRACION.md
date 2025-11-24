# 📋 Puntos de Mejora para Integración Backend-Frontend

## 🔴 CRÍTICOS (Deben corregirse antes del despliegue)

### 1. **Falta Endpoint para Verificar Sesión Activa**
**Problema**: El frontend solo verifica si hay un usuario en `localStorage`, pero no valida con el backend si la sesión sigue activa.

**Impacto**: 
- Usuarios pueden acceder a rutas protegidas aunque su sesión haya expirado en el backend
- El guard de autenticación (`auth.guard.ts`) no es confiable

**Solución**: Crear endpoint en el backend:
```python
# En accounts/views.py
@ensure_csrf_cookie
def verificar_sesion(request):
    """Verifica si el usuario tiene una sesión activa"""
    if request.session.get('authenticated') and request.session.get('user_id'):
        try:
            usuario = Usuario.objects.get(id=request.session['user_id'])
            return JsonResponse({
                'ok': True,
                'usuario': {
                    'id': usuario.id,
                    'email': usuario.email,
                    'username': usuario.username,
                }
            })
        except Usuario.DoesNotExist:
            request.session.flush()
            return JsonResponse({'ok': False}, status=401)
    return JsonResponse({'ok': False}, status=401)
```

**Agregar a `accounts/urls.py`**:
```python
path('verificar-sesion/', views.verificar_sesion, name='verificar_sesion'),
```

**Actualizar `auth.service.ts`** para verificar sesión al iniciar:
```typescript
ngOnInit() {
  // Verificar sesión con el backend
  this.http.get(`${this.apiUrl}/verificar-sesion/`, { withCredentials: true })
    .subscribe({
      next: (response: any) => {
        if (response.ok) {
          this.setCurrentUser(response.usuario);
        } else {
          this.logout();
        }
      },
      error: () => this.logout()
    });
}
```

---

### 2. **Falta Endpoint para Cerrar Sesión (Logout)**
**Problema**: No hay endpoint en el backend para cerrar sesión. El frontend solo limpia `localStorage`.

**Impacto**: La sesión del backend permanece activa aunque el usuario cierre sesión en el frontend.

**Solución**: Crear endpoint en el backend:
```python
# En accounts/views.py
@csrf_exempt
def logout_user(request):
    """Cierra la sesión del usuario"""
    if request.method == 'POST':
        request.session.flush()
        return JsonResponse({'ok': True, 'message': 'Sesión cerrada exitosamente'})
    return JsonResponse({'ok': False, 'error': 'Método no permitido'}, status=405)
```

**Agregar a `accounts/urls.py`**:
```python
path('logout/', views.logout_user, name='logout'),
```

**Actualizar `auth.service.ts`**:
```typescript
logout(): Observable<any> {
  return this.http.post(
    `${this.apiUrl}/logout/`,
    {},
    { withCredentials: true }
  ).pipe(
    tap(() => {
      this.currentUserSubject.next(null);
      this.isAuthenticatedSubject.next(false);
      localStorage.removeItem('currentUser');
    })
  );
}
```

---

### 3. **Endpoints Inexistentes en el Frontend**
**Problema**: El `auth.service.ts` llama a endpoints que no existen en el backend:
- `/recuperar/email/` (línea 256)
- `/restablecer/email/` (línea 270, 378)
- `/totp/configurar/` (línea 284)
- `/totp/habilitar/` (línea 298)
- `/backup-codes/generar/` (línea 332)
- `/seguridad/estado/` (línea 346)
- `/login/2fa/solicitar-codigo/` (línea 360)

**Impacto**: Errores 404 cuando se intentan usar estas funcionalidades.

**Solución**: 
- **Opción 1**: Eliminar estos métodos del frontend si no se van a implementar
- **Opción 2**: Implementar estos endpoints en el backend
- **Opción 3**: Comentar estos métodos y agregar un TODO

**Recomendación**: Comentar los métodos no implementados y agregar un comentario indicando que están pendientes.

---

### 4. **Uso Inseguro del ID de Usuario como tempToken**
**Problema**: En el registro y login, se usa el ID del usuario directamente como `tempToken`:
```python
# En views.py línea 84, 332
'tempToken': str(usuario.id)
```

**Impacto**: 
- Cualquiera que conozca el ID puede intentar verificar códigos OTP
- No hay expiración real del token
- Vulnerable a ataques de fuerza bruta

**Solución**: Generar tokens temporales seguros:
```python
import secrets
import hashlib
from datetime import datetime

def generar_temp_token(usuario_id):
    """Genera un token temporal seguro"""
    timestamp = str(int(datetime.now().timestamp()))
    random = secrets.token_urlsafe(32)
    token_data = f"{usuario_id}:{timestamp}:{random}"
    token = hashlib.sha256(token_data.encode()).hexdigest()[:32]
    
    # Guardar en sesión con expiración
    request.session[f'temp_token_{token}'] = {
        'usuario_id': usuario_id,
        'expira': timezone.now() + timedelta(minutes=10)
    }
    return token
```

---

## 🟡 IMPORTANTES (Recomendados para mejor funcionamiento)

### 5. **Configuración de CORS para Producción**
**Problema**: La configuración de CORS permite cualquier subdominio de Vercel, pero puede haber problemas con cookies.

**Verificar en `settings.py`**:
- ✅ `CORS_ALLOW_CREDENTIALS = True` (correcto)
- ✅ `SESSION_COOKIE_SAMESITE = 'Lax'` (correcto)
- ⚠️ `SESSION_COOKIE_SECURE = not DEBUG` - Verificar que en producción sea `True`

**Recomendación**: Agregar logging para ver qué orígenes están siendo bloqueados:
```python
# En settings.py, agregar middleware personalizado para debug
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'corsheaders': {
            'handlers': ['console'],
            'level': 'DEBUG',
        },
    },
}
```

---

### 6. **Manejo de Errores Inconsistente**
**Problema**: Algunos endpoints devuelven `{'ok': True/False}`, otros devuelven `{'error': '...'}`, y otros solo códigos HTTP.

**Impacto**: El frontend debe manejar múltiples formatos de respuesta.

**Solución**: Estandarizar respuestas:
```python
# Formato estándar para éxito
{
    'ok': True,
    'message': '...',
    'data': {...}  # opcional
}

# Formato estándar para error
{
    'ok': False,
    'error': '...',
    'code': 'ERROR_CODE'  # opcional
}
```

---

### 7. **Validación de Campos en el Backend**
**Problema**: Algunas validaciones solo están en el frontend (ej: formato de email, longitud de contraseña).

**Impacto**: Si alguien hace una petición directa al backend, puede saltarse las validaciones.

**Solución**: Agregar validaciones en el backend:
```python
from django.core.validators import validate_email
from django.core.exceptions import ValidationError

def register_user(request):
    # ... código existente ...
    
    # Validar email
    try:
        validate_email(data['correo'])
    except ValidationError:
        return JsonResponse({'error': 'Email inválido'}, status=400)
    
    # Validar contraseña
    if len(data['contrasena']) < 8:
        return JsonResponse({'error': 'La contraseña debe tener al menos 8 caracteres'}, status=400)
```

---

### 8. **Falta Validación de Sesión en Endpoints Protegidos**
**Problema**: No hay decorador o middleware para verificar que el usuario esté autenticado en endpoints protegidos.

**Solución**: Crear decorador:
```python
from functools import wraps

def login_required_json(view_func):
    """Decorador para verificar autenticación en vistas JSON"""
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.session.get('authenticated'):
            return JsonResponse({
                'ok': False,
                'error': 'No autenticado'
            }, status=401)
        return view_func(request, *args, **kwargs)
    return wrapper

# Uso:
@login_required_json
def perfil_usuario(request):
    # ...
```

---

### 9. **Rate Limiting Faltante**
**Problema**: No hay límites de intentos para login, registro, o verificación de OTP.

**Impacto**: Vulnerable a ataques de fuerza bruta.

**Solución**: Implementar rate limiting:
```python
# Instalar: pip install django-ratelimit
from django_ratelimit.decorators import ratelimit

@ratelimit(key='ip', rate='5/m', method='POST')
@csrf_exempt
def login_user(request):
    # ...
```

---

### 10. **Falta Endpoint para Obtener Perfil del Usuario**
**Problema**: No hay endpoint para obtener los datos del usuario autenticado.

**Solución**: Crear endpoint:
```python
@login_required_json
def perfil_usuario(request):
    """Obtiene el perfil del usuario autenticado"""
    usuario = Usuario.objects.get(id=request.session['user_id'])
    return JsonResponse({
        'ok': True,
        'usuario': {
            'id': usuario.id,
            'email': usuario.email,
            'username': usuario.username,
            'first_name': usuario.first_name,
            'last_name': usuario.last_name,
            'telefono': usuario.telefono,
            'verificado': usuario.verificado,
            'totp_enabled': usuario.totp_enabled,
        }
    })
```

---

## 🟢 MEJORAS OPCIONALES (Para optimización)

### 11. **Manejo de Refresh Token o Renovación de Sesión**
**Problema**: Las sesiones expiran después de 24 horas sin renovación automática.

**Solución**: Implementar renovación automática de sesión o refresh tokens.

---

### 12. **Logging y Monitoreo**
**Problema**: No hay logging estructurado para depurar problemas en producción.

**Solución**: Agregar logging:
```python
import logging
logger = logging.getLogger(__name__)

def login_user(request):
    logger.info(f"Intento de login: {data.get('email')}")
    # ...
```

---

### 13. **Validación de Variables de Entorno**
**Problema**: Si faltan variables de entorno críticas (SENDGRID_API_KEY, etc.), el sistema puede fallar silenciosamente.

**Solución**: Validar al iniciar:
```python
# En settings.py
REQUIRED_ENV_VARS = [
    'SENDGRID_API_KEY',
    'SENDGRID_FROM_EMAIL',
    'SECRET_KEY',
]

for var in REQUIRED_ENV_VARS:
    if not config(var, default=None):
        raise ValueError(f"Variable de entorno requerida faltante: {var}")
```

---

### 14. **Documentación de API**
**Problema**: No hay documentación clara de los endpoints disponibles.

**Solución**: Crear documentación OpenAPI/Swagger o al menos un archivo README con todos los endpoints.

---

## 📝 CHECKLIST PRE-DESPLIEGUE

- [ ] Implementar endpoint `/verificar-sesion/`
- [ ] Implementar endpoint `/logout/`
- [ ] Corregir o eliminar métodos del frontend que llaman a endpoints inexistentes
- [ ] Implementar tokens temporales seguros (no usar ID de usuario)
- [ ] Agregar validaciones de backend para todos los campos
- [ ] Implementar decorador `@login_required_json` para endpoints protegidos
- [ ] Verificar que `SESSION_COOKIE_SECURE = True` en producción
- [ ] Verificar que `CORS_ALLOWED_ORIGINS` incluye la URL exacta del frontend en producción
- [ ] Agregar rate limiting a endpoints críticos
- [ ] Probar flujo completo: registro → verificación → login → logout
- [ ] Probar recuperación de contraseña (ambos métodos: OTP y preguntas secretas)
- [ ] Verificar que las cookies de sesión se envían correctamente entre dominios
- [ ] Probar en diferentes navegadores (Chrome, Firefox, Safari)
- [ ] Verificar que los emails de SendGrid se envían correctamente

---

## 🔧 CONFIGURACIÓN DE VARIABLES DE ENTORNO

### Backend (Render)
```
SECRET_KEY=tu-secret-key
DEBUG=False
ALLOWED_HOSTS=backendbina-1.onrender.com
DATABASE_URL=postgresql://...
FRONTEND_URL=https://frontbina.vercel.app
CORS_ALLOWED_ORIGINS=https://frontbina.vercel.app
SENDGRID_API_KEY=SG.xxx
SENDGRID_FROM_EMAIL=noreply@tudominio.com
SENDGRID_FROM_NAME=Tu App
RESEND_API_KEY=re_xxx
```

### Frontend (Vercel)
```
API_URL=https://backendbina-1.onrender.com/api/usuarios
```

---

## 🚨 PROBLEMAS CONOCIDOS

1. **Sesiones entre dominios**: Si el backend está en `render.com` y el frontend en `vercel.app`, las cookies de sesión pueden no funcionar correctamente. Considerar usar JWT tokens en lugar de sesiones.

2. **Firebase config**: Los valores de Firebase en `environment.ts` tienen placeholders (`auth-backend-tu-nombre`). Verificar que sean los valores reales.

3. **CORS con cookies**: Aunque está configurado, puede haber problemas si el navegador bloquea cookies de terceros.

---

## 💡 RECOMENDACIÓN FINAL

Para un despliegue más robusto, considerar migrar de sesiones Django a **JWT tokens**:
- ✅ Funciona mejor entre dominios diferentes
- ✅ No requiere cookies
- ✅ Más escalable
- ✅ Mejor para APIs REST

Pero esto requiere cambios significativos en el backend y frontend.



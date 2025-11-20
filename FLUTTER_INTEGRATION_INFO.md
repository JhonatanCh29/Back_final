# 📱 API Backend - Información para Flutter Integration

## 🔧 Configuración del Servidor

### URL Base
```
http://10.0.2.2:8080
```
**Importante:** 
- **Emulador Android:** Usa `http://10.0.2.2:8080` (mapea a `localhost` del host)
- **Dispositivo físico Android:** Usa `http://[TU_IP_LOCAL]:8080` (ej: `http://192.168.1.100:8080`)
- **iOS Simulator:** Usa `http://localhost:8080`
- **Desarrollo web:** Usa `http://localhost:8080`

### Puerto
- **Puerto:** 8080 (puerto estándar Spring Boot)
- **Context Path:** `/` (sin prefijo adicional)
- **Configuración:** El servidor está configurado para escuchar en todas las interfaces (0.0.0.0)

---

## 🗂️ Estructura de Entidades/DTOs

### 👤 Cliente
```json
{
  "idCliente": 1,
  "nombre": "Juan Pérez",
  "telefono": "987654321"
}
```

**Validaciones:**
- `nombre`: Obligatorio, 2-100 caracteres
- `telefono`: Obligatorio, 9-15 dígitos

---

### 🍽️ Plato
```json
{
  "idPlato": 1,
  "nombre": "Ceviche de Pescado",
  "descripcion": "Pescado fresco marinado en limón",
  "precio": 25.50
}
```

**Validaciones:**
- `nombre`: Obligatorio, 2-100 caracteres
- `descripcion`: Opcional, máximo 500 caracteres
- `precio`: Obligatorio, mayor a 0

---

### 📋 Pedido
```json
{
  "idPedido": 1,
  "numeroMesa": 5,
  "plato": {
    "idPlato": 1,
    "nombre": "Ceviche de Pescado",
    "descripcion": "Pescado fresco marinado en limón",
    "precio": 25.50
  },
  "cliente": {
    "idCliente": 1,
    "nombre": "Juan Pérez",
    "telefono": "987654321"
  }
}
```

**Validaciones:**
- `numeroMesa`: Obligatorio, mayor a 0
- `plato`: Obligatorio, debe existir
- `cliente`: Obligatorio, debe existir

---

## 🌐 Endpoints Disponibles

### Base URL: `http://10.0.2.2:8080`

---

## 👤 CLIENTES (`/api/cliente`)

### 📋 Listar todos los clientes
```
GET /api/cliente
```
**Response:** `200 OK`
```json
[
  {
    "idCliente": 1,
    "nombre": "Juan Pérez",
    "telefono": "987654321"
  }
]
```

### ➕ Crear cliente
```
POST /api/cliente
Content-Type: application/json
```
**Body:**
```json
{
  "nombre": "Juan Pérez",
  "telefono": "987654321"
}
```
**Response:** `201 CREATED`
```json
{
  "idCliente": 1,
  "nombre": "Juan Pérez",
  "telefono": "987654321"
}
```

### 🔍 Obtener cliente por ID
```
GET /api/cliente/{id}
```
**Response:** `200 OK` | `404 NOT FOUND`

### ✏️ Actualizar cliente
```
PUT /api/cliente/{id}
Content-Type: application/json
```
**Body:**
```json
{
  "nombre": "Juan Carlos Pérez",
  "telefono": "987654321"
}
```
**Response:** `200 OK` | `404 NOT FOUND`

### 🗑️ Eliminar cliente
```
DELETE /api/cliente/{id}
```
**Response:** `204 NO CONTENT` | `404 NOT FOUND`

---

## 🍽️ PLATOS (`/api/plato`)

### 📋 Listar todos los platos
```
GET /api/plato
```
**Response:** `200 OK`
```json
[
  {
    "idPlato": 1,
    "nombre": "Ceviche de Pescado",
    "descripcion": "Pescado fresco marinado en limón",
    "precio": 25.50
  }
]
```

### ➕ Crear plato
```
POST /api/plato
Content-Type: application/json
```
**Body:**
```json
{
  "nombre": "Ceviche de Pescado",
  "descripcion": "Pescado fresco marinado en limón",
  "precio": 25.50
}
```
**Response:** `201 CREATED`

### 🔍 Obtener plato por ID
```
GET /api/plato/{id}
```
**Response:** `200 OK` | `404 NOT FOUND`

### ✏️ Actualizar plato
```
PUT /api/plato/{id}
Content-Type: application/json
```
**Response:** `200 OK` | `404 NOT FOUND`

### 🗑️ Eliminar plato
```
DELETE /api/plato/{id}
```
**Response:** `204 NO CONTENT` | `404 NOT FOUND`

---

## 📋 PEDIDOS (`/api/pedido`)

### 📋 Listar todos los pedidos
```
GET /api/pedido
```
**Response:** `200 OK`
```json
[
  {
    "idPedido": 1,
    "numeroMesa": 5,
    "plato": {
      "idPlato": 1,
      "nombre": "Ceviche de Pescado",
      "descripcion": "Pescado fresco marinado en limón",
      "precio": 25.50
    },
    "cliente": {
      "idCliente": 1,
      "nombre": "Juan Pérez",
      "telefono": "987654321"
    }
  }
]
```

### ➕ Crear pedido
```
POST /api/pedido
Content-Type: application/json
```
**Body:**
```json
{
  "numeroMesa": 5,
  "plato": {
    "idPlato": 1
  },
  "cliente": {
    "idCliente": 1
  }
}
```
**Response:** `201 CREATED`

### 🔍 Obtener pedido por ID
```
GET /api/pedido/{id}
```
**Response:** `200 OK` | `404 NOT FOUND`

### ✏️ Actualizar pedido
```
PUT /api/pedido/{id}
Content-Type: application/json
```
**Response:** `200 OK` | `404 NOT FOUND`

### 🗑️ Eliminar pedido
```
DELETE /api/pedido/{id}
```
**Response:** `204 NO CONTENT` | `404 NOT FOUND`

---

## 🚨 Manejo de Errores

### Estructura de Error Estándar
```json
{
  "timestamp": "2025-11-20T10:30:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Error de validación en los campos",
  "path": "/api/cliente",
  "validationErrors": {
    "nombre": "El nombre es obligatorio",
    "telefono": "El teléfono debe contener entre 9 y 15 dígitos"
  }
}
```

### Códigos de Respuesta
- **200 OK** - Consultas exitosas
- **201 CREATED** - Creación exitosa
- **204 NO CONTENT** - Eliminación exitosa
- **400 BAD REQUEST** - Error de validación
- **404 NOT FOUND** - Recurso no encontrado
- **500 INTERNAL SERVER ERROR** - Error del servidor

---

## 🌍 Configuración CORS

### CORS Configurado Para:
- `http://localhost:5173/` (desarrollo web)
- Puedes agregar tu app Flutter si es necesario

### Headers Permitidos:
- Content-Type: application/json
- Métodos: GET, POST, PUT, DELETE, OPTIONS

---

## 📱 Configuración para Flutter

### Dependencias Recomendadas
```yaml
dependencies:
  http: ^1.1.0
  # o
  dio: ^5.3.2
```

### Configuración de Red (Android)
En `android/app/src/main/AndroidManifest.xml`:
```xml
<application
    android:usesCleartextTraffic="true">
```

### URL Base para Flutter
```dart
class ApiConfig {
  // Para emulador Android
  static const String baseUrl = 'http://10.0.2.2:8080';
  
  // Para dispositivo físico Android (cambia por tu IP)
  // static const String baseUrl = 'http://192.168.1.100:8080';
  
  // Para iOS Simulator
  // static const String baseUrl = 'http://localhost:8080';
}
```

**💡 Cómo obtener tu IP local:**
- Windows: `ipconfig` (busca IPv4 en tu red WiFi/Ethernet)
- macOS/Linux: `ifconfig` o `ip addr show`

---

## 🔧 Información Técnica Adicional

### Framework y Versiones
- **Spring Boot:** 3.5.7
- **Java:** 17
- **Database:** PostgreSQL
- **Hibernate:** 6.6.33.Final

### Características Implementadas
- ✅ Validaciones automáticas con Bean Validation
- ✅ Manejo global de excepciones
- ✅ CORS configurado
- ✅ ResponseEntity wrapper para todas las respuestas
- ✅ Relaciones JPA (OneToMany, ManyToOne)
- ✅ DTOs como entidades JPA (sin DTOs separados)

### Notas Importantes
1. **Sin Paginación**: Los endpoints devuelven todos los registros
2. **Sin Autenticación**: No hay JWT o OAuth implementado
3. **Datos Directos**: Las respuestas devuelven las entidades directamente envueltas en ResponseEntity
4. **Relaciones**: Los pedidos incluyen objetos completos de cliente y plato
# 📋 Guía de Pruebas - API Móviles Restaurante

## 🚀 Configuración Inicial

### 1. Importar en Postman
1. Abre Postman
2. Click en "Import" 
3. Selecciona el archivo `Postman_Collection_API_Moviles.json`
4. La colección aparecerá con todos los endpoints organizados

### 2. Variable de Entorno
La colección usa la variable `{{baseUrl}}` = `http://localhost:8080`

## 📝 Orden Recomendado de Pruebas

### Paso 1: Crear Datos Base
Ejecuta estos endpoints en orden:

#### 1.1 Crear Clientes
```json
POST {{baseUrl}}/api/cliente
{
  "nombre": "María García",
  "telefono": "987654321"
}
```

```json
POST {{baseUrl}}/api/cliente
{
  "nombre": "Carlos López",
  "telefono": "912345678"
}
```

#### 1.2 Crear Platos
```json
POST {{baseUrl}}/api/plato
{
  "nombre": "Ceviche de Pescado",
  "descripcion": "Pescado fresco marinado en limón con cebolla, culantro y ají",
  "precio": 25.50
}
```

```json
POST {{baseUrl}}/api/plato
{
  "nombre": "Lomo Saltado",
  "descripcion": "Carne de res salteada con cebolla, tomate y papas fritas",
  "precio": 32.00
}
```

```json
POST {{baseUrl}}/api/plato
{
  "nombre": "Ají de Gallina",
  "descripcion": "Pollo desmenuzado en salsa de ají amarillo con nueces",
  "precio": 28.50
}
```

### Paso 2: Verificar Datos Creados
- `GET {{baseUrl}}/api/cliente` - Ver todos los clientes
- `GET {{baseUrl}}/api/plato` - Ver todos los platos

### Paso 3: Crear Pedidos
```json
POST {{baseUrl}}/api/pedido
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

```json
POST {{baseUrl}}/api/pedido
{
  "numeroMesa": 3,
  "plato": {
    "idPlato": 2
  },
  "cliente": {
    "idCliente": 2
  }
}
```

## 🧪 Casos de Prueba Adicionales

### ✅ Casos Exitosos
- Crear cliente con nombre de 2-100 caracteres
- Crear plato con precio mayor a 0
- Crear pedido con mesa mayor a 0

### ❌ Casos de Error (Para Validaciones)

#### Cliente Inválido
```json
POST {{baseUrl}}/api/cliente
{
  "nombre": "A",
  "telefono": "123"
}
```
*Debería dar error: nombre muy corto, teléfono inválido*

#### Plato Inválido
```json
POST {{baseUrl}}/api/plato
{
  "nombre": "",
  "descripcion": "Descripción muy larga que excede los 500 caracteres permitidos...",
  "precio": -10.50
}
```
*Debería dar error: nombre vacío, precio negativo*

#### Pedido Inválido
```json
POST {{baseUrl}}/api/pedido
{
  "numeroMesa": 0,
  "plato": {
    "idPlato": 999
  },
  "cliente": {
    "idCliente": 999
  }
}
```
*Debería dar error: mesa inválida, cliente/plato no existe*

## 🔍 Endpoints por Operación

### 📊 Consultar (GET)
- `GET /api/cliente` - Listar todos los clientes
- `GET /api/cliente/{id}` - Cliente específico
- `GET /api/plato` - Listar todos los platos  
- `GET /api/plato/{id}` - Plato específico
- `GET /api/pedido` - Listar todos los pedidos
- `GET /api/pedido/{id}` - Pedido específico

### ➕ Crear (POST)
- `POST /api/cliente` - Crear cliente
- `POST /api/plato` - Crear plato
- `POST /api/pedido` - Crear pedido

### ✏️ Actualizar (PUT)
- `PUT /api/cliente/{id}` - Actualizar cliente
- `PUT /api/plato/{id}` - Actualizar plato
- `PUT /api/pedido/{id}` - Actualizar pedido

### 🗑️ Eliminar (DELETE)
- `DELETE /api/cliente/{id}` - Eliminar cliente
- `DELETE /api/plato/{id}` - Eliminar plato
- `DELETE /api/pedido/{id}` - Eliminar pedido

## 📋 Validaciones Implementadas

### Cliente
- ✅ Nombre: 2-100 caracteres, obligatorio
- ✅ Teléfono: 9-15 dígitos, obligatorio

### Plato
- ✅ Nombre: 2-100 caracteres, obligatorio
- ✅ Descripción: máximo 500 caracteres, opcional
- ✅ Precio: mayor a 0, obligatorio

### Pedido
- ✅ Número de mesa: mayor a 0, obligatorio
- ✅ Plato: debe existir, obligatorio
- ✅ Cliente: debe existir, obligatorio

## 🎯 Códigos de Respuesta Esperados

- **200 OK** - Consultas y actualizaciones exitosas
- **201 Created** - Creación exitosa
- **204 No Content** - Eliminación exitosa
- **400 Bad Request** - Error de validación
- **404 Not Found** - Recurso no encontrado
- **500 Internal Server Error** - Error del servidor
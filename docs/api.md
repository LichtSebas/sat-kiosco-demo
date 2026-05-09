# 📡 Documentación de la API

La API REST interna de "SAT Agente" está construida con Express.js y se encarga de gestionar la comunicación entre el Kiosco físico y la base de datos local (SQLite).

Todas las peticiones asumen el `Content-Type: application/json`.

---

## 1. Búsqueda de Deudas
Endpoint encargado de buscar el perfil del contribuyente y sus deudas pendientes basado en diferentes criterios.

- **URL**: `/api/search`
- **Método**: `POST`

### Cuerpo de la Petición (Request Body)
```json
{
  "type": "dni",   // Puede ser: "dni", "placa", o "papeleta"
  "value": "12345678"
}
```

### Respuesta Exitosa (200 OK)
```json
{
  "taxpayer": {
    "dni": "12345678",
    "full_name": "Juan Perez Garcia",
    "address": "Av. Abancay 123, Lima"
  },
  "debts": [
    {
      "id": 1,
      "dni": "12345678",
      "type": "Arbitrios 2024",
      "amount": 150.50,
      "interest": 5.00,
      "status": "PENDING",
      "date": "2024-05-01"
    }
  ]
}
```

### Respuesta de Error (404 Not Found)
```json
{
  "error": "No se encontraron registros para tu búsqueda"
}
```

---

## 2. Procesar Pago
Marca una serie de deudas específicas como pagadas (PAID) mediante una transacción segura en la base de datos.

- **URL**: `/api/pay`
- **Método**: `POST`

### Cuerpo de la Petición (Request Body)
```json
{
  "debtIds": [1, 2] // Array numérico con los IDs de las deudas a pagar
}
```

### Respuesta Exitosa (200 OK)
```json
{
  "success": true,
  "message": "Pago procesado exitosamente"
}
```

---

## 3. Restaurar Base de Datos (Debug/Reset)
Endpoint utilitario utilizado exclusivamente para reiniciar todas las deudas al estado pendiente (`PENDING`). Útil para reiniciar las demostraciones y pruebas de usuario.

- **URL**: `/api/reset`
- **Método**: `POST`

### Respuesta Exitosa (200 OK)
```json
{
  "success": true
}
```

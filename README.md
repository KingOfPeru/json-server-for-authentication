# Servidor API Simulacion

## Inicio

### 1. Instalar Docker
Descarga e instala [Docker Desktop](https://www.docker.com/get-started)

### 2. Iniciar la API
- Dentro de la primera carpeta docker ejecutar el siguiente comando

```bash
docker compose up -d
```

### 3. Verificar que funciona
Abre en el navegador: http://localhost:3000/users

## Integración con Flutter

### Emulador Android
```dart
const String baseUrl = "http://10.0.2.2:3000";
```

### Dispositivo Android Físico
```dart
const String baseUrl = "http://IP_DE_TU_COMPUTADORA:3000";
```

### Simulador iOS / Web
```dart
const String baseUrl = "http://localhost:3000";
```

## Endpoints Disponibles

```
GET  /users          - Obtener todos los usuarios
GET  /users/1        - Obtener usuario específico  
POST /users          - Crear nuevo usuario
GET  /profile        - Obtener perfil de usuario
GET  /auth/login     - Obtener datos de autenticación
```

## Detener la API
```bash
docker compose down
```

## Usuarios de Prueba
- **Email**: `john@example.com` **Contraseña**: `password123`
- **Email**: `test@example.com` **Contraseña**: `password123`
- **Email**: `alberto@gmail.com` **Contraseña**: `alberto`

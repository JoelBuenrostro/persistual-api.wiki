📖 Home (Inicio)

# Persistual API

¡Bienvenido a la Wiki de Persistual API!

Esta API open-source en Node.js/TypeScript te permite:
- 🔐 Gestionar usuarios con JWT (registro, login, refresh).
- 📊 Crear, listar, actualizar y eliminar hábitos.
- ✅ Marcar hábitos diariamente y consultar rachas.
- ⚙️ Contar con tests, lint, CI/CD y docs Swagger.

📚 Navegación
- Instalación y Puesta en marcha
- Autenticación
- Endpoints de Hábitos
- Tests y CI-CD
- Cómo Contribuir

---

⚙️ Instalación y Puesta en marcha

1. Clona el repositorio  
   git clone https://github.com/JoelBuenrostro/persistual-api.git  
   cd persistual-api

2. Instala dependencias  
   npm install

3. Variables de entorno  
   Duplica .env.example → .env  
   Rellena:
   JWT_SECRET=tu_secreto_jwt  
   REFRESH_TOKEN_SECRET=tu_secreto_refresh  
   ACCESS_TOKEN_TTL=15m  
   REFRESH_TOKEN_TTL=7d

4. Arranca en modo desarrollo  
   npm run dev  
   Se levanta en http://localhost:3000.

5. Comandos útiles  
   npm run lint   # chequea estilo  
   npm run format # aplica prettier  
   npm run test   # ejecuta Jest con coverage  

---

🔐 Autenticación

Persistual usa JWT para proteger los endpoints.

Endpoints:
- POST /api/auth/register  
- POST /api/auth/login  
- POST /api/auth/refresh  

Flujo:
1. Registro → devuelve id + email.  
2. Login → recibe accessToken (15m) y refreshToken (7d).  
3. Para /api/habits, incluye header Authorization: Bearer <accessToken>.  
4. Refresh cuando expire el access:
   { "refreshToken": "<refreshToken>" } → nuevo accessToken.

Errores comunes:
- 400 → validación (email/contraseña)  
- 401 → credenciales inválidas o token expirado  

---

📝 Endpoints de Hábitos

Todos requieren JWT en header.

Método   | Ruta                         | Descripción
-------- | ---------------------------- | -------------------------------------
POST     | /api/habits                  | Crea un hábito
GET      | /api/habits                  | Lista hábitos del usuario
PUT      | /api/habits/:habitId         | Actualiza nombre/descr.
DELETE   | /api/habits/:habitId         | Elimina hábito
POST     | /api/habits/:habitId/check   | Marca hábito hoy y devuelve racha
GET      | /api/habits/:habitId/streak  | Consulta racha actual

Ejemplo: Crear hábito  
POST /api/habits  
Authorization: Bearer <token>  
Content-Type: application/json  

{
  "name": "leer diario",
  "description": "30 min al día"
}

Respuesta 201:
{
  "id": "uuid",
  "userId": "uuid_usuario",
  "name": "leer diario",
  "description": "30 min al día",
  "createdAt": "2025-06-XXT…Z"
}

---

✅ Tests y CI-CD

- Jest cubre unidad e integración (npm run test).  
- ESLint + Prettier (npm run lint, npm run format).  
- GitHub Actions corre lint y tests en cada PR.  
- Codecov publica cobertura automáticamente (añadir token en Secrets).

Asegúrate de que antes de cada PR todo pase en local y en CI.

---

🤝 Cómo Contribuir

1. Lee el Código de Conducta (CODE_OF_CONDUCT.md).  
2. Revisa la guía en CONTRIBUTING.md.  
3. Usa las plantillas de Issues y Pull Requests en .github/.  
4. Crea un branch feature/... o fix/....  
5. Escribe tests y cumple lint antes de tu PR.  
6. En tu PR referencia el Issue (ej. “Closes #C07”) y usa Conventional Commits.

¡Gracias por tu apoyo!

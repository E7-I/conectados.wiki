Documentación del servidor de la plataforma conectados

* **Estructura del proyecto**
* **Configuración General**
* **Modelos (MongoDB)**
* **Controladores**
* **Rutas**
* **Moddlewares**
* **Helpers**
* **Punto de entrada**
* **Configuración del paquete**

---
## 📂 Estructura del proyecto

```
server/
├─ controllers/
│  ├─ appointments.js
│  ├─ request.js
│  ├─ review.js
│  ├─ services.js
│  └─ user.js
├─ helpers/
│  ├─ jwt.js
│  └─ validate.js
├─ middlewares/
│  └─ auth.js
├─ models/
│  ├─ appoinment.js
│  ├─ auditlog.js
│  ├─ message.js
│  ├─ notification.js
│  ├─ request.js
│  ├─ review.js
│  ├─ service.js
│  └─ user.js
├─ routes/
│  ├─ appointments.js
│  ├─ requests.js
│  ├─ review.js
│  ├─ services.js
│  ├─ test.js
│  └─ user.js
├─ server.js
└─ package.json
```

---
## 🔧 Configuración General

- **Express** como framework HTTP.
- **Mongoose** para interacción con MongoDB.
- **jwt-simple** + **moment** para manejo de JWT.
- **dotenv** para configuración de variables de entorno.
- **cors** para CORS.
- **scripts**:  
  - `npm run dev`: desarrollo con recarga automática.  
  - `npm test`: modo test (incluye ruta `/api/test/reset`).

---

## 📄 Modelos

### models/user.js

```js
const userSchema = new Schema({
  id:             { type: Number, required: true, unique: true, immutable: true },
  username:       { type: String, required: true, unique: true },
  name:           { type: String, required: true },
  email:          { type: String, required: true, unique: true },
  password:       { type: String, required: true },
  role:           { type: String, enum: ['client','professional','administrator'], default: 'client' },
  profile:        { type: ProfileSchema, default: {} },
  location:       { type: LocationSchema, default: { address:'', lat:0, lng:0 } },
  createdAt:      { type: Date, default: Date.now },
  updatedAt:      { type: Date, default: Date.now },
  professionalData:{
    services:     [{ type: Schema.Types.ObjectId, ref: 'Service' }],
    availability: [{ type: availabilitySchema }],
    reviews:      [{ type: Schema.Types.ObjectId, ref: 'Review' }],
    averageRating:{ type: Number, default: 0 },
    certifications:[{ type: certificationSchema }]
  }
})
```

• **Subesquemas**:  
  - `ProfileSchema`: datos de perfil (bio, foto, contactos).  
  - `LocationSchema`: dirección, lat/lng.  
  - `availabilitySchema`: día y franjas horarias.  
  - `certificationSchema`: nombre, descripción, URL.

### models/service.js

```js
const serviceSchema = new Schema({
  professionalid:{ type: Number, ref: 'User', required: true },
  title:         { type: String, required: true },
  description:   { type: String, required: true },
  images:        [String],
  video:         String,
  categories:    { type: [String], enum: ['Belleza','Construcción','Gasfitería','Jardinería','Electricidad',…] },
  price:         { min: Number, max: Number },
  averageRating: { type: Number, default: 0 },
  timesDone:     { type: Number, default: 0 },
  createdAt:     { type: Date, default: Date.now },
  updatedAt:     { type: Date, default: Date.now }
})
```

### models/request.js

```js
const requestSchema = new Schema({
  clientId:         { type: Schema.Types.ObjectId, ref: 'User', required: true },
  professionalId:   { type: Number, ref: 'User', required: true },
  serviceId:        { type: Schema.Types.ObjectId, ref: 'Service', required: true },
  details:          { type: detailsSchema, required: true },
  status:           { type: String, enum:['pendiente','aceptado','rechazado','completado','cancelado'], default:'pendiente' },
  responseMessage:  String,
  createdAt:        { type: Date, default: Date.now }
})
```

• **Subesquemas**:  
  - `detailsSchema`: fecha, hora, descripción, `locationSchema` (lat/lng).

### models/appoinment.js

```js
const appointmentSchema = new Schema({
  clientId:       { type: Schema.Types.ObjectId, ref: 'User', required: true },
  professionalId: { type: Number, ref: 'User', required: true },
  requestId:      { type: Schema.Types.ObjectId, ref: 'Request', required: true },
  serviceId:      { type: Schema.Types.ObjectId, ref: 'Service', required: true },
  dateTime: {
    start:        { type: Date, required: true },
    end:          { type: Date, required: true }
  },
  status:         { type: String, enum:['agendado','concretado','re-agendando','cancelado','finalizado'], default:'agendado' },
  history: [{
    dateTimeChange:{ type: Date, required: true },
    reason:       { type: String, required: true }
  }],
  createdAt:      { type: Date, default: Date.now },
  updatedAt:      { type: Date, default: Date.now }
})
```

### models/review.js

```js
const reviewSchema = new Schema({
  serviceId:     { type: Schema.Types.ObjectId, ref: 'Service', required: true },
  appointmentId: { type: Schema.Types.ObjectId, ref: 'Appointment', required: true },
  professionalId:{ type: Number, ref: 'User', required: true },
  reviewerId:    { type: Schema.Types.ObjectId, ref: 'User', required: true },
  stars:         { type: Number, min:1, max:5, required: true },
  comment:       { type: String, maxlength:500 },
  response:      { type: String, maxlength:500 },
  createdAt:     { type: Date, default: Date.now }
})
```

### Modelos adicionales

- **auditlog.js**, **message.js**, **notification.js**: esquemas definidos como _To-Do_ (sin campos activos).

### Diagrama ER

```mermaid
erDiagram
  USER ||--o{ SERVICE        : "ofrece"
  USER ||--o{ REQUEST        : "solicita"      
  USER ||--o{ REQUEST        : "recibe solicitud" 
  USER ||--o{ REVIEW         : "realiza"         
  SERVICE ||--o{ REQUEST      : "tiene solicitudes"
  SERVICE ||--o{ APPOINTMENT  : "tiene citas"
  SERVICE ||--o{ REVIEW       : "tiene reseñas"
  REQUEST ||--o{ APPOINTMENT  : "genera"
  APPOINTMENT ||--o{ REVIEW   : "puede tener"
```
## 🎮 Controladores

### controllers/user.js

Maneja registro, login y gestión de usuarios:

| Función         | Ruta asociada | Descripción                                    |
|-----------------|---------------|------------------------------------------------|
| `register`      | POST `/register` | Valida datos, hash de contraseña y crea usuario. |
| `login`         | POST `/login`    | Verifica credenciales y retorna token JWT.      |
| `getUserById`   | GET `/id/:id`    | Obtiene un usuario por su RUT.                  |
| `getMe`         | GET `/me`        | Retorna datos del usuario autenticado.          |
| `getAllUsers`   | GET `/`          | Lista usuarios (sin password).                  |
| `searchUsers`   | GET `/search`    | Búsqueda con paginación y filtros.              |
| `updateUser`    | PUT `/update/:id`| Actualiza campos de usuario; re-hash si es password.|

### controllers/services.js

CRUD y lógica de servicios:

| Función                | Ruta asociada                           | Descripción                                                       |
|------------------------|-----------------------------------------|-------------------------------------------------------------------|
| `newService`           | POST `/createService`                   | Crea un nuevo servicio.                                           |
| `getServiceId`         | GET `/getService/:id`                   | Obtiene servicio por `_id`.                                       |
| `getServiceProfessionalId`| GET `/getServicesProfessionalId/:professionalid` | Lista servicios de un profesional. |
| `getAllServices`       | GET `/getAllServices`                   | Lista todos los servicios.                                        |
| `updateService`        | PUT `/updateService/:id`                | Actualiza un servicio existente.                                  |
| `addRating`            | PUT `/addRating/:id`                    | Calcula y actualiza calificación promedio.                        |
| `getFilteredServices`  | GET `/getFilteredServices`              | Filtra por precio, categoría, rating y búsqueda textual.          |

### controllers/request.js

Gestión de solicitudes de servicio:

| Función                       | Ruta asociada                               | Descripción                             |
|-------------------------------|---------------------------------------------|-----------------------------------------|
| `newRequest`                  | POST `/createRequest`                       | Crea una nueva solicitud.               |
| `getRequestByProfessionalId`  | GET `/getRequestByProfessionalId/:professionalId` | Listado por profesional.   |
| `getRequestByClientId`        | GET `/getRequestByClientId/:clientId`       | Listado por cliente.                    |
| `changeStatus`                | PUT `/changeStatus`                         | Actualiza estado de la solicitud.       |

### controllers/appointments.js

Gestión de citas agendadas:

| Función                             | Ruta asociada                                     | Descripción                                |
|-------------------------------------|---------------------------------------------------|--------------------------------------------|
| `newAppointment`                    | POST `/createAppointment`                         | Crea una nueva cita.                       |
| `getAppointmentByProfessionalId`    | GET `/getAppointmentByProfessionalId/:professionalId` | Citas de un profesional.         |
| `getAppointmentByServicelId`        | GET `/getAppointmentByServicelId/:serviceId`      | Citas de un servicio.                      |
| `getAppointmentByClientId`          | GET `/getAppointmentByClientId/:clientId`         | Citas de un cliente.                       |
| `getAppointmentByRequestId`         | GET `/getAppointmentByRequestId/:requestId`       | Citas generadas por una solicitud.         |
| `changeStatus`                      | PUT `/changeStatus`                               | Actualiza el estado de una cita.           |

### controllers/review.js

CRUD de reseñas:

| Función                         | Ruta asociada                                           | Descripción                         |
|---------------------------------|---------------------------------------------------------|-------------------------------------|
| `createReview`                  | POST `/createReview`                                    | Crea una reseña.                    |
| `getReviewById`                 | GET `/getReview/:id`                                    | Obtiene una reseña por ID.          |
| `updateReview`                  | PUT `/updateReview/:id`                                 | Actualiza estrellas/comentario.     |
| `deleteReview`                  | DELETE `/deleteReview/:id`                              | Elimina una reseña.                 |
| `getReviewsByProfessionalId`    | GET `/getReviewsByProfessionalId/:professionalId`       | Listado por profesional.            |
| `getReviewsByServiceId`         | GET `/getReviewsByServiceId/:serviceId`                 | Listado por servicio.               |
| `getReviewByReviewerId`         | GET `/getReviewsByReviewerId/:reviewerId`               | Listado por revisor.                |

---
## 🚦 Rutas

### routes/user.js

```js
router.post('/register', userController.register)
router.post('/login',    userController.login)
router.get('/id/:id',    userController.getUserById)
router.get('/search',    userController.searchUsers)
router.get('/',          userController.getAllUsers)
router.put('/update/:id',userController.updateUser)
router.get('/me', auth,  userController.getMe)
```

### routes/services.js

```js
router.post('/createService',               serviceController.newService)
router.get('/getService/:id',               serviceController.getServiceId)
router.get('/getServicesProfessionalId/:professionalid', serviceController.getServiceProfessionalId)
router.get('/getAllServices',               serviceController.getAllServices)
router.put('/updateService/:id',            serviceController.updateService)
router.put('/addRating/:id',                serviceController.addRating)
router.get('/getFilteredServices',          serviceController.getFilteredServices)
```

### routes/requests.js

```js
router.post('/createRequest',             requestController.newRequest)
router.get('/getRequestByProfessionalId/:professionalId', requestController.getRequestByProfessionalId)
router.get('/getRequestByClientId/:clientId',           requestController.getRequestByClientId)
router.put('/changeStatus',               requestController.changeStatus)
```

### routes/appointments.js

```js
router.post('/createAppointment',                  appointmentController.newAppointment)
router.get('/getAppointmentByProfessionalId/:professionalId', appointmentController.getAppointmentByProfessionalId)
router.get('/getAppointmentByServicelId/:serviceId',        appointmentController.getAppointmentByServicelId)
router.get('/getAppointmentByClientId/:clientId',           appointmentController.getAppointmentByClientId)
router.get('/getAppointmentByRequestId/:requestId',         appointmentController.getAppointmentByRequestId)
router.put('/changeStatus',                          appointmentController.changeStatus)
```

### routes/review.js

```js
router.post('/createReview',                 reviewController.createReview)
router.get('/getReview/:id',                 reviewController.getReviewById)
router.put('/updateReview/:id',              reviewController.updateReview)
router.delete('/deleteReview/:id',           reviewController.deleteReview)
router.get('/getReviewsByProfessionalId/:professionalId', reviewController.getReviewsByProfessionalId)
router.get('/getReviewsByServiceId/:serviceId',           reviewController.getReviewsByServiceId)
router.get('/getReviewsByReviewerId/:reviewerId',         reviewController.getReviewByReviewerId)
```

### routes/test.js

```js
router.post('/reset', async (req, res) => {
  // Solo en NODE_ENV=test
  await User.deleteMany({})
  res.json({ message: 'Database reset' })
})
```

---

## 🔐 Middlewares

### middlewares/auth.js

Verifica JWT en `Authorization: Bearer <token>`:

1. Extrae token.
2. Decodifica con `helpers/jwt.decodeToken`.
3. Comprueba expiración (`payload.exp` vs `moment().unix()`).
4. Adjunta `req.user = payload` y llama a `next()`.
5. Responde `403/401/404` según fallo.

---

## 🛠️ Helpers

### helpers/jwt.js

- `createToken(user)`: genera JWT con payload `{id,username,name,email,role,profile,location,iat,exp}`.
- `decodeToken(token)`: decodifica y lanza error si inválido.
- `verifyToken(token)`: retorna `{valid:boolean,decoded/message:string}`.
- `secret`: clave secreta desde `process.env.JWT_SECRET`.

### helpers/validate.js

Funciones de validación de datos:

- `validateEmail(email)`: comprueba longitud y regex.  
- `isValidUrl(string)`: intenta `new URL(string)`.  
- `registerValidation`, `loginValidation`, `getUserByIdValidation`, `updateUserValidation`: validación de formularios de usuario (RUT, email, contraseña, formatos).

---

## Punto de entrada

### server.js

```js
import express from 'express'
import mongoose from 'mongoose'
import cors from 'cors'
import dotenv from 'dotenv'

import userRoutes        from './routes/user.js'
import serviceRoutes     from './routes/services.js'
import reviewRoutes      from './routes/review.js'
import appointmentRoutes from './routes/appointments.js'
import requestRoutes     from './routes/requests.js'
import testRoutes        from './routes/test.js'

dotenv.config({ path: process.env.NODE_ENV==='test'?'.env.test':'.env' })

mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('MongoDB connected'))
  .catch(err => console.error('MongoDB connection error:', err))

const app = express()
app.use(cors({ origin:'http://localhost:5173', credentials:true }))
app.use(express.json(), express.urlencoded({ extended:true }))

if (process.env.NODE_ENV==='test') {
  app.use('/api/test', testRoutes)
}

app.use('/api/users',        userRoutes)
app.use('/api/services',     serviceRoutes)
app.use('/api/reviews',      reviewRoutes)
app.use('/api/appointments', appointmentRoutes)
app.use('/api/requests',     requestRoutes)

app.listen(process.env.PORT||5000, () => {
  console.log(`Server running on http://localhost:${process.env.PORT||5000}`)
})
```

---

## ⚙️ Configuración del paquete

### package.json

```json
{
  "name": "conectados-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "node --watch server.js",
    "test": "cross-env NODE_ENV=test node --watch server.js"
  },
  "dependencies": {
    "bcrypt": "^5.1.1",
    "cors": "^2.8.5",
    "dotenv": "^16.5.0",
    "express": "^5.1.0",
    "jwt-simple": "^0.5.6",
    "moment": "^2.30.1",
    "mongoose": "^8.14.1"
  },
  "devDependencies": {
    "cross-env": "^7.0.3"
  }
}
```
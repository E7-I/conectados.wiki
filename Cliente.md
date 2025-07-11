**Documentación** del cliente de la plataforma conectados

- **Estructura del proyecto**  
- **Assets**  
- **Contexto de Autenticación**  
- **Componentes React**  
- **Páginas**  
- **Entradas y Configuración General**  
- **Archivos de Configuración**

## 📂 Estructura del proyecto

```
client/
├─ public/
├─ src/
│  ├─ assets/
│  │  └─ cover.webp
│  ├─ components/
│  │  ├─ Navbar.tsx
│  │  └─ ServiceCard.tsx
│  ├─ contexts/
│  │  └─ AuthContext.tsx
│  ├─ pages/
│  │  ├─ Home.tsx
│  │  ├─ Servicios.tsx
│  │  ├─ ServiceDetails.tsx
│  │  ├─ Login.tsx
│  │  ├─ Register.tsx
│  │  ├─ NotFound.tsx
│  │  ├─ Appointments.tsx
│  │  ├─ Prestador.tsx
│  │  ├─ UserDashboard.tsx
│  │  ├─ UserReviews.tsx
│  │  └─ UserSettings.tsx
│  ├─ App.tsx
│  ├─ main.tsx
│  ├─ vite-env.d.ts
│  └─ index.css
├─ index.html
├─ package.json
├─ vite.config.ts
├─ tsconfig.app.json
├─ tsconfig.json
├─ tsconfig.node.json
├─ prettier.config.cjs
└─ eslint.config.js
```

### Diagrama de Componentes

```mermaid
graph LR
  App["App.tsx"]
  Auth["AuthProvider"]
  Router["BrowserRouter"]
  Navbar["Navbar"]
  Routes["Routes"]
  Home["Home"]
  Servicios["Servicios"]
  Detalle["ServiceDetails"]
  Login["Login"]
  Register["Register"]
  Citas["Appointments"]
  Prestador["Prestador"]
  Settings["UserSettings"]
  Dashboard["UserDashboard"]
  Reviews["UserReviews"]
  NotFound["NotFound"]

  App --> Auth
  Auth --> Router
  Router --> Navbar
  Router --> Routes
  Routes --> Home
  Routes --> Servicios
  Routes --> Detalle
  Routes --> Login
  Routes --> Register
  Routes --> Citas
  Routes --> Prestador
  Routes --> Settings
  Routes --> Dashboard
  Routes --> Reviews
  Routes --> NotFound
```

---
## 📸 Assets

| Archivo                | Descripción                                 |
|------------------------|---------------------------------------------|
| `src/assets/cover.webp`| Imagen de portada/hero de la home page.     |

Esta imagen se utiliza como fondo con utilidades de Tailwind para **bg-cover** y **bg-center**.

---

## 🔐 Contexto de Autenticación

**`src/contexts/AuthContext.tsx`**  
Provee el estado global de autenticación, almacenamiento en *localStorage* y funciones de login/logout.

```tsx
import React, { createContext, useContext, useState, useEffect } from 'react'

interface User {
  _id: string
  role: 'professional' | 'client'
  nombre: string
}
interface AuthContextType {
  user: User | null
  isLoggedIn: boolean
  login: (userData: User) => void
  logout: () => void
}

const AuthContext = createContext<AuthContextType | undefined>(undefined)

export const useAuth = () => {
  const context = useContext(AuthContext)
  if (!context) throw new Error('useAuth must be used within AuthProvider')
  return context
}

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null)

  useEffect(() => {
    const storedUser = localStorage.getItem('user')
    const storedToken = localStorage.getItem('authToken')
    if (storedUser && storedToken) setUser(JSON.parse(storedUser))
  }, [])

  const login = (userData: User) => {
    setUser(userData)
    localStorage.setItem('user', JSON.stringify(userData))
  }
  const logout = () => {
    setUser(null)
    localStorage.removeItem('user')
    localStorage.removeItem('authToken')
  }

  return (
    <AuthContext.Provider value={{ user, isLoggedIn: !!user, login, logout }}>
      {children}
    </AuthContext.Provider>
  )
}
```

---
## 🧩 Componentes React

### 1. Navbar.tsx

Barra de navegación responsiva que muestra diferentes enlaces según el estado de autenticación.

```tsx
import { Link } from 'react-router-dom'
import { useAuth } from '../contexts/AuthContext'

const Navbar = () => {
  const { user, isLoggedIn, logout } = useAuth()
  // Estado para menú mobile...
  return (
    <nav>…{/* Links: Home, Servicios, Mis citas, Registro/Login o Perfil/Logout */}…</nav>
  )
}
export default Navbar
```
Muestra **Mis citas**, **Configuración**, **Mis reseñas**, saluda al usuario y un botón de **Cerrar Sesión** cuando está autenticado

---
### 2. ServiceCard.tsx

Tarjeta que representa un servicio en listados. Contiene imagen, título, categorías, precio y rating ⭐.

```tsx
interface ServiceCardProps {
  _id: string
  title: string
  description: string
  images: string[]
  categories: string[]
  price: { min: number; max: number }
  averageRating: number
}

const ServiceCard: React.FC<ServiceCardProps> = ({ _id, title, images, categories, price, averageRating }) => {
  const handleClick = () => navigate(`/service/${_id}`)
  // renderStars()
  return (
    <div onClick={handleClick} className="…">
      <img src={images[0]} alt={title} />
      <h3>{title}</h3>
      <p>{renderPrice(price.min, price.max)}</p>
      <div>{renderStars(averageRating)}</div>
      {/* categorías… */}
    </div>
  )
}
export default ServiceCard
```


---

## 📄 Páginas (Pages)

### Home.tsx

Landing page con hero, explicación del flujo y CTA a **/servicios**.

```tsx
const Home = () => {
  const { isLoggedIn } = useAuth()
  return (
    <section className="pattern-bg bg-cover bg-center …">
      {/* Hero: Bienvenido a Conectados */}
      {/* ¿Cómo Funciona? */}
      {/* Categorías destacadas */}
    </section>
  )
}
export default Home
```


---

### Servicios.tsx

Listado de servicios con filtros (precio, categoría, rating, búsqueda).  
- **useEffect** inicial para cargar todos  
- **useCallback** `fetchServicesWithFilters()` para filtrar  
- Manejo de estados `isLoading` y `isFiltering`

```tsx
useEffect(() => { fetchServicesWithFilters({}, true) }, [])
const handleFilterSubmit = (e) => {
  e.preventDefault()
  fetchServicesWithFilters({ minPrice, maxPrice, category, minRating, searchTerm }, false)
}
```


---

### ServiceDetails.tsx

Detalle de un servicio, incluye:
1. **Fetch** de datos del servicio  
2. **Fetch** de citas existentes para generar la **Agenda Semanal**  
3. **Fetch** de reseñas  
4. Formulario para agendar nueva cita  

```mermaid
sequenceDiagram
  participant U as Usuario
  participant C as Componente
  participant API as Backend/API
  U->>C: Montaje del componente
  C->>API: GET /api/services/getService/:id
  API-->>C: Datos del servicio
  C->>API: GET /api/appointments/getAppointmentByServiceId/:id
  API-->>C: Lista citas
  C->>API: GET /api/reviews/getReviewsByServiceId/:id
  API-->>C: Lista reseñas
  C-->U: Renderiza detalles, agenda y reseñas
```



---

### Login.tsx

Formulario de inicio de sesión.  
- Envío a `POST /api/users/login`  
- Guarda `authToken` + llama `login()` de context  

```tsx
const handleSubmit = async (e) => {
  e.preventDefault()
  const response = await axios.post('…/api/users/login', { username, password }, { withCredentials: true })
  if (response.status === 200) {
    localStorage.setItem('authToken', response.data.user.token)
    login({ _id: …, role: …, nombre: … })
    toast.success('Inicio de sesión exitoso')
    setTimeout(() => window.location.href = '/'), 1000
  }
}
```


---

### Register.tsx

Registro de usuario con validación de RUT chileno, comparación de contraseñas y `POST /api/users/register`.  


---

### NotFound.tsx

Página 404 amigable con icono y enlace a inicio.  


---

### Appointments.tsx

Gestión de citas (cliente o profesional) en forma de tabla o cards.  
- Filtros por estado  
- datos de backend
- Permite cambiar estado: pendiente, aceptado, rechazado, completado, cancelado  


---

### Prestador.tsx

Panel del profesional para:
- **Ver solicitudes** de citas  
- **Aceptar/rechazar/completar**  
- **Agregar nuevos servicios** con título, descripción, imágenes, categorías y rango de precios  


---

### UserDashboard.tsx

Panel de administración de usuarios:
- Listado de usuarios  
- Cambiar roles y banear/desbanear  


---

### UserReviews.tsx

Página donde el cliente revisa sus citas completadas y deja reseñas.  


---

### UserSettings.tsx

Ajustes de perfil (datos básicos, ubicación, perfil profesional) con validaciones y RUT `/api/users/update/:id`.  


---

## 🔧 Entradas y Configuración General

### App.tsx

Envoltorio de rutas, contexto y contenedor de notificaciones.

```tsx
function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Navbar />
        <main>
          <Routes>…</Routes>
        </main>
        <ToastContainer … />
      </BrowserRouter>
    </AuthProvider>
  )
}
export default App
```


### main.tsx

Punto de entrada: monta `<App />` en el DOM.

```ts
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.tsx'
createRoot(document.getElementById('root')!).render(<StrictMode><App/></StrictMode>)
```


### vite-env.d.ts

Tipado para Vite.

```ts
/// <reference types="vite/client" />
```

---

## ⚙️ Archivos de Configuración

| Archivo                | Descripción                                        |
|------------------------|----------------------------------------------------|
| `index.html`           | Template HTML principal (`<div id="root">`).      |
| `package.json`         | Dependencias, scripts (`dev`, `build`, `lint`, `preview`).  |
| `vite.config.ts`       | Plugins: React SWC, Tailwindcss.                   |
| `tsconfig.app.json`    | TS para app (JSX, módulos ES6, strict).            |
| `tsconfig.json`        | Config base (strict, lib DOM+ES2016).              |
| `tsconfig.node.json`   | TS para entorno node (vite.config.ts).             |
| `prettier.config.cjs`  | Reglas de formateo (semi, singleQuote, width 80).   |
| `eslint.config.js`     | Linter: JS+TS, plugins React Hooks, React Refresh. fileciteturn1file? |

---

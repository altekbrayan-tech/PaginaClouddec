# Clouddec - Web Corporativa y Área de Clientes

## 1. Concept & Vision

**Clouddec** es una empresa de desarrollo de software y soluciones IT. La web transmite **confianza, innovación y profesionalismo**. Un diseño limpio con toques modernos que comunica solidez técnica sin ser frío. La experiencia debe hacer sentir al visitante que está tratando con expertos confiables.

---

## 2. Design Language

### Aesthetic Direction
Corporativo moderno con acentos tecnológicos. Inspirado en webs de SaaS enterprise pero más cálido y accesible.

### Color Palette
```
--primary:        #1E40AF   (Azul corporativo profundo)
--primary-light:  #3B82F6   (Azul brillante para CTAs)
--secondary:      #0F172A   (Azul oscuro/Navy)
--accent:         #06B6D4   (Cyan para highlights)
--background:     #F8FAFC   (Gris muy claro)
--surface:        #FFFFFF   (Blanco para cards)
--text-primary:   #1E293B   (Texto principal)
--text-secondary: #64748B   (Texto secundario)
--success:        #10B981   (Verde éxito)
--warning:        #F59E0B   (Amarillo warning)
--error:          #EF4444   (Rojo error)
```

### Typography
- **Headings**: Inter (700, 600) - sans-serif fallback
- **Body**: Inter (400, 500) - sans-serif fallback
- **Monospace**: JetBrains Mono (para código técnico)

### Spatial System
- Base unit: 4px
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128px
- Container max-width: 1280px
- Section padding: 96px vertical (desktop), 64px (mobile)

### Motion Philosophy
- Transiciones suaves: 200-300ms ease-out
- Hover states: scale(1.02) + shadow elevation
- Scroll animations: fade-in + slide-up, staggered 50ms
- Page transitions: opacity fade 200ms

---

## 3. Layout & Structure

### Páginas Públicas

#### Home
- **Hero**: Título impactante + subtítulo + CTA principal + imagen/ilustración
- **Servicios**: Grid de 4 servicios principales con iconos
- **Por qué Clouddec**: 3 columnas con diferenciadores
- **Estadísticas**: Números impactantes (proyectos, clientes, etc.)
- **CTA Final**: Llamada a acción para contactar

#### Nosotros
- Historia y misión de la empresa
- Equipo (cards con foto, nombre, rol)
- Valores corporativos
- Certificaciones/asociaciones

#### Servicios
- Desarrollo de Software (web, móvil, escritorio)
- Soluciones IT (infraestructura, cloud, seguridad)
- Soporte Técnico (help desk, mantenimiento)
- Administración de sistemas

#### Portafolio
- Grid de proyectos con imagen, título, descripción
- Filtros por categoría
- Modal o página de detalle del proyecto

#### Blog
- Lista de artículos con imagen, título, fecha, excerpt
- Sidebar con categorías populares
- Página individual del artículo

#### Contacto
- Formulario de contacto (nombre, email, empresa, mensaje)
- Información de contacto (dirección, teléfono, email)
- Mapa o embed de ubicación

### Área de Clientes (Autenticada)

#### Login/Register
- Formulario de login con email + contraseña
- Opción de registro para nuevos clientes
- Recuperación de contraseña

#### Dashboard
- Resumen de estado de tickets
- Proyectos activos
- Últimas notificaciones
- Accesos rápidos

#### Tickets de Soporte
- Lista de tickets con estado (abierto, en proceso, cerrado)
- Crear nuevo ticket
- Ver detalle de ticket con conversación

#### Mis Proyectos
- Lista de proyectos con progreso
- Documentación y recursos
- Estado del proyecto

---

## 4. Features & Interactions

### Frontend Público
- **Navegación**: Header fijo con menú, transparente → sólido on scroll
- **Mobile menu**: Hamburger → drawer desde derecha
- **Formularios**: Validación en tiempo real, estados de loading/success/error
- **Scroll animations**: Elementos aparecen con fade-in al entrar en viewport
- **Botones**: Hover con elevación + cambio de color

### Área de Clientes
- **Auth**: JWT tokens, persistencia en localStorage/cookies
- **Dashboard**: Actualización en tiempo real del estado
- **Tickets**: CRUD completo con hilo de conversación
- **Loading states**: Skeleton loaders mientras cargan datos
- **Notificaciones**: Toast notifications para acciones

### Estados de UI
- **Loading**: Spinner o skeleton
- **Empty**: Ilustración + mensaje + acción sugerida
- **Error**: Mensaje claro + opción de reintentar
- **Success**: Toast notification verde

---

## 5. Component Inventory

### Navigation
- `Navbar`: Logo, links, botón CTA, mobile menu toggle
- `MobileMenu`: Drawer con links, overlay de fondo
- `Footer`: Links, redes sociales, copyright

### Sections
- `Hero`: Título, subtítulo, CTA, imagen/ilustración
- `SectionTitle`: Título + subtítulo para secciones
- `ServiceCard`: Icono, título, descripción, link
- `StatCard`: Número grande + label
- `TeamCard`: Foto, nombre, rol, redes
- `ProjectCard`: Imagen, título, categoría, descripción
- `BlogCard`: Imagen, título, fecha, excerpt
- `CTASection`: Fondo, título, descripción, botón

### Forms
- `Input`: Label, input, error message, estados
- `Textarea`: Para mensajes largos
- `Button`: Primary, secondary, outline, loading state
- `Checkbox/Radio`: Para formularios de registro

### Dashboard
- `Sidebar`: Navegación del área de clientes
- `DashboardCard`: Métrica con icono, número, label
- `TicketList`: Lista de tickets con filtros
- `TicketDetail`: Hilo de conversación
- `ProjectCard`: Proyecto con barra de progreso

### Feedback
- `Toast`: Notificación temporal (success, error, warning)
- `Modal`: Overlay con contenido
- `Skeleton`: Placeholder de carga

---

## 6. Technical Approach

### Stack
- **Framework**: Next.js 14 (App Router)
- **Estilos**: Tailwind CSS
- **Base de datos**: SQLite (desarrollo) / PostgreSQL (producción)
- **ORM**: Prisma
- **Auth**: NextAuth.js con credentials provider
- **Formularios**: React Hook Form + Zod validation

### Estructura del proyecto
```
clouddec/
├── src/
│   ├── app/                 # Next.js App Router
│   │   ├── (public)/        # Páginas públicas
│   │   │   ├── page.tsx     # Home
│   │   │   ├── nosotros/
│   │   │   ├── servicios/
│   │   │   ├── portafolio/
│   │   │   ├── blog/
│   │   │   └── contacto/
│   │   ├── (clientes)/      # Área de clientes
│   │   │   ├── dashboard/
│   │   │   ├── tickets/
│   │   │   └── proyectos/
│   │   ├── api/             # API routes
│   │   │   ├── auth/
│   │   │   ├── tickets/
│   │   │   └── proyectos/
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/              # Componentes base
│   │   ├── sections/        # Secciones de páginas
│   │   └── dashboard/       # Componentes del área de clientes
│   ├── lib/
│   │   ├── prisma.ts        # Cliente Prisma
│   │   ├── auth.ts          # Configuración NextAuth
│   │   └── utils.ts         # Utilidades
│   └── types/               # TypeScript types
├── prisma/
│   └── schema.prisma        # Schema de base de datos
├── public/                  # Archivos estáticos
└── ...config files
```

### API Endpoints

#### Auth
- `POST /api/auth/register` - Registro de usuario
- `POST /api/auth/[...nextauth]` - Login/logout (NextAuth)

#### Tickets
- `GET /api/tickets` - Listar tickets del cliente
- `POST /api/tickets` - Crear ticket
- `GET /api/tickets/[id]` - Detalle de ticket
- `PATCH /api/tickets/[id]` - Actualizar ticket
- `POST /api/tickets/[id]/messages` - Añadir mensaje

#### Proyectos
- `GET /api/proyectos` - Listar proyectos del cliente
- `GET /api/proyectos/[id]` - Detalle de proyecto

### Data Model

#### User
```
id, email, password, name, company, role, createdAt
```

#### Ticket
```
id, title, description, status, priority, userId, createdAt, updatedAt
```

#### TicketMessage
```
id, content, ticketId, userId, createdAt
```

#### Proyecto
```
id, name, description, status, progress, userId, createdAt, updatedAt
```

# E-Commerce JJJ-Shop

Proyecto full-stack para una tienda online de **figuras artesanales** inspiradas en videojuegos y anime.  
Incluye catálogo, carrito, autenticación con JWT y pasarela de pago mediante **Stripe**.

Frontend en **React + Bootstrap**, backend en **Flask + Python**, base de datos **PostgreSQL** y ORM **SQLAlchemy**.

## Tecnologías utilizadas

### Frontend
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white)

### Backend
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/flask-%23323330.svg?style=for-the-badge&logo=flask&logoColor=ffdd54)
![SQLAlchemy](https://img.shields.io/badge/sqlalchemy-%23F05033.svg?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![PostgreSQl](https://img.shields.io/badge/postgresql-FF6C37?style=for-the-badge&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)

### Otros
- Pipenv
- Node 20
- Stripe API
- Variables de entorno `.env`

## Características del proyecto

- Catálogo dinámico de figuras artesanales.
- Detalles de producto con imágenes y descripciones.
- Sistema de carrito persistente.
- Registro, login y autenticación con JWT.
- Gestión de usuarios.
- API REST con Flask.
- Pagos seguros integrados con Stripe Checkout.
- Diseño responsive con Bootstrap.
- Arquitectura frontend-backend totalmente separada.

## Instalación y configuración

### 1. Clonar el repositorio
```bash
git clone https://github.com/julia12navio/JJJShop-Ecommerce.git
```

# Backend (Flask)

### 2. Instalar dependencias
```bash
pipenv install
```

### 3. Crear archivo `.env`
```bash
cp .env.example .env
```

Variables obligatorias:
```
DATABASE_URL=
VITE_URL =
STRIPE_API_KEY=
```

### 4. Migraciones de base de datos
```bash
pipenv run migrate
pipenv run upgrade
```

### 5. Iniciar el backend
```bash
pipenv run start
```

# Frontend (React)

### 6. Instalar dependencias
```bash
npm install
```

### 7. Iniciar frontend
```bash
npm run start
```

# Integración con Stripe

El proyecto está conectado a **Stripe Checkout**:

Para usar Stripe:
1. Crear cuenta en https://stripe.com  
2. Obtener claves pública y privada  
3. Añadirlas al `.env`

# Scripts útiles

### Ejecutar migraciones
```bash
pipenv run migrate
pipenv run upgrade
```

### Deshacer última migración
```bash
pipenv run downgrade
```

# Despliegue
 ![Render](https://img.shields.io/badge/Render-%46E3B7.svg?style=for-the-badge&logo=render&logoColor=white) 



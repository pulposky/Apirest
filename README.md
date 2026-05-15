<div align="center">

# 🛒 Apirest

### Sistema web de gestión de productos y usuarios con control de roles

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

---

## 📌 Descripción

Aplicación web desarrollada con **Node.js** que permite gestionar productos y usuarios a través de una interfaz dinámica con vistas en **EJS**. Cuenta con autenticación de usuarios, sistema de roles y operaciones CRUD completas, todo conectado a una base de datos **MySQL**.

---

## ✨ Funcionalidades

### 🔐 Autenticación
- Login seguro con manejo de sesiones
- Protección de rutas mediante middlewares

### 👥 Sistema de roles
| Rol | Productos | Usuarios |
|-----|-----------|----------|
| **Admin** | ✅ Ver, agregar, editar, eliminar | ✅ Ver, agregar, editar, eliminar |
| **Usuario** | ✅ Ver, agregar, editar, eliminar | ❌ Sin acceso |

### 📦 Gestión de productos
- Buscar productos
- Agregar nuevo producto
- Actualizar información
- Eliminar producto

### 👤 Gestión de usuarios *(solo Admin)*
- Buscar usuarios
- Agregar nuevo usuario
- Actualizar información
- Eliminar usuario

---

## 🏗️ Arquitectura del proyecto

El proyecto sigue una arquitectura **MVC** organizada de la siguiente manera:

```
Apirest/
├── controllers/      # Lógica de negocio
├── models/           # Interacción con la base de datos
├── middlewares/      # Validación de sesiones y roles
├── routes/           # Definición de rutas
├── views/            # Plantillas EJS
└── public/           # Archivos estáticos (CSS, JS)
```

---

## 🛠️ Stack tecnológico

| Tecnología | Uso |
|------------|-----|
| **Node.js** | Servidor y lógica backend |
| **JavaScript** | Lógica del cliente y servidor |
| **EJS** | Motor de plantillas para las vistas |
| **CSS** | Estilos de la interfaz |
| **MySQL** | Base de datos relacional |

---

<div align="center">

Desarrollado por [Alejandro](https://github.com/pulposky)

</div>

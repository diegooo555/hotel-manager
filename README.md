# 🏨 Sistema de Gestión de Reservas Hoteleras

Este proyecto es una plataforma integral diseñada para la administración eficiente de servicios hoteleros y la autogestión de reservas por parte de los clientes. Permite desde el control de inventario y tarifas hasta la integración con pasarelas de pago y generación de reportes.

---


## 🛠️ Stack Tecnológico (Propuesto)

# Backend:
- Spring Boot
- Spring MVC
- Spring Security (Autenticación JWT)
- JPA / Hibernate
- PostgreSQL (o tu base de datos preferida)
- Wompi Webhooks (Bancolombia)
- Maven
- Swagger (Documentación de la API)
* **Base de Datos:** PostgreSQL 
* **Infraestructura:** Docker / Render

# Frontend:
- Angular js

---

## 📋 Tabla de Requerimientos Funcionales

El sistema se divide principalmente en tres actores: **Administrador**, **Cliente** y el **Sistema** (procesos automáticos).

### 🛠️ Módulo Administrativo
Permite el control total de la infraestructura y la estrategia comercial del hotel.

| ID | Requisito | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | Gestión de Habitaciones | Crear, editar, eliminar y consultar habitaciones (tipo, precio, capacidad, estado). | **Alta** |
| **RF-02** | Gestión de Disponibilidad | Definir disponibilidad por rangos de fechas. | **Alta** |
| **RF-03** | Gestión de Precios | Configurar precios por temporada, tipo de habitación o demanda. | **Alta** |
| **RF-04** | Ofertas y Descuentos | Administrar promociones por fechas especiales. | Media |
| **RF-05** | Gestión de Servicios | Administrar servicios adicionales (WiFi, TV, desayuno, spa, etc.). | Media |
| **RF-15** | Generación de Reportes | Reportes de ocupación e ingresos. | Media |

### 👤 Módulo del Cliente
Enfocado en la experiencia del usuario y la facilidad de reserva.

| ID | Requisito | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-06** | Registro de Clientes | Registro mediante correo electrónico y contraseña. | **Alta** |
| **RF-07** | Autenticación | Inicio de sesión y recuperación de contraseña. | **Alta** |
| **RF-08** | Búsqueda | Filtro por fecha de check-in/out y número de personas. | **Alta** |
| **RF-09** | Visualización | Resultados con precio total, servicios y descuentos. | **Alta** |
| **RF-10** | Crear Reserva | Selección de habitación y confirmación de reserva. | **Alta** |
| **RF-12** | Historial de Reservas | Consulta de estados y detalles de reservas previas. | Media |
| **RF-13** | Cancelación | Anulación según políticas del hotel. | Media |

### ⚙️ Procesos de Sistema
Funcionalidades automatizadas e integraciones externas.

| ID | Requisito | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-11** | Pasarela de Pago | Procesamiento de pagos en línea con entidades externas. | **Alta** |
| **RF-14** | Notificaciones | Envío de correos de confirmación, recordatorios y marketing. | Media |



## 🚀 Instalación y Configuración
> *Instrucciones para desplegar el proyecto localmente (Próximamente).*


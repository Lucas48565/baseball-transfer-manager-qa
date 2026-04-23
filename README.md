# ⚾ Baseball Transfer Manager | Core Logic & SQA 

## 📌 Contexto del Proyecto

Este repositorio contiene mi participación técnica en el desarrollo de un **sistema de mercado de fichajes deportivos**, construido en Java bajo arquitectura MVC. El software simula la gestión centralizada de jugadores, equipos y contratos en un entorno de ligas profesionales.

**Autor del Portafolio:** Lucas Guerra (Estudiante de Desarrollo de Software, ITLA).

---

## 🎯 Mi Impacto Estratégico en el Proyecto

En este desarrollo en equipo (TechBridge), mi responsabilidad se centró en blindar la aplicación contra fallos y construir la capa lógica de seguridad. Mis aportes principales fueron:

### 🛡️ 1. Lógica de Negocios y Seguridad (Backend)
Desarrollo del módulo `EquipoService`, actuando como aduana estricta entre la interfaz de usuario y la base de datos SQL:
* **Filtros de integridad:** Implementación de reglas de negocio para rechazar objetos nulos, IDs corruptos (negativos o en cero) y campos vacíos.
* **Manejo de Excepciones:** Prevención de colapsos del sistema (crasheos) mediante el control de errores antes de la inyección de datos en el Repositorio.

### 🧪 2. Software Quality Assurance (SQA)
Liderazgo en la auditoría y estabilidad operativa del sistema:
* **Pruebas de Estrés:** Ejecución de testing destructivo sobre operaciones CRUD y autenticación.
* **Cero Errores de Ejecución:** Detección de trampas de diseño en el frontend y documentación de casos de prueba para garantizar un despliegue estable y seguro.

---

## 💡 Problemática y Solución del Sistema

**El Problema:** La gestión deportiva manual genera inconsistencias en los contratos, pérdida del historial de transferencias y desajustes en el valor real de los jugadores frente a su rendimiento.

**La Solución:** Un sistema MVC que centraliza la información, automatiza el cálculo de valores por estadísticas y simula un mercado dinámico.

---

## 🚀 Funcionalidades Principales del Software

* 🔐 **Autenticación:** Login seguro con conexión a base de datos.
* 🏟️ **Gestión de Entidades:** CRUD completo y validado para Equipos y Jugadores.
* 🔄 **Motor de Transferencias:** Lógica de fichajes y asignación de rosters.
* 📄 **Control de Contratos:** Monitoreo de vigencia y liberación automática de agentes libres.
* 📊 **Estadísticas Dinámicas:** Actualización algorítmica del valor del jugador según su rendimiento en el campo.

---

## 🧠 Arquitectura y Tecnologías (Stack Técnico)

El sistema opera bajo un patrón **MVC (Modelo-Vista-Controlador)** estricto, aislando la persistencia de datos de la interfaz de usuario.

* **Lenguaje:** Java
* **Interfaz Gráfica (UI):** Java Swing
* **Base de Datos:** MySQL / JDBC
* **Control de Versiones:** Git / GitHub

---

## 👥 Equipo Original de Desarrollo (TechBridge)

El proyecto base fue construido en colaboración mediante metodologías ágiles de integración:

| Integrante       | Área de Especialidad                 |
|------------------|--------------------------------------|
| **Lucas Guerra** | **Lógica de Negocios (Service) & SQA** |
| Gilber Vido      | Backend & Arquitectura               |
| Joshua           | Base de Datos & Persistencia         |
| Surky            | Frontend (UX/UI) & Diseño            |
| Pedro Parra      | Assistant Developer                  |

---

## ▶️ Despliegue Local

1. Clonar este repositorio: `git clone https://github.com/Lucas48565/baseball-transfer-manager-qa.git`
2. Importar el proyecto en Apache NetBeans (o IDE compatible).
3. Configurar las credenciales JDBC para la conexión a MySQL.
4. Compilar y ejecutar la clase principal.


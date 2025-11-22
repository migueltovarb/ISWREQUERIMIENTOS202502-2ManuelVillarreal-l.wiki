# 5. Requerimientos No Funcionales

Los requerimientos no funcionales definen los atributos de calidad, restricciones, objetivos de negocio y escenarios críticos que guían las decisiones arquitectónicas y operativas del Sistema de Gestión de Pedidos para Restaurante. Estos requisitos aseguran que el sistema no solo funcione, sino que lo haga con eficiencia, seguridad, estabilidad y capacidad de crecimiento.

---

## 5.1 Objetivo de Negocio

El objetivo principal es garantizar que el restaurante cuente con un sistema estable, rápido y escalable, que optimice el flujo de trabajo entre meseros, cocina y caja, asegurando:

- Reducción de tiempos de atención.
- Disminución de errores manuales.
- Continuidad operativa incluso en horas pico.
- Capacidad de adaptación a nuevos requerimientos del negocio.
- Soporte para decisiones basadas en reportes automáticos.

Este objetivo guía los atributos de calidad y la arquitectura general del sistema.

---

## 5.2 Restricciones de Negocio

- Solo el Administrador puede realizar cambios en menú, precios, inventario y usuarios.
- El sistema debe cumplir con las normas vigentes de facturación y generación de comprobantes.
- Las políticas de acceso y permisos deben respetar las reglas internas del restaurante.
- El sistema debe ser compatible con los métodos de pago implementados por el negocio.
- El flujo de trabajo no puede verse interrumpido durante horas operativas.

---

## 5.3 Restricciones de Tecnología

- Backend: Python (Django o FastAPI).  
- Base de Datos: PostgreSQL o MySQL.  
- Frontend: React o Vue con diseño responsive.  
- Comunicación: API REST con HTTPS + JWT.  
- Impresión: Compatibilidad obligatoria con impresoras térmicas ESC/POS.  
- Infraestructura: Preferencia por despliegue en contenedores (Docker).  
- Arquitectura: Estilo modular para facilitar mantenibilidad y extensibilidad.

---

## 5.4 Requisitos Significativos de Arquitectura

Los atributos de calidad que influyen directamente en la arquitectura son:

### Usabilidad  
Interfaces simples para meseros y cocina, reduciendo errores y curva de aprendizaje.

### Fiabilidad  
El sistema debe mantenerse disponible durante toda la jornada operativa.

### Escalabilidad  
Capacidad para aumentar volumen de pedidos sin degradación del rendimiento.

### Mantenibilidad  
Estructura modular que permita cambios rápidos sin afectar operación.

### Seguridad  
Control de acceso por roles, cifrado y auditoría de operaciones.

### Portabilidad  
Funcionamiento correcto en navegadores móviles y de escritorio.

---

# 5.5 Escenarios de Calidad

A continuación se presentan los escenarios clave de calidad, modelados con el formato utilizado en clase y adaptados al contexto del sistema.

---

## EC001 – Latencia (Rendimiento)

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC001 |
| **Fuente** | Mesero |
| **Estímulo** | Consultar existencia de un producto desde la pantalla de pedidos |
| **Artefacto** | Sistema (Inventario + Pedidos) |
| **Versión** | 1.0 |
| **Ambiente** | Operación normal |
| **Respuesta** | Se valida existencia del producto antes de permitir agregarlo al pedido |
| **Medida de la Respuesta** | Tiempo de respuesta menor a 2 segundos |

---

## EC002 – Fiabilidad (Tolerancia a fallos)

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC002 |
| **Fuente** | Cocina |
| **Estímulo** | Recepción simultánea de múltiples pedidos en hora pico |
| **Artefacto** | Módulo de cocina / pedidos |
| **Versión** | 1.0 |
| **Ambiente** | 12:00 – 14:00 (hora pico) |
| **Respuesta** | El sistema procesa los pedidos sin inconsistencias ni caídas |
| **Medida de la Respuesta** | Tolerancia del 99% ante cargas elevadas |

---

## EC003 – Escalabilidad

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC003 |
| **Fuente** | Administrador |
| **Estímulo** | Registrar órdenes de manera continua |
| **Artefacto** | Sistema |
| **Versión** | 1.0 |
| **Ambiente** | Operación normal |
| **Respuesta** | Las órdenes se procesan sin retrasos visibles |
| **Medida de la Respuesta** | De 30 a 100 pedidos por minuto |

---

## EC004 – Mantenibilidad

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC004 |
| **Fuente** | Administrador del sistema |
| **Estímulo** | Modificación del menú, precios o inventario |
| **Artefacto** | Backend / Panel administrativo |
| **Versión** | 1.0 |
| **Ambiente** | Operación normal |
| **Respuesta** | La actualización se implementa y despliega sin afectar la operación |
| **Medida de la Respuesta** | Tiempo de implementación menor a 4 horas |

---

## EC005 – Modificabilidad (Integración externa)

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC005 |
| **Fuente** | Gerencia |
| **Estímulo** | Integrar el sistema con una pasarela de pagos externa |
| **Artefacto** | Sistema completo |
| **Versión** | 1.0 |
| **Ambiente** | Producción |
| **Respuesta** | Se desarrolla, prueba y despliega la nueva integración |
| **Medida de la Respuesta** | 80 horas/hombre |

---

## EC006 – Nuevo flujo de pedidos

| Atributo | Descripción |
|----------|-------------|
| **ID** | EC006 |
| **Fuente** | Gerencia |
| **Estímulo** | Necesidad de un nuevo flujo de pedidos (combos, promociones, mesa compartida) |
| **Artefacto** | Todo el sistema |
| **Versión** | 1.0 |
| **Ambiente** | Producción |
| **Respuesta** | Se desarrolla el nuevo flujo, se prueba y se despliega |
| **Medida de la Respuesta** | 160 horas/hombre |



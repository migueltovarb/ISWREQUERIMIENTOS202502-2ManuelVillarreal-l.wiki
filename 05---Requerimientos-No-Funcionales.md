# 05 – Requerimientos No Funcionales

## 5.1 Rendimiento

**RQN-01 — Tiempo de respuesta**  
El sistema debe cargar las vistas principales (mesas, pedidos, cocina) en menos de **2 segundos** con hasta **30 usuarios simultáneos**.

**RQN-02 — Actualización de estados**  
Los cambios de estado del pedido deben reflejarse en todas las vistas relacionadas con un retraso no mayor a **1 segundo**.

**RQN-03 — Generación de reportes**  
Los reportes deben generarse en menos de **5 segundos** para rangos de hasta **10.000 registros**.

**RQN-04 — Escalabilidad**  
El sistema debe soportar hasta **200 mesas**, **10.000 productos** y **100 usuarios concurrentes** sin degradación significativa.

---

## 5.2 Seguridad

**RQN-05 — Autenticación segura**  
El sistema debe utilizar **JWT** o autenticación de sesiones de Django.

**RQN-06 — Control de roles**  
Cada usuario solo podrá ejecutar funciones según su rol asignado.

**RQN-07 — Protección de datos**  
Todo intercambio debe realizarse mediante **HTTPS**.

**RQN-08 — Auditoría**  
Debe registrarse historial de cambios: usuario, fecha, acción y valores antes/después.

**RQN-09 — Almacenamiento seguro de contraseñas**  
Las credenciales se almacenarán mediante hashing seguro (por ejemplo, PBKDF2).

---

## 5.3 Usabilidad

**RQN-10 — Interfaz intuitiva**  
Un usuario nuevo debe aprender a crear y enviar pedidos en menos de **10 minutos**.

**RQN-11 — Diseño responsivo**  
La interfaz debe adaptarse a PC, tablets y móviles.

**RQN-12 — Accesibilidad**  
El sistema debe incluir texto legible, buen contraste y botones grandes.

---

## 5.4 Fiabilidad

**RQN-13 — Disponibilidad**  
El sistema debe estar disponible el **98%** del tiempo en horario laboral.

**RQN-14 — Recuperación ante fallos**  
El sistema debe recuperarse automáticamente después de una caída sin pérdida de pedidos.

**RQN-15 — Integridad de datos**  
Los pedidos no deben duplicarse ni eliminarse sin quedar registrados.

---

## 5.5 Mantenibilidad

**RQN-16 — Modularidad del código**  
El backend debe estar dividido en módulos (pedidos, menú, usuarios, inventario, reportes).

**RQN-17 — Documentación interna**  
Las funciones críticas deben incluir comentarios claros.

**RQN-18 — Migraciones seguras**  
El sistema debe permitir actualizaciones mediante migraciones controladas.

---

## 5.6 Reglas de Negocio

**RN-01 — Flujo de estados**  
En preparación → Listo → Entregado → (opcional) Cancelado.

**RN-02 — Inventario dependiente de ventas**  
Cada venta debe descontar automáticamente del inventario.

**RN-03 — Comprobantes únicos**  
Cada pago debe generar un comprobante consecutivo único.

**RN-04 — Restricción horaria**  
Los meseros solo pueden operar dentro del horario del restaurante.

**RN-05 — Gestión de precios**  
Solo el Administrador puede modificar precios.

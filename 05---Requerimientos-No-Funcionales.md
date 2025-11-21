5.1 Requerimientos de Rendimiento

RQN-01 — Tiempo de respuesta:
El sistema debe cargar la vista principal de pedidos y mesas en menos de 2 segundos, bajo una carga de hasta 30 usuarios simultáneos.

RQN-02 — Flujo en cocina:
Las actualizaciones de estado (“En preparación”, “Listo”, “Entregado”) deben reflejarse en cocina y mesa en un máximo de 1 segundo mediante consultas eficientes y actualización asincrónica cuando sea posible.

RQN-03 — Generación de reportes:
Los reportes (ventas diarias, productos más vendidos, inventario) deben generarse en menos de 5 segundos para rangos de hasta 10 000 registros.

RQN-04 — Escalabilidad:
El sistema debe permitir un crecimiento futuro hasta 200 mesas, 10 000 productos registrados, y 100 usuarios concurrentes sin comprometer tiempos aceptables.

5.2 Requerimientos de Seguridad

RQN-05 — Autenticación:
El sistema debe implementar autenticación segura mediante JWT o sesiones Django e impedir accesos no autorizados.

RQN-06 — Control de roles:
Cada usuario solo podrá acceder a las funciones de su rol (Mesero, Cocina, Cajero, Administrador).
Acciones críticas (modificar precios, inventario, reportes) deben ser exclusivas del Administrador.

RQN-07 — Protección de datos:
La comunicación debe realizarse bajo HTTPS para evitar ataques de interceptación de datos.

RQN-08 — Auditoría:
Todo cambio en menú, pedidos e inventario debe registrarse en un historial interno con:

usuario

fecha y hora

acción

valor antes/después

RQN-09 — Acceso físico:
Las credenciales no deben almacenarse en texto plano. Se usarán hashes con salt (por ejemplo, Django PBKDF2).

5.3 Requerimientos de Usabilidad

RQN-10 — Interfaz intuitiva:
La interfaz deberá ser simple, clara y diseñada para que un usuario nuevo pueda operar lo básico (crear pedido y cambiar estado) en menos de 10 minutos de aprendizaje.

RQN-11 — Diseño responsive:
El sistema debe visualizarse correctamente en:

PC

Tablets (cocina/meseros)

Móviles (consultas rápidas)

RQN-12 — Accesibilidad:
Debe cumplir niveles básicos de contraste, tipografía legible y botones grandes para permitir uso en ambientes de cocina.

5.4 Requerimientos de Fiabilidad

RQN-13 — Disponibilidad:
El sistema debe estar operativo 98% del tiempo durante el horario comercial del restaurante.

RQN-14 — Recuperación ante fallos:
En caso de caída del servidor o desconexión temporal, el sistema debe permitir:

recuperación automática de sesión

evitar pérdida de pedidos en curso

sincronizar cambios al restablecer conexión

RQN-15 — Integridad:
Los pedidos no pueden duplicarse, perderse ni alterarse sin registro en auditoría.

5.5 Requerimientos de Mantenibilidad

RQN-16 — Estructura modular:
El backend debe organizarse en módulos (pedidos, menús, usuarios, inventario, reportes) para facilitar mantenimiento.

RQN-17 — Código documentado:
Cada módulo y función crítica debe incluir comentarios y documentación mínima para permitir mantenimiento por nuevos desarrolladores.

RQN-18 — Actualizaciones seguras:
El sistema debe permitir actualizaciones sin afectar datos existentes, mediante migraciones controladas (Django migrations).

5.6 Reglas del Negocio

RN-01 — Estados válidos del pedido:
En preparación → Listo → Entregado → (opcional: Cancelado).
No se permite saltar estados sin autorización de admin.

RN-02 — Manejo de inventario:
Un pedido solo puede registrarse si el inventario tiene disponibilidad.
Toda venta descuenta automáticamente del inventario.

RN-03 — Comprobantes y facturación:
Cada pago debe generar un comprobante único numerado según normativa del país.

RN-04 — Horarios:
Mesero solo puede registrar pedidos dentro del horario del restaurante.
Administrador puede operar todo el tiempo.

RN-05 — Modificación de precios:
Solo el Administrador puede cambiar precios del menú.
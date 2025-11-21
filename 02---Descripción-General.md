
<html>
<body>
<!--StartFragment--><h3><span>2.1 Perspectiva del producto</span></h3><p><span>El sistema centraliza las operaciones del restaurante: los meseros registran pedidos por mesa, cocina visualiza y cambia estados, el cajero cobra y emite comprobantes, y el administrador gestiona menú, inventario, reportes y usuarios. Sustituye registros manuales, reduce tiempos y errores, y aporta trazabilidad con reportes automatizados.

```mermaid
flowchart LR
    A[Mesero] -->|Registra pedidos por mesa| B(Sistema de Pedidos)
    B --> C[Cocina]
    C -->|Actualiza estados de los pedidos| B

    B --> D[Cajero]
    D -->|Cobra y emite comprobantes| E[Comprobantes]

    A2[Administrador] --> F[Gestión de Menú]
    A2 --> G[Gestión de Inventario]
    A2 --> H[Reportes Automatizados]
    A2 --> I[Gestión de Usuarios]

    F --> B
    G --> B
    H --> A2
    I --> A2

    subgraph Ventajas
        V1[Sustituye registros manuales]
        V2[Reduce tiempos y errores]
        V3[Trazabilidad de operaciones]
        V4[Reportes automatizados]
    end
```


</span></p><h3><span>2.2 Funciones del producto</span></h3><ul data-spread="false"><li><p><span>Registro de pedidos por mesa con productos, cantidades y precios.</span></p></li><li><p><span>Actualización de estados del pedido: </span><strong><span>En preparación → Listo → Entregado</span></strong><span> (y </span><strong><span>Cancelado</span></strong><span>).</span></p></li><li><p><span>Registro de pagos (efectivo, tarjeta, transferencia) y emisión de comprobantes/facturas.</span></p></li><li><p><span>Administración del menú (agregar, modificar, eliminar productos y precios).</span></p></li><li><p><span>Reportes: ventas diarias, productos más vendidos, pedidos por hora.</span></p></li><li><p><span>Control de inventario (insumos/productos, entradas/salidas, alertas de stock mínimo).</span></p></li><li><p><span>Gestión de usuarios y roles (mesero, cajero, administrador) y consulta de historial por fecha/usuario.</span></p></li></ul><h3><span>2.3 Clases de usuarios y características</span></h3>
Actor | Características
-- | --
Mesero | Crea/edita pedidos por mesa; envía a cocina; puede marcar Entregado.
Cocina | Visualiza pedidos En preparación; cambia a Listo; registra tiempos.
Cajero | Registra pagos; emite comprobantes/facturas; puede aplicar descuentos/propina.
Administrador | Gestiona menú, precios, inventario, reportes, usuarios y permisos.
Sistema | Numera comprobantes, audita cambios, sincroniza datos (online/offline).

<h3><span>2.5 Restricciones de diseño</span></h3><ul data-spread="false"><li><p><span>Utilizar </span><strong><span>Python</span></strong><span> con </span><strong><span>FastAPI</span></strong><span> o </span><strong><span>Django</span></strong><span> para el backend.</span></p></li><li><p><span>Base de datos relacional (</span><strong><span>PostgreSQL</span></strong><span> o </span><strong><span>MySQL/SQL</span></strong><span>).</span></p></li><li><p><span>Frontend web responsive (React/Vue) con opción </span><strong><span>PWA</span></strong><span> para modo sin conexión.</span></p></li></ul><h3><span>2.6 Documentación para el usuario</span></h3><ul data-spread="false"><li><p><span>Manual de usuario básico por rol (mesero, cocina, cajero, admin).</span></p></li><li><p><span>Guía rápida de referencia (atajos y flujos comunes).</span></p></li><li><p><span>Video(s) de onboarding con escenarios típicos.</span></p></li></ul><h3><span>2.7 Supuestos y dependencias</span></h3><ul data-spread="false"><li><p><span>Usuarios con dispositivos compatibles y conexión a Internet (con soporte offline limitado).</span></p></li><li><p><span>Actualizaciones mantienen compatibilidad con navegadores soportados.</span></p></li><li><p><span>Integración posible con impresora de tickets/fiscal y sistemas externos de facturación/inventario.</span></p></li><li><p><span>Política de seguridad y respaldo habilitada desde el despliegue.</span></p></li></ul><!--EndFragment-->
</body>
</html>
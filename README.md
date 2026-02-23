## 1. Análisis del Código Original
La clase OrderManager presenta múltiples violaciones a los principios SOLID:

### SRP (Single Responsibility Principle)
La clase tiene múltiples responsabilidades como:
- Crear pedidos
- Calcular descuentos
- Calcular impuestos
- Guardar en archivo
- Enviar notificaciones
- Generar reportes

### OCP (Open Closed Principle)
Para agregar un nuevo tipo de descuento es necesario modificar directamente la clase.

### DIP (Dependency Inversion Principle)
La clase depende directamente de FileWriter y System.out en lugar de depender de interfaces.

### Mala abstracción de datos
Se utiliza List<String[]> en lugar de una clase Order adecuada.

## 2. Proceso de Refactorización
Se realizaron los siguientes cambios:
- Se creó la clase Order para representar la entidad Pedido.
- Se implementó el patrón Strategy para los descuentos.
- Se creó la interfaz OrderRepository para desacoplar la persistencia.
- Se creó la interfaz NotificationService para desacoplar notificaciones.
- Se aplicó inyección de dependencias en OrderService.

## 3. Principios SOLID Aplicados
- SRP: Cada clase ahora tiene una única responsabilidad.
- OCP: Se pueden agregar nuevos descuentos sin modificar código existente.
- DIP: El sistema depende de abstracciones (interfaces).
- ISP: Se separaron responsabilidades en interfaces específicas.

## 4. Evidencias
Las capturas de compilación y ejecución se encuentran en el repositorio.

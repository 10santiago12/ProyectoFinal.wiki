# Proyecto: *Scan&Save*

## Historias de Usuario
Las historias de usuario describen cómo los usuarios interactuarán con la aplicación desde su perspectiva. Ejemplos clave:

### 1. Escanear producto
- **Historia**: Como usuario, quiero escanear el código de barras de un producto para obtener su información de precios en múltiples e-commerce y supermercados.
- **Criterios de Aceptación**:
  - El escaneo debe ser rápido y preciso.
  - Los resultados deben mostrar diferentes opciones de compra.

### 2. Comparación de precios
- **Historia**: Como usuario, quiero ver una comparación de precios de un producto entre diferentes plataformas para poder elegir la opción más económica.
- **Criterios de Aceptación**:
  - Los precios deben estar actualizados.
  - Debe indicar claramente cuál es el precio más bajo.

### 3. Sugerencia de compra
- **Historia**: Como usuario, quiero que la aplicación me sugiera si el precio de un producto es bueno o no basándose en IA, para tomar decisiones más informadas.
- **Criterios de Aceptación**:
  - El sistema debe evaluar el precio en función del historial y las estadísticas.
  - Debe mostrar una recomendación clara (bueno/malo).

### 4. Historial de búsqueda
- **Historia**: Como usuario, quiero tener un historial de mis búsquedas anteriores, para poder consultar productos que ya revisé.
- **Criterios de Aceptación**:
  - El historial debe estar organizado de manera cronológica.
  - El historial debe ser accesible en cualquier momento.

### 5. Favoritos
- **Historia**: Como usuario, quiero poder guardar productos en mis favoritos para comprarlos más tarde.
- **Criterios de Aceptación**:
  - Los productos deben poder ser guardados y eliminados de favoritos.
  - Los favoritos deben estar sincronizados entre dispositivos.

## Épicas
Las épicas agrupan varias historias de usuario relacionadas.

### 1. Escaneo de Productos y Comparación de Precios
- Historia de Usuario 1: Escanear código de barras.
- Historia de Usuario 2: Comparar precios entre plataformas.
- Historia de Usuario 3: Evaluación de precios con IA.

### 2. Gestión de Datos del Usuario
- Historia de Usuario 4: Historial de búsqueda.
- Historia de Usuario 5: Gestión de favoritos.
- Historia de Usuario 6: Perfil de usuario.

## Casos de Éxito
Los casos de éxito muestran cómo la aplicación cumple su propósito efectivamente.

1. **El usuario encuentra un producto con un precio significativamente más bajo** en una tienda diferente gracias a la comparación de precios.
2. **El sistema de IA sugiere que el precio de un producto es malo**, y el usuario decide no comprarlo, evitando una compra innecesaria.
3. **El historial de búsqueda y los favoritos permiten al usuario retomar fácilmente productos interesantes**, aumentando la retención de usuarios.

## Riesgos
Los riesgos son los posibles problemas que pueden afectar el desarrollo o funcionamiento del proyecto.

1. **Dependencia de APIs externas**: Si las APIs externas (por ejemplo, UPCitemdb o MercadoLibre) fallan o cambian su estructura, esto podría interrumpir el servicio.
2. **Precisión del sistema de IA**: Si el modelo de IA no calcula correctamente si un precio es bueno, los usuarios podrían recibir recomendaciones incorrectas, afectando la confianza en la app.
3. **Desempeño de la cámara del dispositivo**: Si la cámara del dispositivo no escanea los códigos de barras correctamente, los usuarios no podrán utilizar la función de escaneo.

## Restricciones
Las restricciones son limitaciones que deben ser tomadas en cuenta durante el desarrollo.

1. **Limitación de tiempo**: El proyecto debe completarse dentro del tiempo asignado, limitando la capacidad de agregar características adicionales.
2. **Compatibilidad de plataforma**: Dependiendo de la tecnología seleccionada (React Native, Kotlin o Swift), pueden haber restricciones de compatibilidad entre diferentes sistemas operativos (iOS/Android).
3. **Capacidades de la API**: La integración con APIs externas puede estar limitada por el número de solicitudes o la disponibilidad de datos.

## Requerimientos
### Funcionales
1. **Escaneo de Código de Barras**: El usuario debe poder escanear códigos de barras con la cámara del dispositivo.
2. **Comparación de Precios**: El sistema debe mostrar una lista de precios del producto desde diferentes e-commerce y supermercados.
3. **Evaluación IA**: La IA debe evaluar si el precio es bueno según datos históricos y estadísticas.
4. **Historial y Favoritos**: El usuario debe poder guardar productos escaneados en un historial y en favoritos.

### No Funcionales
1. **Rendimiento**: La aplicación debe ser rápida y eficiente, especialmente en el proceso de escaneo y obtención de precios.
2. **Seguridad**: Implementar autenticación de usuarios de manera segura, utilizando Firebase Authentication.
3. **Usabilidad**: La interfaz debe ser intuitiva y moderna, con una navegación clara.
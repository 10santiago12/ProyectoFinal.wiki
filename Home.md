# Proyecto: _Scan&Save_

---

## 1. Descripción General  
**Objetivo del MVP**  
- Crear una app móvil (iOS/Android) que permita:  
  1. **Escanear** códigos de barras/QR de productos.  
  2. **Comparar** precios en tiempo real de múltiples e-commerce y supermercados.  
  3. **Recomendar** al usuario (“Comprar ya”/“Esperar”) con un motor IA.  
  4. **Gestionar** historial de búsquedas y lista de favoritos, incluso en modo offline.  

**Contexto & Justificación**  
- Usuarios actuales consultan manualmente distintas apps o webs para ahorrar.  
- Demanda creciente de “price hunters” móviles que valoran rapidez y datos.  
- Oportunidad de monetizar con suscripción premium y afiliados de tiendas.

**KPIs Iniciales**  
- **Adopción**: ≥ 200 usuarios activos en la primera semana  
- **Rendimiento**: < 3 s entre escaneo y resultados  
- **Precisión IA**: ≥ 90 % concordancia con evaluadores manuales  
- **Retención 7 días**: ≥ 50 % regresan gracias a historial/favoritos  
- **Satisfacción**: SUS ≥ 75 en pruebas de usabilidad

---

## 2. Criterios de Éxito  
1. **Descargas & Activación**  
   - ≥ 200 descargas con cuenta activa y primer escaneo completado en 7 días.  
2. **Velocidad de Respuesta**  
   - Tiempo medio de < 3 s en ≥ 90 % de dispositivos prueba.  
3. **Precisión de IA**  
   - Modelo validado con dataset de 500 precios históricos, preciso ≥ 90 %.  
4. **Índice de Usabilidad (SUS)**  
   - Obtención de ≥ 75 puntos tras test con 10 usuarios target.  
5. **Retention Rate Día 7**  
   - ≥ 50 % usuarios vuelven a usar la app entre día 2–7.

---

## 3. User Personas  
| Persona            | Edad | Perfil & Motivación                                                   | Necesidades clave                                      |
|--------------------|------|-----------------------------------------------------------------------|--------------------------------------------------------|
| **María**          | 25   | Estudiante universitaria, compra ocasional.                           | Rapidez, interfaz clara, recomendaciones fiables.      |
| **Carlos**         | 35   | Profesional, ahorrador pragmático.                                    | Estadísticas, histórico de precios, notificaciones.    |
| **Luisa**          | 45   | Ama de casa, usa Android de gama media-baja.                          | Offline, modo ahorro de datos, escaneo eficiente.      |

---

## 4. Historias de Usuario  
### HU1: Escanear producto  
- **Como** usuario (María)  
- **Quiero** escanear código de barras o QR con la cámara  
- **Para** obtener instantáneamente info de precio y disponibilidad  
- **Criterios de aceptación**:  
  1. Precisión ≥ 95 % en códigos estándar UPC/EAN.  
  2. Feedback visual (marco verde/rojo) y háptico.  
  3. Resultado mostrado en < 3 s.

### HU2: Comparación de precios  
- **Como** usuario (Carlos)  
- **Quiero** ver lista de precios de ≥ 3 fuentes (e-commerce y supermercados)  
- **Para** elegir la opción más económica sin salir de la app  
- **Criterios de aceptación**:  
  1. Precios frescos (< 5 min de antigüedad).  
  2. Tabla ordenada ascendentemente, con logo de tienda.  
  3. Opción más barata resaltada.

### HU3: Sugerencia de compra (IA)  
- **Como** usuario (María)  
- **Quiero** recomendación “Comprar ya” / “Esperar oferta”  
- **Para** decidir basado en análisis estadístico y tendencias históricas  
- **Criterios de aceptación**:  
  1. Motor IA entrenado con > 1 000 registros históricos.  
  2. Precisión ≥ 90 % al comparar con recomendaciones expertas.  
  3. Mensaje claro y breve en UI.

### HU4: Historial de búsqueda  
- **Como** usuario (Luisa)  
- **Quiero** revisar mis últimas búsquedas aún sin conexión  
- **Para** retomar comparación sin uso de datos móviles  
- **Criterios de aceptación**:  
  1. Almacenar cronológicamente ≥ 30 registros locales.  
  2. Búsqueda por nombre o código.  
  3. Sincronización automática al reconectar.

### HU5: Favoritos  
- **Como** usuario (Carlos)  
- **Quiero** guardar productos en “Favoritos”  
- **Para** monitorear cambios de precio y comprarlos luego  
- **Criterios de aceptación**:  
  1. Tap para añadir/eliminar.  
  2. Notificación push opcional de variación > 5 %.  
  3. Sincronización cross-device via Firebase.

---

## 5. Épicas & Features  
1. **Escaneo y Comparación**  
   - HU1, HU2, HU3  
   - Feature: Módulo Cámara + UI Resultados + API Aggregator  
2. **Gestión de Datos de Usuario**  
   - HU4, HU5, Registro/Perfil, Recuperación contraseña  
   - Feature: Firestore CRUD + AsyncStorage  
3. **Inteligencia Artificial & Chatbot**  
   - IA de recomendaciones + Asistente conversacional (Gemini API)

---

## 6. Requerimientos Técnicos  
### 6.1 Funcionales  
- **Módulo Escaneo**: expo-camera / react-native-camera; fallback manual.  
- **API Aggregator**: endpoint `/api/prices?code=…` aglutina UPCitemDB, MercadoLibre, Amazon.  
- **IA Recomendaciones**: endpoint `/api/recommend?code=…&userId=…` → Gemini API.  
- **Historial & Favoritos**: Firestore + AsyncStorage (modo offline).  
- **Autenticación**: Firebase Auth (email/password, Google, anónimo).  
- **Chatbot FAQ**: IU chat integrable con Gemini.

### 6.2 No Funcionales  
- **Rendimiento**:  
  - TTI < 3 s en 90 % de casos  
  - Bundle JS < 10 MB  
- **Seguridad**:  
  - HTTPS en todas llamadas  
  - Reglas Firestore por usuario  
  - Validación JWT en backend  
- **Escalabilidad**:  
  - Serverless (Firebase Functions / AWS Lambda)  
  - Auto-scaling de base de datos  
- **Usabilidad & Accesibilidad**:  
  - WCAG 2.1 nivel AA  
  - Contraste ≥ 4.5:1  
  - Tamaño táctil ≥ 44 px

---

## 7. Restricciones  
1. **Plazo**: MVP listo en 8 semanas.  
2. **Presupuesto de APIs**: gratuito → límite 1 000 req/día.  
3. **Alcance**: función core (escaneo→recomendación).  
4. **Tecnología móvil**: React Native (Expo) y Kotlin (futuro nat. Android).  

---

## 8. Riesgos & Mitigación  
| Riesgo                                         | Probabilidad | Impacto | Plan de Mitigación                                           |
|------------------------------------------------|--------------|---------|--------------------------------------------------------------|
| Cambios en APIs externas                       | Media        | Alto    | Versionado endpoints, mocks locales, alternativas preseleccionadas |
| IA con baja precisión inicial                  | Media        | Medio   | Retraining continuo, feedback loop con usuarios reales       |
| Escaneo fallido en cámaras antiguas            | Alta         | Medio   | Preprocesamiento (flash, zoom), opción de ingreso manual     |
| Retrasos en configuración Firebase/Auth        | Baja         | Medio   | Provisionar environments dev/test, uso de mocks              |

---

## 9. Arquitectura & Tecnologías  
- **Frontend**: React Native (Expo)  
  - Librerías clave:  
    - `react-navigation` para navegación entre pantallas  
    - `expo-camera` o `react-native-camera` para escaneo de códigos  
    - `@react-native-async-storage/async-storage` para almacenamiento local (modo offline)  
- **Backend**: Node.js + Express o Firebase Functions  
  - Endpoints para:  
    - Consulta y agregación de precios (`/api/prices`)  
    - Evaluación IA y recomendaciones (`/api/recommend`)  
    - Gestión de historial y favoritos (`/api/history`, `/api/favorites`)  
    - Autenticación y autorización  
- **Base de Datos**: Firestore para almacenamiento de usuarios, historial, y favoritos  
- **Autenticación**: Firebase Authentication (email/password, Google, anónimo)  
- **IA & Chatbot**: Gemini API para predicción de buenas compras y asistencia interactiva  
- **CI/CD**: Integración continua con GitHub Actions para automatización de builds y tests  
- **Monitorización**: Sentry para detección y reporte de errores, LogRocket para análisis de experiencia de usuario  

---

## 10. Diseño UX/UI (Figma)  
- **Wireframes y prototipos**:  
  - Pantalla principal: botón grande para escanear  
  - Pantalla escaneo: vista de cámara con guía visual para código  
  - Resultados: tabla con lista de precios, logos de tiendas, y recomendación IA destacada  
  - Historial y favoritos: listas organizadas con opción de búsqueda y filtrado  
- **Guía de estilo**:  
  - Colores: verde (#4CAF50) como color principal, amarillo (#FFC107) para alertas y destacados  
  - Tipografía: Inter (Regular, Medium, Bold) para legibilidad  
  - Iconografía: Material Icons para símbolos intuitivos (cámara, favoritos, compartir)  
- **Prototipo interactivo**:  
  - Animaciones suaves en transiciones  
  - Feedback táctil y visual para interacciones  
  - Skeleton loaders para tiempos de carga  

---

## 11. Flujo de Usuario Principal  
1. Usuario abre la app y ve la pantalla Home con botón “Escanear”.  
2. Al tocar “Escanear”, se activa la cámara y el sistema detecta automáticamente el código de barras o QR.  
3. El código leído se envía al backend, que consulta múltiples APIs externas para obtener precios.  
4. El backend envía los precios al frontend junto con la recomendación generada por el motor IA.  
5. El frontend muestra:  
   - Imagen y nombre del producto.  
   - Tabla comparativa de precios con logos y enlaces directos.  
   - Mensaje de recomendación IA (“Comprar ahora”, “Esperar oferta”).  
6. El usuario puede guardar el producto en favoritos, compartirlo o ver detalles adicionales.  
7. Todas las búsquedas se almacenan en historial accesible offline y sincronizado en la nube.  

---

## 12. Plan de Pruebas & Validación  
- **Pruebas Unitarias**:  
  - Uso de Jest y React Native Testing Library para validar componentes UI y lógica.  
  - Cobertura objetivo ≥ 80 %.  
- **Pruebas de Integración**:  
  - Testeo de endpoints y flujo completo escaneo → resultados → favoritos.  
- **Pruebas End-to-End (E2E)**:  
  - Uso de Detox para automatizar pruebas en dispositivos/emuladores iOS y Android.  
- **Pruebas de Usabilidad**:  
  - Reclutamiento de 10 usuarios perfil target.  
  - Sesiones donde los usuarios realizan tareas típicas (escanear, comparar, guardar).  
  - Medición de tiempo, tasa de éxito, y errores.  
  - Aplicación de encuesta SUS para evaluación de experiencia (meta ≥ 75).  
- **Pruebas de Rendimiento**:  
  - Evaluar tiempo medio de respuesta < 3 segundos.  
  - Optimización de carga y bundle.  
- **Pruebas de Seguridad**:  
  - Revisión de vulnerabilidades OWASP Mobile Top 10.  
  - Validación de reglas de seguridad en Firestore.  

---

## 13. Roadmap & Hitos  
| Semana | Hito                            | Entregable                                |  
|--------|--------------------------------|-------------------------------------------|  
| 1-2    | Planificación & Diseño          | Wiki completa, wireframes, prototipos UX |  
| 3-4    | Desarrollo módulo escaneo       | Funcionalidad de cámara y decodificación  |  
| 5-6    | Backend & agregación precios    | Endpoints `/api/prices` y consumo APIs   |  
| 7      | IA & recomendaciones           | Endpoint `/api/recommend`, integración IA |  
| 7-8    | Historial & favoritos           | Firestore + sincronización offline-online |  
| 8      | Testing & corrección            | Tests unitarios, E2E, usabilidad          |  
| 9      | Preparación presentación final  | Pitch deck, demo funcional                  |  

---

## 14. Presentación Final (Pitch)  
- **Formato**: PowerPoint + demo en dispositivo.  
- **Duración**: 10 minutos presentación + 5 minutos preguntas.  
- **Estructura recomendada**:  
  1. Problema y oportunidad de mercado.  
  2. Demo rápida del flujo principal (escaneo a recomendación).  
  3. Arquitectura técnica y tecnologías usadas.  
  4. Métricas clave y roadmap a corto plazo.  
  5. Modelo de negocio y monetización prevista.  

---

## 15. Entregables & Repositorio GitHub  
- **Wiki**: documentación completa en carpeta `/wiki` del repositorio.  
- **Código fuente**:  
  - `/mobile` → aplicación React Native (Expo).  
  - `/backend` → Node.js + Express.  
  - `/docs` → wireframes, prototipos, pitch deck.  
- **Presentación**: archivo `/docs/ScanAndSave_Pitch.pptx` para la defensa.  
- **Repositorio público**:  
  `https://github.com/tuUsuario/ScanAndSave`  

> **Nota**: Reemplaza los enlaces y nombres de usuario por los que correspondan a tu proyecto y personalízalo según los comentarios y solicitudes específicas del profesor.  
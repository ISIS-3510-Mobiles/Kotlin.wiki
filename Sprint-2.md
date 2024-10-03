# Documentación del Sprint 2 - Aplicación Ecostyle

Bienvenido al wiki del repositorio de la aplicación Ecostyle. Este documento describe el progreso realizado durante el Sprint 2, detallando las preguntas de negocio implementadas, funcionalidades, pipeline de análisis, diseño arquitectónico y la justificación detrás de nuestras elecciones.

---

## Tabla de Contenidos

1. [Lista de Preguntas de Negocio](#1-lista-de-preguntas-de-negocio)
   - [Tipo y Justificación](#tipo-y-justificación)
2. [Funcionalidades Implementadas](#2-funcionalidades-implementadas)
   - [Funcionalidad Usando un Sensor del Teléfono](#funcionalidad-usando-un-sensor-del-teléfono)
   - [Funcionalidad que Responde Preguntas Tipo 2](#funcionalidad-que-responde-preguntas-tipo-2)
   - [Funcionalidad Sensible al Contexto](#funcionalidad-sensible-al-contexto)
   - [Funcionalidad de Característica Inteligente](#funcionalidad-de-característica-inteligente)
   - [Autenticación de Usuario y Servicios Externos](#autenticación-de-usuario-y-servicios-externos)
3. [Stack/Pipeline de Análisis](#3-stackpipeline-de-análisis)
4. [Descripción de la Arquitectura](#4-descripción-de-la-arquitectura)
   - [Diagramas Arquitectónicos, Patrones y Tácticas](#diagramas-arquitectónicos-patrones-y-tácticas)
5. [Justificación de las Decisiones de Diseño Arquitectónico](#5-justificación-de-las-decisiones-de-diseño-arquitectónico)
6. [Implementación del Diseño Arquitectónico Propuesto](#6-implementación-del-diseño-arquitectónico-propuesto)
7. [Implementación de las Preguntas de Negocio](#7-implementación-de-las-preguntas-de-negocio)
8. [Marcadores de Posición para Imágenes y Diagramas](#8-marcadores-de-posición-para-imágenes-y-diagramas)
9. [Conclusión](#9-conclusión)

---

## 1. Lista de Preguntas de Negocio

### Tipo y Justificación

Hemos seleccionado las siguientes preguntas de negocio para implementar en este sprint:

#### **Pregunta de Negocio Tipo 1 (Telemetría de la App):**

1. **Pregunta:** "¿En qué día de la semana los usuarios registran más horas en la aplicación?"

   - **Tipo:** Tipo 1 (Análisis Descriptivo)
   - **Contexto:** Saber cuándo los usuarios están más activos puede ayudar a adaptar la entrega de contenido, actualizaciones de funciones y actividades promocionales en momentos en que es más probable que sean vistos e interactuados. Esta métrica simple puede impactar significativamente las estrategias de compromiso del usuario.

#### **Preguntas de Negocio Tipo 2 (Mejora Directa de la Experiencia del Usuario):**

2. **Pregunta:** "¿Con qué frecuencia las notificaciones conducen directamente a una compra, y qué factores influyen en si los usuarios actúan sobre ellas?"

   - **Tipo:** Tipo 2 (Análisis Diagnóstico)
   - **Contexto:** Analizar la efectividad de las notificaciones nos permite refinar las estrategias de marketing, mejorar las tasas de conversión y adaptar las notificaciones a las preferencias del usuario.

3. **Pregunta:** "¿Qué puntos específicos en el proceso de pago contribuyen más al abandono del carrito, y cómo pueden abordarse para mejorar las tasas de conversión?"

   - **Tipo:** Tipo 2 (Análisis Diagnóstico)
   - **Contexto:** Esta pregunta se centra en identificar los principales puntos de dolor dentro del proceso de pago que llevan al abandono del carrito. Al entender qué pasos hacen que los usuarios abandonen sus compras, se pueden hacer mejoras específicas para mejorar la experiencia general del usuario y aumentar las tasas de conversión.

4. **Pregunta:** "¿Qué tan importante es para los usuarios agregar una foto de perfil?"

   - **Tipo:** Tipo 2 (Análisis Descriptivo)
   - **Contexto:** Comprender la importancia de la personalización del perfil, como agregar una foto de perfil, puede ayudar a mejorar el compromiso del usuario y las funciones de personalización. Este conocimiento nos permite priorizar características que contribuyen a la satisfacción y retención del usuario.

---

## 2. Funcionalidades Implementadas

### Funcionalidad Usando un Sensor del Teléfono

**Personalización de Perfil Usando el Sensor de Cámara**

- **Descripción:** Los usuarios pueden personalizar sus perfiles actualizando sus fotos de perfil usando el sensor de cámara.
- **Características:**
  - Capturar o seleccionar una foto de perfil usando la cámara.
  - Actualizar y guardar la foto de perfil.
- **Tecnología Utilizada:** Sensor de cámara del dispositivo.

<img src="https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7" alt="Vista de Perfil" width="200"/>

### Funcionalidad que Responde Preguntas Tipo 2

**Funcionalidad de Carrito y Pago**

- **Descripción:** Implementa el seguimiento de datos de telemetría para analizar el comportamiento del usuario en el proceso de pago, con el objetivo de reducir las tasas de abandono del carrito.
- **Características:**
  - Rastrea interacciones del usuario durante el proceso de pago.
  - Identifica puntos donde los usuarios abandonan el carrito.
- **Propósito:** Proporciona datos para responder la pregunta de negocio sobre el abandono del carrito y mejorar las tasas de conversión.

<img src="https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2" alt="Vista del Carrito" width="200"/>

**Importancia de la Foto de Perfil**

- **Descripción:** Rastrea con qué frecuencia los usuarios agregan o actualizan sus fotos de perfil para comprender su impacto en el compromiso del usuario.
- **Características:**
  - Monitorea actualizaciones de fotos de perfil.
  - Analiza la correlación con la actividad del usuario.
- **Propósito:** Proporciona datos para responder la pregunta de negocio sobre la importancia de la personalización del perfil.

### Funcionalidad Sensible al Contexto

**Listado de Productos Basado en Ubicación**

- **Descripción:** La aplicación utiliza la ubicación del usuario y los datos de navegación para proporcionar recomendaciones de productos sensibles al contexto.
- **Características:**
  - Organiza productos basados en la proximidad a la ubicación del usuario.
  - Prioriza artículos basados en el historial de navegación reciente.
- **Tecnología Utilizada:** Sensor de ubicación del dispositivo.

<img src="https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23" alt="Vista de Lista de Productos" width="200"/>

### Funcionalidad de Característica Inteligente

**Recomendaciones Inteligentes**

- **Descripción:** Genera una lista de productos similares basados en el artículo que el usuario está viendo actualmente.
- **Características:**
  - Recomienda productos con palabras clave similares.
  - Prioriza opciones asequibles si los artículos similares son limitados.
- **Propósito:** Mejora la experiencia de compra al proporcionar recomendaciones personalizadas.

### Autenticación de Usuario y Servicios Externos

**Autenticación de Usuario Usando Firebase**

- **Descripción:** Los usuarios pueden registrarse e iniciar sesión en la aplicación de forma segura.
- **Características:**
  - Registro de usuario con correo electrónico y contraseña.
  - Funcionalidad de inicio de sesión seguro.
- **Tecnología Utilizada:** Firebase Authentication y Firestore.

**Integración de Servicios Externos**

- **Descripción:** La aplicación utiliza servicios de Firebase para autenticación, base de datos y análisis.
- **Características:**
  - Almacena datos de usuario, listados de productos y eventos analíticos.
  - Utiliza Firebase Cloud Storage para almacenar imágenes.
- **Servicios Externos:** Firebase Authentication, Firestore, Cloud Storage y Analytics.

---

## 3. Stack/Pipeline de Análisis

Para responder nuestras preguntas de negocio, hemos diseñado un pipeline de análisis usando eventos de Firebase.

### Resumen

El stack de análisis de Ecostyle aprovecha principalmente Firebase Analytics para recopilar, analizar y reportar interacciones de usuarios dentro de la aplicación.

### Pasos del Pipeline

1. **Seguimiento de Eventos:**

   - **Eventos de Sesión:** Rastrea cuándo los usuarios inician y cierran sesión para calcular la duración de las sesiones.
   - **Eventos de Notificación:** Rastrea cuándo se envían, reciben y se interactúa con las notificaciones.
   - **Eventos de Pago:** Rastrea interacciones del usuario durante el proceso de pago.
   - **Actualizaciones de Foto de Perfil:** Rastrea con qué frecuencia los usuarios agregan o actualizan sus fotos de perfil.

2. **Almacenamiento de Datos:**

   - Los eventos se almacenan en **Firebase Firestore** y **Firebase Analytics**.

3. **Procesamiento de Datos:**

   - Utiliza las herramientas analíticas de Firebase para agregar y procesar datos.
   - Analiza las duraciones de las sesiones para determinar los días de mayor actividad.
   - Evalúa la efectividad de las notificaciones correlacionando interacciones con eventos de compra.
   - Identifica pasos en el proceso de pago donde los usuarios abandonan sus carritos.
   - Evalúa la importancia de agregar foto de perfil analizando métricas de compromiso del usuario.

4. **Reportes:**

   - Genera informes y paneles dentro de Firebase Analytics.
   - Visualiza datos para extraer insights accionables.

### Diagrama del Pipeline de Análisis

<img src="https://github.com/user-attachments/assets/a8d7bb6c-8a87-44e6-a8a6-acdccf085549" alt="Diagrama del Pipeline de Análisis" width="400"/>

---

## 4. Descripción de la Arquitectura

### Diagramas Arquitectónicos, Patrones y Tácticas

Nuestra aplicación está construida utilizando el patrón arquitectónico **Model-View-ViewModel (MVVM)**, junto con el patrón de diseño **Repositorio** para la gestión de datos.

#### Patrón Arquitectónico MVVM

1. **Modelo:**

   - Gestiona los datos y la lógica de negocio.
   - Representa estructuras de datos e interactúa con fuentes de datos como Firebase Firestore.

2. **Vista:**

   - Representa los componentes de interfaz de usuario que muestran datos y capturan la entrada del usuario.
   - Incluye pantallas como Inicio de Sesión, Registro, Perfil, Lista de Productos, etc.

3. **ViewModel:**

   - Actúa como intermediario entre el Modelo y la Vista.
   - Maneja la presentación de datos y la lógica de la interfaz de usuario sin mantener referencias a la Vista.

#### Patrones y Tácticas

1. **Patrón MVVM:**

   - **Separación de Responsabilidades:** Desacopla la interfaz de usuario de la lógica de negocio.
   - **Mantenibilidad y Escalabilidad:** Facilita la gestión y extensión de la aplicación.
   - **Testeabilidad:** Los ViewModels pueden ser probados de forma independiente.

2. **Patrón de Repositorio:**

   - Proporciona una API centralizada para el acceso a datos.
   - Abstrae la capa de datos, facilitando el intercambio de fuentes de datos.

3. **Patrón Observador:**

   - Permite que los componentes de la interfaz de usuario reaccionen a cambios de datos mediante LiveData u otros mecanismos similares.

4. **Inyección de Dependencias:**

   - Promueve el desacoplamiento proporcionando dependencias desde fuentes externas.

#### Diagramas Arquitectónicos

##### Diagrama de Arquitectura de Alto Nivel

<img src="path_to_high_level_architecture_diagram.png" alt="Diagrama de Arquitectura de Alto Nivel" width="400"/>

##### Diagrama de Estructura MVVM

<img src="https://github.com/user-attachments/assets/a45b7ea3-4d3b-440a-90be-5ec111312b35" alt="Diagrama de Estructura MVVM" width="400"/>

---

## 5. Justificación de las Decisiones de Diseño Arquitectónico

### Patrón MVVM

Elegimos el patrón arquitectónico **MVVM** debido a sus numerosas ventajas:

1. **Separación de Responsabilidades:**

   - **Desacoplamiento de Componentes:** Permite el desarrollo independiente de la interfaz de usuario y la lógica de negocio.
   - **Mantenibilidad:** Facilita actualizaciones y mantenimiento más sencillos.

2. **Mejora de la Testeabilidad:**

   - **Pruebas Unitarias:** Permite probar los ViewModels sin dependencias de la interfaz de usuario.
   - **Mocking de Dependencias:** Simplifica las pruebas al permitir un fácil mocking.

3. **Soporte de Enlace de Datos:**

   - **Actualizaciones Reactivas de la Interfaz de Usuario:** Actualiza automáticamente la interfaz de usuario cuando cambian los datos.
   - **Código Repetitivo Reducido:** Minimiza el código repetitivo para actualizaciones de la interfaz de usuario.

4. **Escalabilidad:**

   - **Desarrollo Modular:** Soporta la adición de nuevas características con impacto mínimo.
   - **Colaboración en Equipo:** Permite que diferentes miembros del equipo trabajen simultáneamente en Modelos, Vistas y ViewModels.

5. **Soporte de Comunidad y Framework:**

   - Se alinea con los Componentes de Arquitectura de Android y cuenta con un fuerte respaldo de la comunidad.

### Patrón de Repositorio

- **Abstracción y Flexibilidad de Datos:**

  - Centraliza el acceso a datos y permite el intercambio fácil de fuentes de datos.
  - Simplifica la gestión de datos y promueve la reutilización de código.

### Servicios de Firebase

- **Datos en Tiempo Real y Escalabilidad:**

  - Proporciona sincronización en tiempo real de datos.
  - Se escala automáticamente con las necesidades de la aplicación.

- **Suite Integral:**

  - Ofrece servicios de autenticación, base de datos, almacenamiento y análisis.
  - Reduce el tiempo de desarrollo al manejar servicios backend.

### Uso de Sensores

- **Sensor de Cámara:**

  - Mejora el compromiso del usuario a través de perfiles personalizados.

- **Sensor de Ubicación:**

  - Permite características sensibles al contexto para una experiencia de usuario personalizada.

### Características Inteligentes y Notificaciones

- **Compromiso del Usuario:**

  - Las recomendaciones y notificaciones personalizadas aumentan la interacción del usuario.
  - Proporciona datos para analizar el comportamiento del usuario y mejorar las características.

### Autenticación de Usuario y Seguridad

- **Acceso Seguro:**

  - Protege los datos del usuario y asegura que solo usuarios autenticados puedan acceder a ciertas funciones.

- **Experiencia Personalizada:**

  - Permite a los usuarios tener perfiles y preferencias personalizados.

---

## 6. Implementación del Diseño Arquitectónico Propuesto

Esta sección describe los componentes del patrón de diseño MVVM utilizados en la aplicación, destacando sus roles y responsabilidades.

### Vistas

- **Vista de Perfil:**

  - Gestiona la interfaz de usuario para el perfil del usuario.
  - Permite a los usuarios actualizar su foto de perfil usando el sensor de cámara.

- **Vista de Lista de Productos:**

  - Muestra una lista de productos disponibles.
  - Permite a los usuarios agregar productos al carrito.

- **Vista de Carrito de Compras:**

  - Muestra el contenido del carrito de compras del usuario.
  - Permite a los usuarios proceder al pago.

- **Vista de Detalle de Producto:**

  - Muestra información detallada sobre un producto seleccionado.
  - Proporciona recomendaciones inteligentes para productos similares.

### ViewModels

- **ViewModel de Perfil:**

  - Maneja la presentación de datos y la lógica para la Vista de Perfil.
  - Interactúa con el Modelo para actualizar la información del usuario.

- **ViewModel de Lista de Productos:**

  - Gestiona los datos para la Vista de Lista de Productos.
  - Recupera datos de productos del Repositorio.

- **ViewModel de Carrito de Compras:**

  - Gestiona los datos y la lógica para la Vista de Carrito de Compras.
  - Maneja la adición y eliminación de artículos del carrito.

- **ViewModel de Detalle de Producto:**

  - Gestiona datos para la Vista de Detalle de Producto.
  - Obtiene recomendaciones para productos similares.

### Modelos

- **Modelo de Producto:**

  - Representa la estructura de datos para los productos.
  - Contiene propiedades del producto como nombre, precio, descripción, etc.

- **Modelo de Usuario:**

  - Representa los datos del usuario.
  - Contiene propiedades del usuario como nombre, correo electrónico, foto de perfil, etc.

### Repositorio

- **Repositorio de Productos:**

  - Proporciona métodos de acceso a datos para los productos.
  - Abstrae la recuperación de datos de Firebase Firestore.

- **Repositorio de Usuario:**

  - Gestiona el acceso a datos para la información del usuario.
  - Maneja interacciones con Firebase Authentication y Firestore.

---

## 7. Implementación de las Preguntas de Negocio

### Pregunta de Negocio 1: ¿En qué día de la semana los usuarios registran más horas en la aplicación?

- **Implementación:**

  - **Seguimiento de Eventos:** Implementado en la Vista de Inicio de Sesión.
  - **Recopilación de Datos:** Registra eventos de inicio y cierre de sesión con marcas de tiempo.
  - **Análisis:** Utiliza Firebase Analytics para agregar duraciones de sesión por día.

### Pregunta de Negocio 2: ¿Con qué frecuencia las notificaciones conducen directamente a una compra, y qué factores influyen en si los usuarios actúan sobre ellas?

- **Implementación:**

  - **Seguimiento de Notificaciones:** Implementado en el Servicio de Notificaciones.
  - **Seguimiento de Eventos:** Registra cuándo se envían notificaciones y cuándo los usuarios interactúan con ellas.
  - **Seguimiento de Compras:** Correlaciona interacciones de notificaciones con eventos de compra subsecuentes.

### Pregunta de Negocio 3: ¿Qué puntos específicos en el proceso de pago contribuyen más al abandono del carrito, y cómo pueden abordarse para mejorar las tasas de conversión?

- **Implementación:**

  - **Seguimiento del Proceso de Pago:** Implementado en la Vista del Carrito.
  - **Recopilación de Datos:** Rastrea interacciones del usuario durante el proceso de pago.
  - **Análisis:** Identifica pasos donde los usuarios abandonan el carrito, permitiendo mejoras específicas.

### Pregunta de Negocio 4: ¿Qué tan importante es para los usuarios agregar una foto de perfil?

- **Implementación:**

  - **Seguimiento de Foto de Perfil:** Implementado en la Vista de Perfil.
  - **Recopilación de Datos:** Registra la frecuencia de adiciones o actualizaciones de fotos de perfil.
  - **Análisis:** Correlaciona actualizaciones de foto de perfil con métricas de compromiso del usuario como duración de sesión y frecuencia de actividad.

---

## 8. Marcadores de Posición para Imágenes y Diagramas

Por favor, reemplace los marcadores a continuación con las imágenes y diagramas reales.

### Captura de Pantalla de la Vista de Perfil

<img src="https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7" alt="Vista de Perfil" width="200"/>

### Captura de Pantalla de la Vista de Lista de Productos

<img src="https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23" alt="Vista de Lista de Productos" width="200"/>

### Captura de Pantalla de la Vista de Carrito de Compras

<img src="https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2" alt="Vista del Carrito" width="200"/>

### Proceso de Pago

<img src="https://github.com/user-attachments/assets/d60666d1-1160-4089-8f99-8eae79d1a1aa" alt="Proceso de Pago" width="200"/>

### Captura de Pantalla de la Vista de Detalle de Producto

<img src="https://github.com/user-attachments/assets/d146a867-2610-4a0c-99c6-8319ec3f1168" alt="Vista de Detalle de Producto" width="200"/>

### Captura de Pantalla de la Barra de Navegación

<img src="https://github.com/user-attachments/assets/4d7e8c78-b72e-4246-8bf6-f1351c79d633" alt="Barra de Navegación" width="200"/>

### Notificación de Abandono de Carrito

<img src="https://github.com/user-attachments/assets/875c0e5b-76d4-4456-8a80-60086441a0e3" alt="Notificación de Abandono de Carrito" width="200"/>

### Notificación de Marketing

<img src="https://github.com/user-attachments/assets/d7103b93-4264-4617-938c-9a640ed58228" alt="Notificación de Marketing" width="200"/>

### Diagrama de Estructura MVVM

<img src="https://github.com/user-attachments/assets/a45b7ea3-4d3b-440a-90be-5ec111312b35" alt="Diagrama de Estructura MVVM" width="400"/>

### Diagrama del Pipeline de Análisis

<img src="https://github.com/user-attachments/assets/a8d7bb6c-8a87-44e6-a8a6-acdccf085549" alt="Diagrama del Pipeline de Análisis" width="400"/>

### Captura de Pantalla del Informe Analítico

<img src="https://github.com/user-attachments/assets/eddcfe7c-c872-4896-bf78-c4ae77b2a1de" alt="Informe Analítico 1" width="400"/>
<img src="https://github.com/user-attachments/assets/05f55fb2-dc0b-41ca-9f7e-2b53a99ee333" alt="Informe Analítico 2" width="400"/>

---

## 9. Conclusión

Esta documentación proporciona una visión general integral de las características y decisiones arquitectónicas realizadas durante el Sprint 2 para la aplicación Ecostyle. Al implementar estas funcionalidades y utilizar patrones arquitectónicos robustos como MVVM, buscamos entregar una aplicación de alta calidad, mantenible y escalable que satisfaga las necesidades de los usuarios y los objetivos del negocio.
# Estrategia de testing
## End-to-End (E2E) Testing:  

Usado para validar flujos completos de usuario en la interfaz.

Ejemplos:
En marathons.spec.ts:

Navegación a la página principal (/).

Filtrado de maratones por término de búsqueda ("Boston").

Apertura y verificacion del formulario de añadir maratón.


En marathon-form.spec.ts:

Interacción con el formulario.


Herramientas:

Playwright simula acciones de usuario (click(), fill(), navigate()).


## API Testing
Ek objtivoe es verificar el comportamiento del backend (REST API).

En api.spec.ts:

CRUD completo de maratones (GET, POST, PUT, DELETE).

Validación de respuestas HTTP (códigos 200, 201, 500).

Estructura de datos (presencia de propiedades como _id, name).

Herramientas:

Playwright's request para llamadas HTTP directas.

## Component Testing
 Probar componentes UI de forma aislada (ejemplo: formulario).

Ejemplos (en marathon-form.spec.ts):

Renderizado de campos del formulario.

Validación de campos requeridos.

Comportamiento de limpieza de errores al editar.

Pruebas de Funcionalidad: 
Validan que las features funcionen como se espera:

Ejemplo: Añadir un maratón (POST).

Pruebas de Validación: 
Enfocadas en reglas de negocio:

Ejemplo: Mensajes de error con campos vacíos.

Pruebas de Integración: 
Verifican la comunicación entre frontend y backend:

Ejemplo: Envío del formulario → Creación en API → Actualización de la lista.

Pruebas de Robustez:

Ejemplo: Eliminar un maratón y verificar que no se puede recuperar (status 500).

# Suposiciones

Basandonos en la naturaleza sencilla de la entrega, decidimos no hacer suposiciones. Esta decisión nos llevó a realizar una simplificación del análisis, cumpliendo estrictamente al contexto proporcionado y conocido. En coherencia con este planteamiento, adoptamos la postura  de abstenernos de formular o incorporar supuestos adicionales, priorizando así el trabajo con los elementos disponibles y evitando especulaciones que pudieran introducir complejidades.

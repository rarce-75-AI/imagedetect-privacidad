# Evaluación de ubicación y texto propuesto para ITO PRO

Fecha: 3 de diciembre de 2026. Continuación de los hallazgos del informe existente; no se repitió la auditoría de código. Evaluación documental completada con límites explícitos; validación del artefacto activo y declaraciones de Console pendientes.

## Decisión recomendada

**ITO PRO: mantener la georreferenciación como función y preparar una futura adaptación a acceso puntual mediante el botón de ubicación cuando corresponda por plataforma y política. No existe evidencia suficiente para justificar acceso preciso persistente como excepción.** No se modificó la aplicación ni se solicitó prórroga.

El argumento a favor de precisión es que una inspección puede necesitar distinguir puntos concretos dentro de una obra; una ubicación aproximada puede ser insuficiente. El argumento en contra de conservar el permiso preciso persistente es que el flujo auditado obtiene una coordenada por acción del usuario y termina: necesitar precisión no demuestra necesitar persistencia. No se observó una función de navegación o seguimiento continuo en ese flujo.

## Requisitos que deben aplicarse

La política de alcance mínimo entra en aplicación el 27 de enero de 2027. La guía distingue la declaración para las apps que piden `ACCESS_FINE_LOCATION` de la exigencia del botón para casos puntuales al orientar Android 17/API37+. No suponer exención de la declaración por orientar API36. La guía anuncia disponibilidad del formulario en diciembre de 2026; su presencia en esta cuenta no se comprobó.

Para API37+, el caso puntual favorece el botón y su declaración de alcance. El acceso aproximado sigue siendo la opción cuando alcanza para la función. No se presume aprobación de una justificación de acceso persistente.

Fuentes:
- [Política de permisos](https://support.google.com/googleplay/android-developer/answer/16909972?hl=en).
- [Guía de ubicación en primer plano y formulario](https://support.google.com/googleplay/android-developer/answer/17033915).
- [Documentación técnica del botón](https://developer.android.com/guide/topics/permissions/private-alternatives/location-button).

## Matriz por aplicación

| Aplicación / referencia ya revisada | Permisos conocidos | Necesidad y alternativa | Estado / acción |
|---|---|---|---|
| ITO PRO, build 77 | FINE y COARSE directos; BACKGROUND no declarado en la fuente | Precisión potencial para evidencia; captura puntual favorece botón. La app admite permiso aproximado. | Evaluación documental completada. Verificar manifiesto fusionado, targetSdk activo y formulario. Adaptación de código REQUIERE AUTORIZACIÓN. |
| ImageDetect, beta 119 | Sin permisos directos de ubicación en manifiesto, igual al de referencia main | No se identificó necesidad GPS para galería/OCR/edición | No añadir permisos. Si aparecen por SDK en manifiesto final, identificar origen y proponer eliminación futura si no existe función necesaria. |
| Mis Finanzas V95 | Sin uso de ubicación identificado en los flujos seleccionados; manifiesto generado/fusionado pendiente | No se identificó necesidad GPS para finanzas/OCR/voz | No declarar ubicación precisa por inferencia. Confirmar V01/V03 antes de responder por el paquete completo. |
| Calculadora de Obra, 0.5.4 / código 18 | Sin permisos directos de ubicación en manifiesto fuente | No se identificó función que la requiera en el material revisado | Validación transitiva pendiente. No añadir ubicación para presupuestos. |
| Generador eléctrico | Fuente no identificada entre repositorios accesibles | Indeterminada | No puede concluirse cumplimiento ni recomendar retirada concreta sin manifiesto. |
| Portal Finanzas | Aplicación web en referencia existente | Permisos Android no aplican a esa referencia; geolocalización web sin verificar | Si existe envoltorio Android distinto, evaluar su manifiesto separado. |
| KIMORA institucional | Fuente no recuperada | Indeterminada; especial cuidado por datos de menores | Pendiente, no certificar ausencia de permisos. |
| KIMORA Intelligence | Prototipo no recuperado | Indeterminada | Pendiente, no atribuir permisos de otra app. |

## Respuesta preparada: función que utiliza ubicación precisa en ITO PRO

> ITO PRO permite que el inspector registre, mediante una acción explícita, la ubicación de una observación técnica de obra. Se guardan latitud, longitud, exactitud y fecha con la observación para incorporarlas a los informes seleccionados por el usuario. El flujo examinado obtiene una ubicación puntual y finaliza al obtenerla, al cancelar o tras el tiempo de espera. No se utiliza ese flujo para navegación ni seguimiento continuo.

Seleccionar el caso equivalente a **etiquetado de ubicación por el usuario** si describe el formulario real. Si Console exige «Otro» para inspección profesional, usar ese caso y mantener el mismo texto factual. No elegir seguimiento continuo para forzar una justificación.

## Respuesta a «¿Por qué no basta ubicación aproximada?»

> Cuando se requiere identificar un punto concreto de inspección dentro de una obra, una ubicación aproximada puede no ofrecer la exactitud necesaria para esa evidencia. La aplicación permite que el usuario rechace la precisión y guarde una observación con las limitaciones correspondientes. Debe comprobarse la exigencia real de exactitud de la función y su descripción publicada.

Este texto explica la necesidad de precisión en algunos registros; no justifica acceso preciso persistente.

## Respuesta a «¿Por qué no basta el botón de ubicación?»

**No hay una justificación sustentada para responder que es insuficiente.** La evidencia disponible describe una solicitud puntual compatible conceptualmente con un mecanismo de sesión. No enviar una respuesta ficticia ni afirmar que la funcionalidad profesional basta como excepción.

Para adoptar el botón en una actualización futura, verificar SDK/AndroidX vigentes, integrar la UI documentada, permisos de botón y el indicador `onlyForLocationButton` cuando toda la precisión se obtenga por ese medio. La documentación técnica contempla compatibilidad con versiones anteriores. Esto es una recomendación, no código implementado ni plan de compilación autorizado.

## Comprobaciones pendientes antes de cerrar ubicación

- Confirmar targetSdk y permisos efectivos de todos los artefactos activos.
- Verificar que las solicitudes cesan al abandonar la pantalla o pasar la app a segundo plano; un temporizador de 30 segundos no demuestra por sí solo ese comportamiento.
- Separar GPS local de ubicación aproximada derivada por Analytics y de coordenadas incluidas en informes compartidos.
- Confirmar formulario y requisitos que se muestran en la cuenta; guardar solo respuestas respaldadas. No solicitar prórroga.
- Registrar evidencia funcional con datos de prueba, sin publicar coordenadas, fotografías privadas ni proyectos reales.

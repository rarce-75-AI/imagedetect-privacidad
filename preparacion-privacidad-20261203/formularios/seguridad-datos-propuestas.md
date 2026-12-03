# Respuestas propuestas para Seguridad de los datos

Preparación: 3 de diciembre de 2026. No son respuestas guardadas en Console ni una certificación del artefacto activo. Los IDs V01–V09 se resuelven en `verificaciones-pendientes.json`. Los nombres exactos de las opciones deben cotejarse con el formulario que muestre Play Console; no es un archivo de importación oficial.

## Reglas para completar sin repetir la auditoría

Usar el informe existente y los commits aquí indicados. Primero identificar TODOS los artefactos activos del paquete en producción, pruebas abiertas y cerradas; incluir diferencias entre ellos. Una compilación exitosa o el nombre de un APK no prueban distribución. No tomar DEV como referencia única de la edición oficial.

Un permiso de Android, tratamiento local y recopilación para Seguridad de los datos son conceptos diferentes. No declarar envío de contenido solo por acceso local. La actividad de los SDK y la validación de compras sí se evalúan como flujos externos. La excepción de proveedor de servicios puede excluir una transferencia de «compartición», sin eliminar su condición de «recopilación».

## Preguntas generales

| Campo | Respuesta propuesta | Condición antes de guardar |
|---|---|---|
| ¿La app recopila o comparte alguno de los tipos de datos requeridos? | SÍ | Hay flujos externos de compras/licencias y SDK. Confirmar la unión de todos los artefactos activos del paquete. No responder «No» por procesamiento local del contenido. |
| ¿Todos los datos de usuario recopilados se cifran en tránsito? | SÍ PROPUESTO; NO CONFIRMADO | Endpoints propios auditados HTTPS y SDK documentados. Requiere inventario completo del artefacto distribuido y revisión de todas las rutas de salida. No es una afirmación de cifrado local ni de extremo a extremo. |
| ¿Se ofrece un mecanismo para solicitar eliminación de datos? | PENDIENTE VERIFICACIÓN OPERATIVA | Se preparó contacto en las políticas. Probar recepción, identidad, categorías, conservación y supresión real antes de marcar «Sí». |
| ¿Existe revisión de seguridad independiente? | NO ACREDITADA | No existe evidencia de una revisión independiente reconocida. No marcar esta opción. |
| ¿Datos compartidos con terceros? | NO CERRAR CON UN «SÍ» O «NO» GLOBAL | Decidir por categoría y destinatario. Los proveedores que actúan por cuenta del desarrollador y acciones expresas del usuario pueden acogerse a excepciones; la recopilación por SDK igualmente cuenta. |
| ¿Datos procesados de forma efímera? | NO APLICAR POR DEFECTO | Los datos locales quedan fuera de recopilación si nunca salen. Licencias y compras almacenadas no son efímeras. Retención de audio, SDK y logs pendiente. |
| ¿Recopilación opcional u obligatoria? | POR CATEGORÍA | La compra puede ser opcional; el SDK automático puede no serlo. ITO requiere cuenta para acceso autenticado. No declarar opcional solo porque Android muestra un permiso. |
| ¿Audiencia infantil / compromiso con Familias? | VERIFICAR FICHA Y AUDIENCIA ACTIVA | No se verificó este formulario en Console. No inferir la audiencia de la edad del desarrollador ni de las fotografías analizadas. |

## Mis Finanzas — cl.rarce.finanzashogar

Referencia técnica: V95 / 1.2.95. Commit: `4544374f398457e2c82e08ada54b5f2bccd74882`. [Fuentes](https://github.com/rarce-75-AI/Mis_Gastos_Chile/tree/4544374f398457e2c82e08ada54b5f2bccd74882). Versión distribuida: **SIN VERIFICAR**. URL pública de política: **SIN VERIFICAR**. Copia HTML preparada: `politicas/privacidad-mis-finanzas.html`.

| Categoría del formulario | Recopilación propuesta | Finalidad | Opcional/obligatorio | Efímero | Compartición | Evidencia y verificación pendiente |
|---|---|---|---|---|---|---|
| Información financiera / Historial de compras | SI | Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | Opcional para PRO; verificar comportamiento de consulta al iniciar | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | purchaseToken enviado al backend y validado con Google Play; no es número de tarjeta. Pendiente: V01, V03, V04. |
| Identificadores de dispositivo u otros | SI | Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento; Analítica | VERIFICAR; identificador de tester opcional, telemetría del SDK puede ser automática | No | VERIFICAR_EXCEPCION_PROVEEDOR | Código de acceso de prueba más ID de instalación; ML Kit documenta IDs de instalación. Pendiente: V01, V03, V04. |
| Información y rendimiento de la app / Diagnósticos u otros datos de rendimiento | SI_PROPUESTO | Analítica | VERIFICAR configuración y versión de ML Kit | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | ML Kit documenta métricas y errores. Seleccionar subtipos que realmente correspondan; no asumir Crashlytics. Pendiente: V01, V03. |
| Actividad en la app / Interacciones con aplicaciones | VERIFICAR | Analítica | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR | Eventos técnicos de ML Kit no se deben equiparar automáticamente a eventos de navegación de la aplicación. Pendiente: V03. |
| Información financiera / Otra información financiera | NO_EN_FLUJOS_LOCALES | Funcionalidad de la aplicación | Registros manuales e importación opcionales | SIN VERIFICAR / no aplicable si solo local | NO si solo local; compartir/exportar por elección exige revisar excepción | Movimientos, cartolas importadas y metadatos bancarios se procesan y guardan localmente en los flujos auditados. Pendiente: V01, V03, V05. |
| Fotos y vídeos / Fotos; Archivos y documentos | NO_EN_FLUJOS_LOCALES | Funcionalidad de la aplicación | Opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_ACCION_USUARIO | Adjuntos y OCR locales. El servidor de licencias no recibe el comprobante por ese flujo. Pendiente: V01, V03, V05. |
| Archivos de audio / Grabaciones de voz u otros sonidos | VERIFICAR | Funcionalidad de la aplicación | Opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_SERVICIO_DE_VOZ | Android recibe la acción de reconocimiento; la app recibe texto y no graba audio. Determinar tratamiento del proveedor y alcance de las excepciones de transferencia antes de seleccionar. Pendiente: V01, V06. |
| Información personal / Nombre, correo, ID de usuario | VERIFICAR | Gestión de la cuenta | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR | No se identificó inicio de sesión propio en los flujos revisados. No añadir correo como dato recopilado en la app solo porque existe un canal de soporte. Pendiente: V01, V03. |
| Ubicación precisa o aproximada | NO_POR_FUNCION_GPS_AUDITADA | No aplicable si no hay recopilación | No aplicable al flujo financiero | SIN VERIFICAR / no aplicable si solo local | NO_POR_FUNCION_GPS_AUDITADA | No uso GPS identificado en fuentes seleccionadas. El manifiesto final y el resto de SDK pueden cambiar la respuesta. Pendiente: V01, V03. |

**Cuenta y eliminación:** No identificado en flujos revisados; verificar artefacto activo y Console. No completar una declaración de cuenta inexistente sin verificar la experiencia oficial.

## ImageDetect — cl.limpiagaleria

Referencia técnica: beta 119 (main auditado declaraba beta 98). Commit: `a2a3df18508cfaf19e841105cf141f84e4b39829`. [Fuentes](https://github.com/rarce-75-AI/Limpia_Galeria/tree/a2a3df18508cfaf19e841105cf141f84e4b39829). Versión distribuida: **SIN VERIFICAR**. URL pública de política: **SIN VERIFICAR**. Copia HTML preparada: `politicas/privacidad-imagedetect.html`.

| Categoría del formulario | Recopilación propuesta | Finalidad | Opcional/obligatorio | Efímero | Compartición | Evidencia y verificación pendiente |
|---|---|---|---|---|---|---|
| Información financiera / Historial de compras | SI | Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | Opcional para PRO | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | Token PRO enviado a verificación de KIMORA y consulta a Google Play. Pendiente: V01, V03, V04. |
| Identificadores de dispositivo u otros | SI | Analítica; Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | VERIFICAR; testers opcionales, SDK puede ser automático | No | VERIFICAR_EXCEPCION_PROVEEDOR | Identificador de instalación de acceso temporal y datos técnicos de ML Kit. Pendiente: V01, V03, V04. |
| Información y rendimiento de la app / Diagnósticos u otros datos de rendimiento | SI_PROPUESTO | Analítica | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | ML Kit: métricas técnicas y códigos de error; confirmar subtipos y SDK resueltos. Pendiente: V01, V03. |
| Actividad en la app / Interacciones con aplicaciones | VERIFICAR | Analítica | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR | Distinguir eventos técnicos de ML Kit de seguimiento de interacciones de usuario. Pendiente: V03. |
| Fotos y vídeos / Fotos | NO_EN_ANALISIS_LOCAL | Funcionalidad de la aplicación | Permiso de acceso opcional; necesario para analizar imágenes autorizadas | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_ACCION_USUARIO | OCR, detección facial y edición descritos son locales. Compartir imagen es una acción elegida por el usuario; verificar su implementación completa. Pendiente: V01, V03, V05. |
| Fotos y vídeos / Vídeos | NO_EN_REFERENCIA_AUDITADA | No aplicable si no hay recopilación | No aplicable | SIN VERIFICAR / no aplicable si solo local | NO_EN_REFERENCIA_AUDITADA | Manifiesto fuente sin READ_MEDIA_VIDEO. No atribuir análisis de vídeos por compartir nombre de grupo de permisos. Pendiente: V01, V03. |
| Información financiera / Otra información financiera; Archivos y documentos | NO_EN_ANALISIS_LOCAL | Funcionalidad de la aplicación | Opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_ACCION_USUARIO | Texto de comprobantes, clasificación y correcciones locales; no se envían por verificación PRO. Pendiente: V01, V03, V05. |
| Información personal / Datos biométricos u otra información personal | NO_POR_DETECCION_FACIAL | Funcionalidad de la aplicación | Opcional | SIN VERIFICAR / no aplicable si solo local | NO_POR_DETECCION_FACIAL | ML Kit detecta puntos faciales; no identifica personas. BiometricPrompt devuelve resultado del sistema, no plantillas. No declarar almacenamiento de huellas sin evidencia. Pendiente: V01, V03. |
| Ubicación precisa o aproximada | NO_POR_PERMISO_GPS | No aplicable si no hay recopilación | No aplicable | SIN VERIFICAR / no aplicable si solo local | NO_POR_PERMISO_GPS | Sin permiso directo de ubicación en el manifiesto revisado. Confirmar manifiesto fusionado y datos derivados de SDK antes de cerrar. Pendiente: V01, V03. |

**Cuenta y eliminación:** No identificado en flujos revisados; código de tester no equivale automáticamente a cuenta. No completar una declaración de cuenta inexistente sin verificar la experiencia oficial.

## ITO PRO — cl.itopro.app

Referencia técnica: build 77 / versionName 1.0.0 en fuentes. Commit: `db055f277e98c63baf95ff9993a505b3b7d6904f`. [Fuentes](https://github.com/rarce-75-AI/ITO_PRO/tree/db055f277e98c63baf95ff9993a505b3b7d6904f). Versión distribuida: **SIN VERIFICAR**. URL pública de política: **SIN VERIFICAR**. Copia HTML preparada: `politicas/privacidad-ito-pro.html`.

| Categoría del formulario | Recopilación propuesta | Finalidad | Opcional/obligatorio | Efímero | Compartición | Evidencia y verificación pendiente |
|---|---|---|---|---|---|---|
| Información personal / Correo electrónico; ID de usuario | SI | Gestión de la cuenta; Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | Obligatorio para acceso autenticado | No | VERIFICAR_EXCEPCION_PROVEEDOR | Google Sign-In y Firebase Auth; UID asociado a licencia y autorizaciones. Pendiente: V01, V03, V04. |
| Información personal / Nombre | SI_SI_GOOGLE_LO_PROPORCIONA | Gestión de la cuenta | VERIFICAR necesidad y campos efectivos | No | VERIFICAR_EXCEPCION_PROVEEDOR | Perfil básico del proveedor; confirmar los campos recibidos y retenidos. Pendiente: V01, V03. |
| Información financiera / Historial de compras | SI | Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | Opcional para suscripción | No | VERIFICAR_EXCEPCION_PROVEEDOR | Token de suscripción y vigencia asociados al UID; subscriptionToken en código servidor. Pendiente: V01, V03, V04. |
| Identificadores de dispositivo u otros | SI_PROPUESTO | Analítica; Funcionalidad de la aplicación; Prevención de fraudes, seguridad y cumplimiento | VERIFICAR ajustes de Analytics, Auth y App Check | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | SDK de Analytics, autenticación e integridad. Un token no se clasifica automáticamente igual que todo ID de hardware. Pendiente: V01, V03, V07. |
| Actividad en la app / Interacciones con aplicaciones | SI_PROPUESTO | Analítica | VERIFICAR opción real de rechazo o consentimiento | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | Analytics incorporado y sin desactivación constatada en el informe; confirmar configuración del binario. Pendiente: V01, V03, V07. |
| Información y rendimiento de la app / Diagnósticos u otros datos de rendimiento | VERIFICAR | Analítica; Prevención de fraudes, seguridad y cumplimiento | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | No confundir la dependencia Analytics con Crashlytics. Confirmar cuáles SDK envían qué subtipos. Pendiente: V03, V07. |
| Ubicación aproximada | VERIFICAR_ANALYTICS | Analítica | VERIFICAR | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_PROVEEDOR | Analytics puede derivar geografía de datos de red. Es distinta de las coordenadas locales de inspección. Pendiente: V03, V07. |
| Ubicación precisa | NO_EN_GPS_LOCAL_DESCRITO | Funcionalidad de la aplicación | Opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_ACCION_USUARIO | GPS se guarda localmente e integra informes. Permiso de ubicación y recopilación fuera del equipo son preguntas diferentes. Pendiente: V01, V03, V05, V08. |
| Fotos; Archivos y documentos; Otra información personal de clientes y profesionales | NO_EN_ARCHIVOS_LOCALES_DESCRITOS | Funcionalidad de la aplicación | Contenido opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_EXCEPCION_ACCION_USUARIO | Obras, fotos e informes locales; exportación y compartición por elección. Separar nombre/correo de la cuenta enviados por Auth. Pendiente: V01, V03, V05. |
| Archivos de audio | NO_EN_FLUJO_PROPIO_IDENTIFICADO | No aplicable si no hay recopilación | Dictado del teclado/proveedor opcional | SIN VERIFICAR / no aplicable si solo local | VERIFICAR_SI_EXISTE_FLUJO_PROPIO | No se encontró flujo de grabación propio en la referencia del informe. No extrapolar el de Mis Finanzas a ITO. Pendiente: V01, V03. |

**Cuenta y eliminación:** Google/Firebase Auth; verificar formulario de eliminación de cuenta. La URL candidata de eliminación es https://kimora.cl/eliminar-cuenta-ito-pro.html; falta comprobar HTTPS, acceso público y funcionamiento. No marcarla como verificada.

## Texto propuesto para acceso a la aplicación durante revisión

**Mis Finanzas e ImageDetect:** comprobar si la experiencia base permite acceso sin cuenta y si PRO requiere compra o un acceso de revisión ya existente. Si corresponde, documentar los pasos reales y el alcance del acceso existente. No crear ni publicar códigos o credenciales en este paquete.

**ITO PRO:** indicar que requiere inicio de sesión con Google y que la revisión necesita una cuenta autorizada y acceso vigente. Recuperar las instrucciones y el mecanismo de revisión ya configurados, comprobarlos y guardarlos solo en el apartado privado de Console. No se generaron ni modificaron accesos, licencias ni cuentas.

## Información que NO debe afirmarse

No afirmar «no recopila datos» ni «todo permanece en el teléfono» para estas tres aplicaciones. No afirmar que se suben fotos, cartolas o coordenadas por un flujo que solo es local. No marcar «todos los datos cifrados» sin inventario completo. No declarar borrado automático remoto o plazos concretos de conservación no comprobados. No convertir las celdas pendientes en respuestas negativas para cerrar el formulario.

## Fuentes oficiales

- https://support.google.com/googleplay/android-developer/answer/10787469?hl=en
- https://developers.google.com/ml-kit/android-data-disclosure
- https://firebase.google.com/docs/android/play-data-disclosure
- https://support.google.com/googleplay/android-developer/answer/16909972?hl=en

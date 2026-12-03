# Paquete preparado de privacidad KIMORA — 3 de diciembre de 2026

Este es el trabajo de implementación documental posterior al informe de auditoría parcial existente. Contiene archivos nuevos preparados para revisión y posterior integración. No es otro informe de los mismos resultados.

## Entrega y estado

- Tres HTML completos: Mis Finanzas, ImageDetect e ITO PRO.
- Respuestas propuestas por aplicación/categoría en Markdown y JSON.
- Evaluación de ubicación y respuestas propuestas de ITO PRO.
- Lista estructurada de verificaciones pendientes y plantilla para registrar versiones realmente distribuidas.
- Validación estática del paquete.

**NO PUBLICADO. No se guardaron formularios en Play Console. No se modificaron aplicaciones, licencias, funciones, datos de producción, DNS, Cloudflare, correo ni precios. No se iniciaron compilaciones.**

Se preparó en una rama aislada del repositorio documental de privacidad, exclusivamente por API remota. No se usaron comandos, procesos, ventanas, ratón ni teclado del computador del usuario. El navegador disponible no se identificó como un Cloud Browser remoto separado y no se navegó con él. La consulta del servicio de entornos en la nube devolvió un error. No se repitieron los intentos.

## Archivos que se deben usar

| Archivo | Uso |
|---|---|
| politicas/privacidad-mis-finanzas.html | Política específica de finanzas, voz, OCR, avisos bancarios, copias y PRO |
| politicas/privacidad-imagedetect.html | Política específica de imágenes, detección facial, edición, índices, eliminación y PRO |
| politicas/privacidad-ito-pro.html | Política de cuenta, obras, GPS, documentos, suscripciones, Analytics y eliminación |
| formularios/seguridad-datos-propuestas.md | Guía legible para completar cada respuesta sin rehacer la auditoría |
| formularios/seguridad-datos-propuestas.json | La misma propuesta estructurada; NO es un formato de importación oficial de Play |
| ubicacion/permisos-ubicacion.md | Decisión técnica/normativa y textos propuestos; cambios de código fuera de alcance |
| verificaciones-pendientes.json | Bloqueos V01–V09 y evidencia exacta necesaria |
| versiones-distribuidas.csv | Plantilla vacía para registrar cada canal y artefacto activo |
| validacion-preparacion.json | Resultados de comprobaciones estáticas, con límites explícitos |

Los `index.html` y `README.md` que pudieran aparecer en la raíz del ZIP corresponden al repositorio histórico; **no son las políticas actualizadas ni un respaldo de kimora.cl**. Utilizar solo esta carpeta de preparación como insumo. **No desplegar el ZIP completo.**

## Accesos concretos que faltan

1. Un Cloud Browser operativo que ejecute fuera del computador del usuario y permita iniciar o reutilizar las sesiones de Google Cloud Shell y Google Play Console.
2. En Cloud Shell: autenticación existente de Google/Firebase para proyecto y sitio `kimora-apps`; acceso a `~/kimora-seo-20261130T184057Z` y al respaldo completo e inventario de Hosting; permisos existentes para canales de vista previa y publicación exclusivamente de Hosting.
3. En Play Console: acceso a `cl.rarce.finanzashogar`, `cl.limpiagaleria` y `cl.itopro.app`; lectura de canales y Explorador de app bundles; edición de Contenido de la aplicación y Seguridad de los datos.
4. Lectura de configuración efectiva de SDK/licencias y mecanismo de eliminación para cerrar las dudas documentadas, sin modificar esos sistemas.

No hacen falta cuentas de servicio nuevas, cambios DNS ni permiso para compilar. No se necesita acceso al escritorio del usuario.

## Recuperación pendiente del respaldo completo

No se ha recuperado el respaldo de Cloud Shell en esta ejecución. No usar `respaldo-publico`, el ZIP de guías SEO o las tres políticas como si fueran una copia íntegra. Recuperar primero el directorio existente y verificar la versión LIVE actual y su inventario completo. La versión `fd20588de00cc9c1` es un antecedente: no se asumió vigente.

Conservar las políticas y el resto de archivos de la versión live. Hacer un respaldo verificable de las páginas que se reemplacen. Si falta alguna ruta o se desconoce el inventario, detener la publicación. No reconstruir el sitio solo a partir de estas políticas.

## Orden para finalizar cuando vuelva el acceso

1. Completar V01 y registrar en el CSV TODOS los artefactos activos por paquete y canal. Contrastar solo diferencias con las referencias ya auditadas; no repetir la auditoría completa.
2. Completar V02 y recuperar la copia completa actual del sitio con respaldo de las páginas afectadas.
3. Resolver V03–V09 según cada aplicación. Ajustar las propuestas solamente en los puntos que cambien; no convertir «sin verificar» en «No».
4. Confirmar responsable legal, contacto, conservación, audiencia, mecanismos de eliminación y configuración SDK. No presentar la marca como entidad jurídica inventada.
5. Resolver el destino real de cada política. Las rutas Mis Finanzas/ImageDetect son nombres de preparación; conservar las URLs ya enlazadas desde cada aplicación y Console. ITO referencia `/privacidad-ito-pro.html` desde código. No cambiar esas URLs sin comprobarlas.
6. Integrar el cuerpo y los metadatos pertinentes con el sitio existente, manteniendo sus canónicas, navegación, enlaces, recursos y elementos SEO correctos. No añadir a las políticas scripts de seguimiento nuevos. No alterar robots/sitemap ajenos al cambio autorizado.
7. Fijar la fecha efectiva de actualización. Retirar de la copia final el bloque visible con `data-publication-blocked="true"` y la referencia técnica, solo después de resolver las verificaciones. Mantener una copia del borrador.
8. Validar un canal de vista previa: HTTP de políticas y eliminación; enlaces desde páginas de apps; ausencia de enlaces rotos; lectura móvil, teclado y modo claro/oscuro; contenido frente a artefactos oficiales; diferencias de inventario limitadas a privacidad. Esta validación visual/HTTP aún NO se ejecutó.
9. Publicar exclusivamente Hosting de `kimora-apps` desde la copia completa verificada. No usar un despliegue que incluya funciones, reglas, bases de datos u otros servicios.
10. Comprobar versión publicada, HTTP y contenido de las políticas, enlace de eliminación y conservación del resto del inventario. Registrar evidencia sin datos personales.
11. Guardar respuestas verificadas y URLs en Seguridad de los datos/Contenido de la aplicación. Dejar los cambios preparados para revisión; no enviar si la acción publica una app, activa producción o libera cambios no relacionados.

## Límites

Los HTML contienen un aviso de borrador para impedir que se confundan con textos ya contrastados con Play. Las políticas describen las referencias auditadas, no una versión distribuida inventada. Las fechas efectivas, URLs públicas verificadas y datos legales pendientes se resuelven antes de publicar. La revisión de ubicación recomienda una alternativa; no existe una excepción aprobada ni un cambio de código efectuado.

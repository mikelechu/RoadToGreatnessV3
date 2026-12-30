ROAD TO GREATNESS — BUILD 0.8

Contenido:
- index.html: aplicación principal.
- manifest.json: configuración PWA.
- sw.js: caché y actualización del service worker.
- icon.png: icono.

PUBLICACIÓN EN GITHUB PAGES
1. Sube estos archivos a la raíz del repositorio (rama main).
2. En Settings > Pages, publica desde main / (root).
3. Abre la URL HTTPS publicada.
4. En móvil: Chrome > Instalar aplicación; iPhone Safari > Compartir > Añadir a pantalla de inicio.

IMPORTANTE
- La app guarda datos en localStorage del dispositivo. Exporta copias y no compartas códigos de recuperación.
- El mapa usa las teselas estándar de OpenStreetMap sin API key y conserva la atribución obligatoria. El servicio público de teselas es de mejor esfuerzo y tiene política de uso/capacidad; para un lanzamiento comercial con uso significativo contrata un proveedor de mapas o aloja una infraestructura adecuada.
- Las calorías, macros y recetas son estimaciones generales, no consejo médico ni una dieta clínica. Revisa alergias, intolerancias y cantidades.
- Esta entrega no incluye backend multiusuario, sincronización entre dispositivos ni una revisión de seguridad/auditoría para producción.

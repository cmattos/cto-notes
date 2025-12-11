# CTO Notes

Este repositorio organiza el contenido que acompaña la sección **CTO Notes**: artículos, medios, guías cortas y experimentos sobre práctica técnica y adopción real de IA.  
El objetivo es simple: mantener un registro claro, versionado y accesible de cómo evoluciona nuestro trabajo.

---

## Propósito

El repositorio cumple tres funciones:

1. **Fuente de verdad para artículos y notas**  
   Cada reflexión vive en su propia carpeta, con su contenido y material asociado.

2. **Repositorio de medios**  
   Imágenes, audio y videos usados en CTO Notes se almacenan aquí en rutas estables.

3. **Base para referencias externas**  
   La estructura permite incrustar contenido en la knowledge base sin romper enlaces.

---

## Estructura

**articles/**  
Contiene las publicaciones principales. Cada artículo vive en una carpeta independiente para facilitar versión, mantenimiento y referencias.

**media/**  
Archivos compartidos que no pertenecen a un artículo específico.

**ai-nuggets/**  
Fragmentos breves orientados a la práctica: tips, patrones y tácticas de IA aplicable al trabajo diario.

**templates/**  
Modelos para crear nuevos artículos o nuggets sin repetir estructura.

---

## Convenciones

- Un artículo nuevo siempre genera una nueva carpeta bajo `articles/`.  
- No se sobrescriben versiones antiguas; se mantienen como referencia histórica.  
- Los nombres de carpeta usan formato:  
  `YYYY-MM-DD-titulo-corto`  
- Los medios se referencian usando rutas completas hacia `raw.githubusercontent.com` cuando se incrustan en la knowledge base.

---

## Cómo agregar un artículo

1. Crear una carpeta en `articles/` con la fecha y un título breve.  
2. Incluir un `index.md` basado en el template.  
3. Agregar imágenes o medios en subcarpetas locales.  
4. Hacer commit y push.  

El repositorio debe reflejar toda la evolución del contenido, no solo la versión final.

---

## Licencia

Contenido interno orientado a uso profesional.  
No se redistribuye fuera de la organización sin autorización.

---

## Notas finales

El repositorio es un registro de pensamiento técnico en movimiento.  
No intenta ser exhaustivo. Intenta ser claro.  
Lo que queda aquí debe servir para decidir mejor y trabajar con más precisión.

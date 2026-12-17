# Indenfunding - Página web de micromecenazgo de música independiente

Plataforma web de micromecenazgo por recompensas centrada en impulsar proyectos de artistas musicales independientes. El proyecto está desarrollado únicamente con **HTML5** (sin CSS ni JavaScript), preparando la estructura semántica y los formularios base para futuras ampliaciones con estilos en CSS.

## ¿Qué hace este proyecto?

- **Explorar proyectos por género musical:** Organiza propuestas en categorías como hip hop, rap, reggae, reggaeton, pop y rock, con fichas desplegables, material multimedia e indicador de recaudación (`<progress>`).
- **Consultar el proyecto y las recompensas:** Explica el enfoque de micromecenazgo por recompensas y muestra los niveles de aportación (de 10 a 1000) junto con las recompensas asociadas en una tabla semántica.
- **Simular una aportación:** Incluye un formulario con campos asociados a su `<label>`, validación nativa del navegador (`required`, `maxlength`, tipos `email` y `tel`), selección de artista, tramos de cantidad y recompensa deseada.
- **Revisar la cuenta de usuario:** Añade una vista de cuenta con datos básicos del perfil y un resumen de patrocinios de ejemplo.

## Estructura del sitio

- `index.html`: Portada de la plataforma, acceso a secciones por estilo musical y fichas de artistas con multimedia y progreso de recaudación.
- `about.html`: Presentación de la iniciativa y tabla de niveles de aportación y recompensas.
- `sponsor.html`: Formulario de patrocinio con validación HTML nativa.
- `myaccount.html`: Vista de perfil y tabla de patrocinios activos.

## Notas de desarrollo

- Todo el marcado está pensado para mantenerse válido en el validador del W3C y funcionar con rutas relativas al abrir los archivos en local o al descomprimir el paquete del proyecto.
- Los estilos visuales quedan reservados para la fase de CSS, evitando maquetar con trucos o scripts en esta etapa.

## Autor

Pablo Villar López

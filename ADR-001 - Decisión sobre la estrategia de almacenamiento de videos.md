---
Estado: "Aprobado"
Fecha: 17/03/2026
Decisores: Sebastián Barriga - Diego León - Diego Velásquez
Consultados: Dios {list everyone whose opinions are sought (typically subject-matter experts); and with whom there is a two-way communication}
Informados: Dios 2 {list everyone who is kept up-to-date on progress; and with whom there is a one-way communication}
---

# Decisión sobre la estrategia de almacenamiento de videos

## Contexto y descripción del problema

La empresa EducaMás está desarrollando una plataforma de cursos online dirigida a estudiantes, instructores y administradores. La plataforma incluirá contenido educativo en distintos formatos, siendo el video uno de los componentes principales del sistema.
Uno de los desafíos arquitectónicos más importantes es definir cómo almacenar y distribuir los videos educativos de forma eficiente, segura y escalable.

## Factores relevantes
a) Volumen estimado de videos
Se proyecta almacenar aproximadamente 500 horas de contenido en video durante el primer año de operación de la plataforma.
Considerando un bitrate promedio de vídeo educativo entre 3 y 5 Mbps, el volumen total de almacenamiento estimado puede situarse aproximadamente entre 700 GB y 1.2 TB de datos de vídeo.

b) Tráfico esperado
Se estima que la plataforma podría alcanzar hasta 10.000 usuarios concurrentes en horas pico, especialmente durante periodos académicos intensivos o cuando se lancen nuevos cursos.
Esto implica una demanda considerable de distribución de contenido multimedia y la necesidad de soportar picos de tráfico sin afectar la experiencia de usuario.

c) Presupuesto
El proyecto cuenta con un presupuesto limitado para infraestructura inicial, por lo que es importante minimizar inversiones iniciales en hardware y priorizar modelos de pago escalables que permitan crecer según la demanda real.

d) Requisitos de rendimiento
La plataforma requiere baja latencia en la reproducción de video, alta disponibilidad del contenido y una buena experiencia de usuario incluso cuando haya miles de estudiantes conectados simultáneamente.
También es importante que los videos puedan entregarse eficientemente a usuarios en distintas ubicaciones geográficas.

e) Requisitos de seguridad
El contenido educativo es propiedad de los instructores y de la plataforma, por lo que se deben implementar medidas para protegerlo. Entre ellas se consideran:
  * Evitar descargas no autorizadas
  * Controlar el acceso a los videos
  * Proteger el contenido mediante mecanismos como URLs firmadas o control de acceso

f) Conocimientos técnicos del equipo
El equipo de desarrollo posee experiencia moderada en la administración de servidores tradicionales, pero tiene menor experiencia trabajando con redes CDN y servicios cloud avanzados.
Por lo tanto, la solución elegida debe ser relativamente sencilla de operar y mantener.

## Opciones consideradas

* Despliegue cloud en AWS S3 + CDN
* Despliegue cloud en GCS + CDN
* Despliegue local con servidores propios
* Despliegue local + Respaldos en nube (S3)

## Resultado de la decisión

Opción escogida: GCS + CDN
Motivos:
* Mayor escalabilidad
* Mejor rendimiento y reducción de latencia
* Menores costos iniciales
* Menores costos en comparación a AWS
* Reducción de la carga operativa del equipo técnico

### Consecuencias
a) Impactos en el desarrollo
* Integrar APIs del proveedor
* Configurar CDN para distribuir el contenido
* Implementar mecanismo de de URLs firmadas, tokens de acceso o control de permisos
* Incorporar procesos de codificado o procesado de video
  
b) Impacto en el mantenimiento
* El mantenimiento queda a cargo del distribuidor de cloud
* Gestionar los permisos y accesos
* Monitorizacion de los recuros y costos
* Optimizar reduce los costos y recursos consumidos

c) Impacto en los costos
* Sistema Pay as you Go (Pago por uso)
* Se paga por transferencia de datos y almacenamiento de videos
* Se evitan costos de infraestructura y mantencion

d) Riesgos
* Dependencia del proveedor
* Necesidad de adquirir experiencia técnica en servicios cloud
* Si el tráfico crece de manera significativa, tambien los costos

## Pros y contras de las opciones

### AWS S3 + CDN

#### Pros
* Opción de escalabilidad automática en S3 para manejar grandes volúmenes de usuarios.
* Baja latencia gracias a regiones, zonas de disponibilidad (AZ) y zonas locales (Local Zones) distribuidas globalmente.
* Alta disponibilidad y fácil capacidad de redundancia automática gracias a las AZ.
* Disminución de la necesidad de administración de infraestructura física.
* Integración sencilla con servicios adicionales de seguridad, monitorio y analítica. (AWS Cloud Security, AWS Management Tools, Business Intelligence)

#### Contras
* Dependencia del proveedor cloud (AWS)
* Mayores costos en comparativa con otros proveedores (GCS)
* Curva de aprendizaje para el equipo de trabajo
* Costos variables asociados al almacenamiento y transferencia de datos

### GCS + CDN

#### Pros 
* Más barato que AWS
* Baja latencia por Zonas de disponibilidad directamente en Chile 
* Disminución de la necesidad de administración de infraestructura física.
* Menor curva de aprendizaje en comparación a otros servicios cloud

#### Contras
* Dependencia del proveedor cloud (GCS)
* Costos variables asociados al almacenamiento y transferencia de datos

### Despliegue local

#### Pros
* Mayor control sobre la insfraestructura
* Mayor gobernanza sobre los datos
* Aprovechamiento del conocimiento del equipo en administración de servidores
* Preservación de la privacidad de los documentos y datos de los usuarios

#### Contras
* Alta inversión inicial en hardware
* Altos costos de manteción de infraestructura física
* Escalabilidad limitada
* Dificultad para ofrecer baja latencia sin infraestructura distribuida

### Despliegue local + CDN

#### Pros
* Mismas ventajas del despliegue local
* Disminución de la latencia gracias a una red distribuida de caché
* Reducción de carga al servidor de origne

#### Contras
* Alta inversión inicial en hardware
* Altos costos de manteción de infraestructura física
* Escalabilidad limitada
* Costo agregado variable dependiente del volumen transferencia de datos

## More Information

{You might want to provide additional evidence/confidence for the decision outcome here and/or document the team agreement on the decision and/or define when/how this decision the decision should be realized and if/when it should be re-visited. Links to other decisions and resources might appear here as well.}

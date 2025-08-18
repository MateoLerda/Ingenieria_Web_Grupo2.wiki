# Justificación del Proyecto
Indicar de qué se trata, explicar el funcionamiento en general, qué se espera, cuál es la motivación.
**PartyFinder ** (Previsorio)
Es una plataforma web orientada a centralizar y optimizar la búsqueda de eventos nocturnos, tales como boliches y fiestas, en el territorio argentino. El sistema permitirá a los usuarios descubrir propuestas según su ubicación geográfica y una fecha determinada, accediendo a información relevante como reseñas, fotografías de los eventos y cantidad de personas que han confirmado su presencia.

La iniciativa surge a partir de la necesidad de contar con un espacio unificado que concentre la información actualmente dispersa en redes sociales, grupos de mensajería y medios de difusión tradicionales. En el contexto argentino, la planificación de salidas nocturnas suele depender de fuentes fragmentadas y no siempre actualizadas, lo que dificulta la toma de decisiones informadas.

El sitio busca, además, fomentar la interacción social y el sentido de comunidad, ofreciendo funcionalidades como inicio de sesión mediante Instagram, visualización de asistencia de amigos, rankings de eventos y, a futuro, integración con Spotify para compartir listas de reproducción. Estas características no solo facilitarán la elección de un evento, sino que también promoverán la participación posterior mediante la subida de fotos, opiniones y calificaciones.

La idea principal era poder agregar la feature de compras de entradas a eventos en el mismo sitio web, que creemos que es la principal fuente de motivación para que los usuarios utilicen el sitio, además de poder contar con una fuente válida de confirmación de presencias a eventos, así como número de ventas de entradas que nos permitan la elaboración de un posible ranking. 
Lo que proponemos es la idea de una “simulación de compra”, lo cual no consideramos algo complicado y que nos permite darle un poco más de realismo al sitio web sin llegar a una implementación real de los pagos.

## Análisis competitivo
Listar qué alternativas a este proyecto existen. Estas alternativas pueden ser Online/Offline, se deben indicar 3 o 4 alternativas de cada tipo, y de cada una dar 3 ventajas y 3 desventajas.



### Alternativas Online
**Instagram**
* Ventajas:
 Enorme base de usuarios, incluyendo Argentina.
 Ideal para una difusión visual de eventos (videos, imágenes).
 Permite interacción directa con los organizadores.
* Desventajas:
 La información se dispersa entre muchas cuentas y a veces se pierde el rastro.
 No centraliza eventos por ubicación y fecha.
 No tiene rankings o métricas de asistencia.

**Venti**
* Ventajas:
 Compra centralizada y cómoda, se pueden buscar eventos por artista o fecha y gestionar la compra desde la web o la app.
 Permite transferir boletos o venderlos legalmente usando el servicio “Venti Swap” dentro de la misma plataforma. 
 Los usuarios tienen hasta 10 días corridos desde la compra (con condiciones específicas) para revocar la operación, aunque el costo del servicio no se devuelve. 
* Desventajas:
Cargos adicionales por servicio, cada ticket incluye un costo adicional por servicio aplicable que no se devuelve, incluso en caso de cancelación o reprogramación del evento. 
Una vez adquirida una entrada, no se permiten cambios de evento, ubicación o reembolsos por elección del usuario. 
Limitaciones en la atención al cliente y resolución de conflictos, aunque Venti ofrece canales de contacto como correo electrónico y chat en su sitio web, algunos usuarios han reportado demoras en la respuesta y en la resolución de problemas.

**Passline** 
* Ventajas:
Alta presencia en Argentina y LATAM: catálogo amplio de eventos y boliches; sitio web y comunicación locales. 
Herramientas para productores: creación de eventos, landing personalizable, check-in con e-tickets/QR, y opciones de totems/cashless (Passline Wallet). 
Visibilidad: plataforma con gran tráfico y posicionamiento para difusión orgánica.
* Desventajas:
Dependencia del organizador para devoluciones: la política suele canalizar reembolsos vía el productor; no siempre resuelve Passline directo. 
Orientación a ticketing: muy fuerte en venta de entradas. Menos foco en comunidad post-evento (reseñas, ranking, amigos) 
Percepción de fricción en cambios/reembolsos: experiencias de usuarios muestran dudas/tiempos de gestión, lo que puede afectar satisfacción.

### Alternativas Offline
**Publicidad en boliches (flyers, carteles)**
* Ventajas:
Bajo costo para el organizador.
Fácil de distribuir localmente.
Impacto visual directo.
* Desventajas:
No hay confirmación de asistencia real.
Información limitada.
No actualizable en tiempo real.

**Recomendaciones en persona**
* Ventajas:
Alta confianza si proviene de amigos.
Puede incluir experiencias personales.
Gratuito.
* Desventajas:
Información reducida y subjetiva.
No siempre actualizada.
Alcance muy limitado.

**Radios locales**
* Ventajas:
Alcance a público que no usa redes.
Promociones y sorteos atractivos.
Difusión rápida de eventos.
* Desventajas:
No permite interacción inmediata.
Difícil recibir información completa
Escasa segmentación por gustos.
El alcance puede ser muy reducido a personas que justo estén escuchando la radio en el momento.

## Identificación de usuarios
### Clases de usuarios
Especificar los tipos o clases de usuarios que poseerán, según el uso que hacen del sitio.

**Administrador:**
Este usuario ingresa para administrar los demás usuarios, permisos y publicaciones. 

**Moderador:**
Ingresa para administrar y  mantener la cordialidad en los comentarios y publicaciones, para generar una comunidad amigable.

**Dueño de Fiesta o Boliche:**
 Viene a publicar su/sus fiestas boliches, patrocinarlas y hacerlas visibles ante un gran público, divulgar sus contactos para vender más entradas y conectar con los usuarios interesados.

**Usuario general:**
Ingresa para encontrar fiestas en una ciudad determinada, elegir entre la opciones según la valoración, los comentarios y las fotos, ver que personas de su circulo acudiran a cada una de las opciones y poder comprarla,  comentar,  valorar y subir archivos de la noche al día siguiente.  

### Perfiles de usuarios
Elaborar 3 ejemplos de las personas que nos interesan que accedan, y sus motivaciones para hacerlo.

**Guido, 23 años, estudiante de ingeniería en sistemas** 

Tiene buenos conocimientos en computación, manejo de redes sociales habituado al uso de aplicaciones móviles, usualmente busca información sobre las fiestas en su celular. 

Le gusta mucho salir de fiesta pero le es difícil encontrar lugares donde ir y coordinar con sus amigos

**Cesar, 41 años, empresario**

Es dueño de una fiesta muy reconocida en el país, no está muy familiarizado con la tecnología, pero tiene un ayudante que le administra las redes sociales y les publica las fechas y lugares de sus fiestas.

Publicita sus eventos a través de su instagram y mediante promotores de la ciudad, mediante los cuales también realiza la venta, pagandoles una comisión sobre cada una de las entradas vendidas 

Le sería de mucha ayuda tener un lugar donde centralizar todas las fiestas futuras, teniendo una métrica al respecto, pudiendo llegar a más personas y creando una comunidad alrededor de sus eventos. 


**Facundo , 20 años, estudiante de marketing**

Es un joven apasionado por la noche, le gusta mucho salir de fiesta ya sea solo o con sus amigos, utiliza mucho el celular y las redes sociales. 

Su expectativa es lograr que su ciudad tenga una buena comunidad de gente salidora y alegre. 

Le gusta administrar foros controlando mensajes, y cuidando a los participantes de las fiestas tanto como la reputación de los boliches 



### Escenarios de uso
Detallar los 3 escenarios de uso principales, explicando la necesidad/motivación del usuario, y los pasos para resolver dicha necesidad usando el sitio. 

**Usuario General**

 Buscar fiestas o eventos en una ubicación deseada, así como ver reseñas, fotos, videos, entre otros, de los mismos. La motivación del usuario sería  poder ir planeando su fin de semana explorando las diversas opciones que cumplan con sus necesidades de ubicación, fecha, precio, etc.
 El usuario entra al sitio web
 Busca con los filtros deseados (ubicación, valoración, etc.)
 El sitio web muestra si existe algún evento programado con dichos filtros.
 El usuario ingresa a alguno en específico para ver sus detalles.

**Dueño de Fiesta o Boliche**

Publicar fiestas en particular o la apertura de su boliche en determinada fecha, así como dar todos los detalles del evento. La motivación del dueño sería poder publicitar su evento y así tener un alcance mucho mayor, lo cual signifique en una mayor cantidad de asistencias al mismo, o una mayor visibilidad.
Entra al sitio web
Se registra como dueño de fiestas/boliches.
Crea una nueva publicación.
Completa todos los datos del evento, así como imágenes, flyers, etc., y lo publica para que los usuarios lo puedan ver.

**Usuario General**

Buscar un evento en específico y adquirir su entrada, para poder confirmar su presencia y ya tenerla. La motivación del usuario en este caso sería la facilidad de poder adquirir en poco tiempo la entrada a un evento al cuál ya sepa que quiere asistir, y así poder despreocuparse luego.
El usuario entra al sitio web
Busca el evento específico ya sea por nombre, fecha, ubicación, etc.
Ingresa a los detalles del evento.
Selecciona la opción para adquirir su entrada.


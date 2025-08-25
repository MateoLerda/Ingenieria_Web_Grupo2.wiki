# Justificación del Proyecto
Indicar de qué se trata, explicar el funcionamiento en general, qué se espera, cuál es la motivación.

### **PartyFinder** (Previsorio)
Es una plataforma web orientada a centralizar y optimizar la búsqueda de eventos nocturnos, tales como boliches y fiestas, en el territorio argentino. El sistema permitirá a los usuarios descubrir propuestas según su ubicación geográfica y una fecha determinada, accediendo a información relevante como reseñas, fotografías de los eventos y cantidad de personas que han confirmado su presencia.

La iniciativa surge a partir de la necesidad de contar con un espacio unificado que concentre la información actualmente dispersa en redes sociales, grupos de mensajería y medios de difusión tradicionales. En el contexto argentino, la planificación de salidas nocturnas suele depender de fuentes fragmentadas y no siempre actualizadas, lo que dificulta la toma de decisiones informadas.

El sitio busca, además, fomentar la interacción social y el sentido de comunidad, ofreciendo funcionalidades como inicio de sesión mediante Instagram, visualización de asistencia de amigos, rankings de eventos y, a futuro, integración con Spotify para compartir listas de reproducción. Estas características no solo facilitarán la elección de un evento, sino que también promoverán la participación posterior mediante la subida de fotos, opiniones y calificaciones.

La idea principal era poder agregar la feature de compras de entradas a eventos en el mismo sitio web, que creemos que es la principal fuente de motivación para que los usuarios utilicen el sitio, además de poder contar con una fuente válida de confirmación de presencias a eventos, así como número de ventas de entradas que nos permitan la elaboración de un posible ranking. 
Lo que proponemos es la idea de una “simulación de compra”, lo cual no consideramos algo complicado y que nos permite darle un poco más de realismo al sitio web sin llegar a una implementación real de los pagos.

# Análisis competitivo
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

# Identificación de usuarios
## Clases de usuarios
Especificar los tipos o clases de usuarios que poseerán, según el uso que hacen del sitio.

**Administrador:**
Este usuario ingresa para administrar los demás usuarios, permisos y publicaciones. 

**Moderador:**
Ingresa para administrar y  mantener la cordialidad en los comentarios y publicaciones, para generar una comunidad amigable.

**Dueño de Fiesta o Boliche:**
 Viene a publicar su/sus fiestas boliches, patrocinarlas y hacerlas visibles ante un gran público, divulgar sus contactos para vender más entradas y conectar con los usuarios interesados.

**Usuario general:**
Ingresa para encontrar fiestas en una ciudad determinada, elegir entre la opciones según la valoración, los comentarios y las fotos, ver que personas de su circulo acudiran a cada una de las opciones y poder comprarla,  comentar,  valorar y subir archivos de la noche al día siguiente.  

## Perfiles de usuarios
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



## Escenarios de uso
Detallar los 3 escenarios de uso principales, explicando la necesidad/motivación del usuario, y los pasos para resolver dicha necesidad usando el sitio. 

### ESCENARIO 1: Usuario General

<u>Necesidad/Motivación:</u> Un usuario común del sitio desea poder buscar eventos disponibles de acuerdo a diferentes necesidades, ya sea ubicación, nombre, fecha del evento, entre otras, o simplemente poder ver todos los eventos programados que haya. De cada evento quiere poder ver las reseñas, fotos, videos, descripción, gente que asiste, etc. 

**Los pasos que el usuario sigue para resolver su necesidad son:**
1. El usuario ingresa al sitio web.
2. Se dirige al apartado "Events".
3. Ingresa los filtros deseados (ubicación, fecha, nombre, etc.) - OPCIONAL.
4. Visualiza la lista de eventos que cumplan con los filtros solicitados (o todos los eventos si no hubo filtros).
5. Accede a los detalles de algún evento para ver sus reseñas, fotos, descripción, etc. (actualmente con el botón "View Details".
6. EL sistema muestra un apartado con todos los detalles del evento en específico.

### ESCENARIO 2: Dueño de Fiesta o Boliche

<u>Necesidad/Motivación:</u> Un organizador desea publicar un evento en el sitio, con todos sus detalles para que los usuarios puedan filtrar, como puede ser la fecha, ubicación, precios, tipo de evento, etc., para poder tener un mayor alcance y una posible cantidad de asistencias mayor.

**Los pasos que el organizador sigue para resolver su necesidad son:**
1. El organizador ingresa al sitio web.
2. Se dirige al apartado "Events".
3. Ingresa a la sección de creación de eventos.
4. El sistema solicita que se complete el formulario de registro para organizadores de eventos (en caso de no haberlo completado previamente).
5. El sistema muestra el formulario de creación de eventos.
6. El organizador completa el formulario con todos los datos del evento, como la ubicación, tipo de evento, imágenes, descripción, etc.
7. Envía el formulario y una vez aprobada la creación del evento por un moderador, el mismo queda visible para todos los usuarios del sitio.

### ESCENARIO 3: Usuario General

<u>Necesidad/Motivación:</u> Un usuario común del sitio desea encontrar un evento en específico y poder adquirir ya su entrada al mismo. 

**Los pasos que el usuario sigue para resolver su necesidad son:**
1. El usuario ingresa al sitio web.
2. Se dirige al apartado "Events".
3. Aplica los filtros necesarios para encontrar su evento (el nombre en específico, su ubicación, fecha, etc.)
4. Accede a los detalles del evento (actualmente con el botón "View Details")
5. Selecciona la opción de adquirir entrada al evento.
6. El sistema solicita login/registro del usuario (en caso de no haber estado logueado/registrado previamente).
7. El usuario provee sus datos de pago (simulación).
8. El sistema verifica los datos de pago, en caso de ser válidos registra la adquisición y envía la entrada digital por correo al usuario.


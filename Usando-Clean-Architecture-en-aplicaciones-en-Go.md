Esta es una traducción de una página del Blog de Manuel Kiessling que puedes visitar [aquí](http://manuel.kiessling.net/2012/09/28/applying-the-clean-architecture-to-go-applications/)
La publicación original es del 28 de septiembre 2012.
NOTA: Se agradece cualquier aporte a esta traducción.

## De qué trata este texto

Me gustaría contribuir con el concepto de The Clean Architecture del tío Bob al demostrar cómo sus principios se podrían aplicar a una aplicación real de Go. No tiene mucho sentido reformular por completo la publicación de blog de Uncle Bob que puede revisar [aquí](http://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html), por lo que leer su texto primero es definitivamente un requisito previo para entender el mío.

En él, describe principalmente la Regla de **dependencia**, que, cuando se aplica a una arquitectura donde diferentes áreas del software están organizadas como círculos dentro de otros círculos, dice "_... que las dependencias del código fuente solo pueden apuntar hacia adentro. Nada en un círculo interno puede saber nada sobre algo en un círculo exterior. En particular, el nombre de algo declarado en un círculo externo no debe ser mencionado por el código en un círculo interno. Eso incluye funciones, clases, variables o cualquier otra entidad de software nombrada _".

En mi opinión, la regla de dependencia es la regla más importante que se debe aplicar al construir sistemas de software cuyas partes deben ser comprobables e independientes de marcos, UI o bases de datos. Al seguir esta regla, uno termina con un sistema débilmente acoplado con clara separación de objetivos.

## Sistemas desacoplados

Los sistemas cuyas partes son comprobables y están ligeramente acoplados son sistemas que pueden crecer sin dolor, es decir, sistemas que se pueden comprender, modificar, extender y escalar fácilmente. Trataré de demostrar que estas cualidades de hecho surgen cuando se aplica la Regla de dependencia.

Para hacerlo, lo guiaré a través de la creación de una aplicación Go simple pero completa, mientras razono sobre cuándo, cómo y por qué se deben aplicar los conceptos de The Clean Architecture.

La aplicación es un sistema de compras en línea muy (¡muy!) rudimentario pero funcional que permite recuperar una lista de artículos (Items), pertenecientes a un pedido (Order), a través de un servicio web HTTP. Puede encontrar el código fuente de la aplicación final, incluidas algunas pruebas unitarias, en [el repo original](https://github.com/ManuelKiessling/go-cleanarchitecture) o en este mismo fork.

Para mantener el código accesible, no se implementan otros casos de uso, como navegar por la tienda, pagar o realizar pagos. Además, me concentraré en implementar aquellas partes del código que ayudan a explicar la discusión de la arquitectura; por lo tanto, el código carece de mucho en otros aspectos, por ejemplo, hay mucho menos manejo de errores de lo que se podría esperar en una aplicación para producción. También contiene una gran cantidad de redundancia, que claramente no es lo mejor, pero permite leer el código de arriba a abajo sin la necesidad de seguir las indirecciones que reducen la redundancia.

## Arquitectura de la aplicación de ejemplo

Comencemos mirando las diferentes áreas de nuestro software y su lugar respectivo dentro de la arquitectura. La arquitectura de nuestro software se dividirá en cuatro capas: dominio, casos de uso, interfaces e infraestructura. Discutiremos cada capa desde una perspectiva de alto nivel, comenzando en la capa más interna. Luego veremos la implementación real del código de bajo nivel de cada capa, pasando nuevamente de capas internas a externas.

El dominio, o negocio, de nuestra aplicación de compras es el de seres humanos comprando cosas o, en términos más formales, de clientes que agregan artículos a pedidos. Necesitamos representar estas entidades comerciales y sus reglas como código en la capa más interna, la capa de dominio.

## Qué poner dónde y por qué

Elegí hablar de clientes (customers) y no de usuarios (users). Si bien, por supuesto, nuestra aplicación va a tener usuarios, estos no son de interés cuando se habla sobre el dominio de la aplicación. Creo que si queremos tomar en serio la separación de las preocupaciones, debemos ser muy precisos al pensar qué poner en cada capa: "usuario" es un concepto que tiene que ver con los casos de uso, pero no con el negocio en sí.

No es sorprendente que, como desarrolladores de software, estemos acostumbrados a ver las cosas desde un punto de vista muy centrado en el software. Por lo tanto, cuando razono sobre la arquitectura, siempre que siento que podría atraparme en una decisión obvia que a la larga podría ser muy problemática debido a algunas sutilezas desagradables, intento inventar metáforas que no incluyan computadoras. ¿Qué ocurre si, por ejemplo, el dominio comercial no forma parte de un programa de software, sino parte de un juego de mesa?

Imagine que tendríamos que implementar eBay o Amazon como un juego de mesa; entonces las cosas que estarían en el centro de la implementación, sin importar si se trataba de una aplicación informática o un juego de mesa, conformarían nuestro dominio comercial.

El sitio web de eBay y el juego de mesa de eBay necesitan compradores, vendedores, artículos y ofertas, pero solo el sitio web de eBay necesita usuarios, sesiones, cookies, inicio / cierre de sesión, etc.


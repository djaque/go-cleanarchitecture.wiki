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

Llamo a esas diferencias sutiles porque, cuando su programa aún es pequeño, decidir que los usuarios y clientes podrían ser lo mismo no parece ser un gran problema. Es una de esas cosas que solo mucho más tarde resultan dolorosas de corregir. La razón es que para el 99% de las cosas que la aplicación necesita hacer, los usuarios y clientes en realidad pueden ser tratados como si fueran iguales, pero el hecho de que sean tratados de la misma manera no significa que sean iguales y sin darse cuenta de que esta distinción pagará negativamente tan pronto como llegue al punto donde el 1% restante entra en juego. Nuestra aplicación tendrá un ejemplo de esto.

Por lo tanto, aunque los pedidos y los artículos pertenecen a la capa de dominio, los usuarios, que representan un concepto de la aplicación en cuestión, pertenecen a la siguiente capa, casos de uso.

¿Qué más pertenece a la capa de casos de uso? La capa de casos de uso es la ubicación dentro de nuestro software donde se implementan los casos de uso que surgen del hecho de que los usuarios del software realmente quieren "hacer" algo con las entidades del dominio subyacente. Un ejemplo para un caso de uso podría ser "un cliente agrega artículos a un pedido". Para realizar este y otros casos de uso, se necesitan métodos que pongan en movimiento a las entidades comerciales.

Si bien esto podría implementarse dentro de la capa de dominio, recomiendo que no lo haga. La razón principal es que los casos de uso son específicos de la aplicación, mientras que las entidades de dominio no lo son. Imagine dos aplicaciones para nuestra tienda, una que permita a los clientes buscar y comprar cosas, y otra que los administradores utilicen para administrar y cumplir los pedidos realizados. Si bien las entidades de dominio siguen siendo las mismas en ambas aplicaciones, los casos de uso son muy diferentes: "agregar artículo al pedido" versus "marcar el pedido como se envía", por ejemplo. El dominio y las capas de casos de uso forman el núcleo de nuestra aplicación, representando las realidades del negocio en el que estamos operando. Todo lo demás son detalles de implementación que no están relacionados con la naturaleza de nuestro negocio.

Podríamos cambiar la implementación del servicio web de HTTP a SPDY, o la base de datos de MySQL a Oracle; esto no cambia el hecho de que tenemos una tienda con clientes que tienen pedidos que contienen artículos (dominio) y clientes a los que se les permite hacer pedidos, cambiar cantidades y pagar (casos de uso).

Al mismo tiempo, esta es la prueba de fuego para nuestras capas internas: ¿tenemos que cambiar incluso una sola línea de código dentro de los casos de uso o las capas de dominio al cambiar de MySQL a Oracle (o archivo plano)?

Si la respuesta es sí, entonces violamos la Regla de dependencia, porque hicimos que al menos partes de nuestras capas internas dependan de las partes en las capas externas.

Pero, por supuesto, hay un lugar para el código que funciona con la base de datos o maneja las solicitudes HTTP. Las partes de nuestra aplicación que interactúan con agencias externas, como un servidor web o de base de datos, viven dentro de la capa de interfaces.

Por ejemplo, si nuestra tienda está disponible como un sitio web, los controladores que manejan una solicitud HTTP entrante tienen su lugar dentro de la capa de interfaces, ya que forman una interfaz entre el servidor HTTP y la capa de la aplicación. Son eventos del mundo exterior, desencadenados por solicitudes HTTP, clics del mouse en una GUI o llamadas a procedimientos remotos que hacen que nuestra tienda se ejecute. Sin estos, los métodos en la capa de casos de uso y entidades en la capa de dominio simplemente "se quedarían allí" sin hacer nada. Pero debido a que los elementos dentro de estas capas internas pueden no interactuar con ni conocer nada en el mundo exterior, se necesitan interfaces que transformen los eventos en el mundo exterior en acciones dentro de las capas internas.

Si quisiéramos almacenar los datos de nuestra tienda, como sus artículos, pedidos y usuarios, en una base de datos, también necesitamos una interfaz para la base de datos. Aquí es donde la aplicación de la regla de dependencia se vuelve particularmente interesante: si el código que construye las declaraciones SQL subyacentes vive en la capa de interfaces, y nada en la capa de aplicación puede invocar cualquier cosa en una capa externa, sino desencadenar la persistencia de un dominio la entidad tiene lugar en la capa de casos de uso, entonces, ¿cómo podemos evitar violar la Regla de dependencia? Veremos esto en detalle cuando revisemos el código.

La última capa se llama infraestructura. Distinguir lo que pertenece a las interfaces y lo que pertenece a la infraestructura no siempre es sencillo. La definición que tiene sentido para mí es que ambos contienen código que interactúa con el mundo exterior, como el código que habla con una base de datos, pero mientras que el código en las interfaces es específico para su programa, el código de infraestructura no se puede usar en aplicaciones completamente diferentes. Por ejemplo, aunque las funciones que manejarán las solicitudes HTTP a nuestro servicio web solo tienen sentido dentro de nuestra aplicación, net / http de Go Standard Library es un código de propósito general que se puede usar para crear servicios web para cualquier aplicación. En este sentido, grandes partes de la Biblioteca estándar Go se encuentran, conceptualmente, dentro de la capa de infraestructura.

Vamos a resumir todo creando una lista de todas las capas y las partes de nuestro software:

* Dominio:
  * Entidad del cliente (Customer)
  * Entidad del artículo (Item)
  * Entidad de orden (Order)
* Casos de uso:
  * Entidad de usuario (User entity)
  * Agregar artículo a la orden
  * Obtener elementos en orden
  * El administrador agrega el artículo al pedido
* Interfaces:
  * Servicios web para el manejo de artículos / pedidos
  * Repositorios para casos de uso y persistencia de entidades de dominio
* Infraestructura:
  * La base de datos
  * Código que maneja conexiones de DB
  * El servidor HTTP
  * Go Standard Library

Como puede ver, esta lista incluye algunos elementos de los que aún no he hablado: el caso de uso del administrador y los repositorios se explicarán en detalle cuando analicemos la implementación.

Un último pensamiento antes de sumergirnos en el código. Si miramos cómo separamos nuestra aplicación, aquí hay un patrón. Si observa las diversas capas y las alinea a lo largo de las dimensiones de cómo es específico de la aplicación el código contenido y qué tan específico es para un negocio, el patrón se vuelve evidente:

```
Infraestructura	        Interfaces	                Casos de uso	                Dominio
aplicación-agnóstica	específico de la aplicación	específico de la aplicación	aplicación-agnóstica
agnóstico del negocio	agnóstico del negocio	        específico del negocio	        específico del negocio
```

Cuanto más te mueves hacia la izquierda, más bajo se vuelve el código ("pon ese byte en el cable en el puerto 80 ..."), cuanto más te mueves hacia la derecha, más alto nivel se vuelve ("agregar elemento ordenar…").

# Implementando la arquitectura

## El dominio

Primero crearemos la capa de dominio. Como se dijo, nuestra aplicación y sus casos de uso funcionarán completamente, pero no será una tienda completa. Por lo tanto, el código que define nuestro dominio será lo suficientemente breve como para justificar ponerlo en un solo archivo:

````
$ GOPATH / src / domain / domain.go

package domain

import (
    "errors"
)

type CustomerRepository interface {
    Store(customer Customer)
    FindById(id int) Customer
}

type ItemRepository interface {
    Store(item Item)
    FindById(id int) Item
}

type OrderRepository interface {
    Store(order Order)
    FindById(id int) Order
}

type Customer struct {
    Id   int
    Name string
}

type Item struct {
    Id        int
    Name      string
    Value     float64
    Available bool
}

type Order struct {
    Id       int
    Customer Customer
    Items    []Item
}

func (order *Order) Add(item Item) error {
    if !item.Available {
        return errors.New("Cannot add unavailable items to order")
    }
    if order.value()+item.Value > 250.00 {
        return errors.New(`An order may not exceed
            a total value of $250.00`)
    }
    order.Items = append(order.Items, item)
    return nil
}

func (order *Order) value() float64 {
    sum := 0.0
    for i := range order.Items {
        sum = sum + order.Items[i].Value
    }
    return sum
}
```

Es inmediatamente evidente que este código no depende de nada significativo: solo importamos el paquete "errores" porque algunos métodos devuelven un error. Aunque las entidades de dominio descritas aquí terminarán como filas en una base de datos, no hay un código relacionado con la base de datos a la vista.

En su lugar, definimos interfaces Go para tres de los llamados repositorios. Un repositorio es un concepto del Diseño dirigido por el dominio : abstrae el hecho de que las entidades de dominio deben guardarse o cargarse desde algún tipo de mecanismo de persistencia. Desde el punto de vista del dominio, un repositorio es solo un contenedor de donde provienen las entidades de dominio (FindById) o vaya a (Store).

CustomerRepository, ItemRepository y OrderRepository son solo interfaces. Se implementarán en la capa de interfaces, porque su implementación es una interfaz entre la base de datos y la aplicación. Así es como se puede aplicar la Regla de dependencia en las aplicaciones Go: una interfaz abstracta que no hace referencia a nada en las capas externas se define dentro de una capa interna; su implementación se define en una capa externa. La implementación se inyecta en la capa que quiere usarla; en este caso, como veremos más adelante, esa es la capa de casos de uso.

De esta forma, la capa de casos de uso puede referirse a un concepto de la capa de dominio (repositorios) al usar solo el lenguaje de la capa de dominio. Aún así, el código real ejecutado está en la capa de interfaces.

Para cada parte de cada capa, hay tres preguntas de interés: ¿dónde se usa, dónde está su interfaz, dónde está su implementación?

Si miramos el OrderRepository, las respuestas son las siguientes: es utilizado por la capa de casos de uso, su interfaz pertenece a la capa de dominio, y su implementación pertenece a la capa de interfaces.

El método Agregar de la entidad Orden, por otro lado, también lo usa la capa casos de uso, y también su interfaz pertenece a la capa de dominio. Pero su implementación también está ahí, porque no necesita nada fuera de la capa de dominio.

Las declaraciones de la interfaz del repositorio son seguidas por tres estructuras: Cliente, Orden y Artículo. Estos representan nuestras tres entidades de dominio. La entidad Order viene con algún comportamiento adicional en forma de dos métodos, Agregar y Valor , el último es solo una función auxiliar para uso interno. Agregar implementa una función específica de dominio que es necesaria para los casos de uso.

Hay algunos detalles adicionales en este código que son relevantes cuando se habla de la arquitectura general. Como puede ver, agregamos algunas reglas al método Agregar. Como veremos, nuestra aplicación tiene varias reglas en varios lugares, y es interesante analizar qué reglas pertenecen a dónde.

La primera regla aquí se niega a agregar esos artículos a un pedido que no están disponibles: esta es claramente una regla de negocios. No permitir que los clientes pidan artículos no disponibles es una regla que se aplica a la tienda web, así como a los pedidos realizados a través de una línea directa telefónica; no es nada específico de (nuestro) software, es una regla que decidimos aplicar en términos de negocios.

Lo mismo ocurre con la regla de que los pedidos no pueden exceder un valor total de $ 250, sin importar si nuestra tienda es un sitio web o un juego de mesa, es una regla de negocios que siempre se aplica.

Otras reglas viven en otros lugares: en algún lugar, el valor de un artículo debe guardarse en una base de datos, y debemos tener cuidado de solo almacenar flotantes en el campo de valor dentro de nuestra base de datos; sin embargo, esta es una regla técnica, no una regla comercial, y no pertenece a nuestro paquete de dominio.

Por otro lado, el código de interfaz de base de datos y la base de datos obedecerían felizmente cuando se les solicite que persistan pedidos cuyos artículos superen un valor total de $ 250, ya que esta es una regla comercial, la base de datos y el código de interfaz simplemente no deben preocuparse por ello. . Este ejemplo es un buen ejemplo de lo que me gusta tanto de lo que predica el tío Bob, porque imagina hacer exactamente lo contrario, por ejemplo, agregar la regla de límite de orden de $ 250 como un procedimiento almacenado en la base de datos. Buena suerte al obtener una imagen completa de todas las reglas de su negocio una vez que su aplicación crezca. Prefiero tenerlo todo en un solo lugar cualquier día.

## Los casos de uso

Veamos ahora el código de la capa de casos de uso; nuevamente, esto encaja perfectamente en un solo archivo:

```
$ GOPATH / src / usecases / usecases.go

package usecases

import (
    "domain"
    "fmt"
)

type UserRepository interface {
    Store(user User)
    FindById(id int) User
}

type User struct {
    Id       int
    IsAdmin  bool
    Customer domain.Customer
}

type Item struct {
    Id    int
    Name  string
    Value float64
}

type Logger interface {
    Log(message string) error
}

type OrderInteractor struct {
    UserRepository  UserRepository
    OrderRepository domain.OrderRepository
    ItemRepository  domain.ItemRepository
    Logger          Logger
}

func (interactor *OrderInteractor) Items(userId, orderId int) ([]Item, error) {
    var items []Item
    user := interactor.UserRepository.FindById(userId)
    order := interactor.OrderRepository.FindById(orderId)
    if user.Customer.Id != order.Customer.Id {
        message := "User #%i (customer #%i) "
        message += "is not allowed to see items "
        message += "in order #%i (of customer #%i)"
        err := fmt.Errorf(message,
            user.Id,
            user.Customer.Id,
            order.Id,
            order.Customer.Id)
        interactor.Logger.Log(err.Error())
        items = make([]Item, 0)
        return items, err
    }
    items = make([]Item, len(order.Items))
    for i, item := range order.Items {
        items[i] = Item{item.Id, item.Name, item.Value}
    }
    return items, nil
}

func (interactor *OrderInteractor) Add(userId, orderId, itemId int) error {
    var message string
    user := interactor.UserRepository.FindById(userId)
    order := interactor.OrderRepository.FindById(orderId)
    if user.Customer.Id != order.Customer.Id {
        message = "User #%i (customer #%i) "
        message += "is not allowed to add items "
        message += "to order #%i (of customer #%i)"
        err := fmt.Errorf(message,
            user.Id,
            user.Customer.Id,
            order.Id,
            order.Customer.Id)
        interactor.Logger.Log(err.Error())
        return err
    }
    item := interactor.ItemRepository.FindById(itemId)
    if domainErr := order.Add(item); domainErr != nil {
        message = "Could not add item #%i "
        message += "to order #%i (of customer #%i) "
        message += "as user #%i because a business "
        message += "rule was violated: '%s'"
        err := fmt.Errorf(message,
            item.Id,
            order.Id,
            order.Customer.Id,
            user.Id,
            domainErr.Error())
        interactor.Logger.Log(err.Error())
        return err
    }
    interactor.OrderRepository.Store(order)
    interactor.Logger.Log(fmt.Sprintf(
        "User added item '%s' (#%i) to order #%i",
        item.Name, item.Id, order.Id))
    return nil
}

type AdminOrderInteractor struct {
    OrderInteractor
}

func (interactor *AdminOrderInteractor) Add(userId, orderId, itemId int) error {
    var message string
    user := interactor.UserRepository.FindById(userId)
    order := interactor.OrderRepository.FindById(orderId)
    if !user.IsAdmin {
        message = "User #%i (customer #%i) "
        message += "is not allowed to add items "
        message += "to order #%i (of customer #%i), "
        message += "because he is not an administrator"
        err := fmt.Errorf(message,
            user.Id,
            user.Customer.Id,
            order.Id,
            order.Customer.Id)
        interactor.Logger.Log(err.Error())
        return err
    }
    item := interactor.ItemRepository.FindById(itemId)
    if domainErr := order.Add(item); domainErr != nil {
        message = "Could not add item #%i "
        message += "to order #%i (of customer #%i) "
        message += "as user #%i because a business "
        message += "rule was violated: '%s'"
        err := fmt.Errorf(message,
            item.Id,
            order.Id,
            order.Customer.Id,
            user.Id,
            domainErr.Error())
        interactor.Logger.Log(err.Error())
        return err
    }
    interactor.OrderRepository.Store(order)
    interactor.Logger.Log(fmt.Sprintf(
        "Admin added item '%s' (#%i) to order #%i",
        item.Name, item.Id, order.Id))
    return nil
}
```

La capa de casos de uso para nuestra tienda se compone principalmente de una entidad de usuario y dos casos de uso. La entidad tiene un repositorio, al igual que las entidades de la capa de dominio, porque los usuarios necesitan ser almacenados y cargados desde un mecanismo de persistencia.

Los casos de uso son, como es lógico, funciones, es decir, métodos en la estructura OrderInteractor. Eso no es obligatorio, también podrían realizarse como funciones independientes. Sin embargo, adjuntarlos a una estructura facilita la inyección de ciertas dependencias, como veremos.

El código anterior es un excelente ejemplo para una discusión sobre "qué poner donde" que se encuentra en el corazón de las reflexiones de arquitectura de software. En primer lugar, todas las externalidades deben ser inyectadas por las capas externas en el Organizador de pedidos y en el Agente administrativo del administrador, y las estructuras solo nombran elementos de la capa de casos de uso y hacia adentro. Nuevamente, esto es todo acerca de la Regla de dependencia. La forma en que se configura este paquete, no depende de nada que esté fuera del dominio o de los casos de uso en sí; puede, por ejemplo, probarse utilizando repositorios burlados, o la implementación real del Registrador podría intercambiarse sin problemas, que es, sin la necesidad de cambiar nada en el código anterior.

Bob Martin escribe que los casos de uso "... orquestan el flujo de datos hacia y desde las entidades, y dirigen esas entidades para que utilicen las reglas de negocio de toda la empresa para alcanzar los objetivos del caso de uso".

Si observa, por ejemplo, el método Agregar de OrderInteractor, verá esto en acción. El método hace la orquestación de obtener los objetos requeridos y ponerlos a trabajar de una manera sensata para que el caso de uso se cumpla. Gestiona los casos de error que pueden surgir para este caso de uso específico, e impone ciertas reglas; sin embargo, es importante observar qué reglas. La regla de límite de $ 250 se maneja en la capa de dominio, porque esa es una regla de negocio que trasciende todos los casos de uso. Comprobar, por otro lado, qué usuarios pueden agregar elementos a un pedido es específico del caso de uso; además, contiene una entidad, el Usuario, que no debe molestar a la capa de dominio. Por lo tanto, se maneja en la capa de casos de uso, y se maneja de manera diferente dependiendo de si un usuario normal o un usuario administrador intenta agregar elementos.

Discutamos también cómo se maneja el registro en esta capa. En las aplicaciones de software, todo tipo de registro se lleva a cabo en varias capas. Si bien todas las entradas de registro pueden terminar en un archivo de texto en un disco duro, nuevamente es importante separar los detalles técnicos de los conceptuales. Nuestra capa de casos de uso no conoce los archivos de texto ni los discos duros. Conceptualmente, esta capa simplemente dice: "En cuanto a los casos de uso de la aplicación, sucedió algo interesante, y me gustaría que este evento se registre", donde "conectado" no significa "escrito en algún lugar", simplemente significa "conectado" - sin cualquier pensamiento adicional sobre lo que esto significa en realidad para la implementación.

Por lo tanto, solo proporcionamos una interfaz que satisface las necesidades de los casos de uso e inyectamos la implementación real, de esta manera podemos, en cualquier momento en el futuro, y sin importar cuán compleja sea la aplicación, decidamos comenzar a escribir nuestro registro mensajes en una base de datos en lugar de un archivo plano: siempre que satisfagamos la interfaz que esperan sus llamantes desde la implementación, no necesitamos cambiar ni siquiera una línea dentro de las capas internas.

La forma en que hemos configurado los dos interactores de orden diferentes aquí, surgen incluso más detalles. Si queremos registrar las operaciones de administración en un archivo y las operaciones de usuario normales en otra, esto es muy simple. Simplemente tendríamos que crear dos implementaciones diferentes de Logger, ambas satisfaciendo la interfaz usecases.Logger, e inyectarlas en los interactores en consecuencia.

Otro detalle importante en el código de casos de uso es la estructura del artículo. ¿Ya no tenemos uno en la capa de dominio? ¿Por qué no devolver estos en el método Items ()? Porque es aconsejable no filtrar entidades de dominio en capas de nivel superior. Las entidades pueden llevar consigo no solo datos, sino también comportamiento. Este comportamiento solo debe ser desencadenado por casos de uso. Si, en primer lugar, no exportamos nuestras entidades a las capas superiores, nos aseguramos de que siempre sea así. Las capas superiores solo necesitan una estructura de datos estúpida para hacer su trabajo, por lo tanto, esto es todo lo que debemos ofrecerles.

Al igual que con la capa de dominio, este código muestra cómo una arquitectura limpia ayuda a comprender cómo funciona realmente un software determinado: mientras que solo necesitamos examinar el código de capa de dominio para ver de qué partes está hecho nuestro negocio y qué reglas tiene, solo es necesario examinar el código de casos de uso para ver todas las interacciones posibles entre un usuario y la empresa. Podemos ver que esta aplicación les permite a los clientes agregar artículos a un pedido y enumerar los artículos dentro de un pedido, y que los administradores pueden agregar artículos a un pedido para los clientes. Imprímalo y tendrá una documentación actualizada de todos sus casos de uso en el formato más confiable y preciso posible.

## Las interfaces

En este punto, se dice todo lo que se debe decir, en cuanto al código, sobre nuestro negocio real y nuestros casos de uso de aplicaciones. Veamos qué significa eso para el código de la capa de interfaces. Si bien todos los códigos en las respectivas capas internas lógicamente pertenecen juntos, la capa de interfaces consta de varias partes que existen por separado, por lo tanto, dividiremos el código en esta capa en varios archivos.

Como nuestra tienda debe ser accesible a través de la web, comencemos con el servicio web:

```
$ GOPATH / src / interfaces / webservice.go

package interfaces

import (
    "fmt"
    "io"
    "net/http"
    "strconv"
    "usecases"
)

type OrderInteractor interface {
    Items(userId, orderId int) ([]usecases.Item, error)
    Add(userId, orderId, itemId int) error
}

type WebserviceHandler struct {
    OrderInteractor OrderInteractor
}

func (handler WebserviceHandler) ShowOrder(res http.ResponseWriter, req *http.Request) {
    userId, _ := strconv.Atoi(req.FormValue("userId"))
    orderId, _ := strconv.Atoi(req.FormValue("orderId"))
    items, _ := handler.OrderInteractor.Items(userId, orderId)
    for _, item := range items {
        io.WriteString(res, fmt.Sprintf("item id: %d\n", item.Id))
        io.WriteString(res, fmt.Sprintf("item name: %v\n", item.Name))
        io.WriteString(res, fmt.Sprintf("item value: %f\n", item.Value))
    }
}
```

No vamos a implementar todos los servicios web aquí, porque todos se ven más o menos iguales. En una aplicación real, la adición de un artículo a un pedido y el uso de mostrar el caso de administración, también deben estar disponibles como servicios web, por supuesto.

¡Lo más notable de lo que hace este código es que realmente no hace mucho! Las interfaces, si se hacen bien, tienden a ser simples, porque su tarea principal es simplemente transportar y traducir datos entre capas. Este es el caso aquí. Lo que sucede aquí es que el código hace lo que se necesita para hacer que el hecho de que una llamada HTTP llegó irreconocible para la capa de casos de uso.

Tenga en cuenta que una vez más, la inyección se usa para manejar dependencias. El interactor de órdenes sería el uso real. Ordene el agente en el entorno de producción, pero podría ser burlado en las pruebas unitarias, haciendo que el controlador del servicio web pueda probarse de forma aislada, lo que significa que sus pruebas unitarias solo probarían el comportamiento del controlador del servicio web. sí mismo ("¿realmente usa el parámetro de solicitud 'userId' como el primer parámetro para la llamada a OrderInteractor.Items?").

Vale la pena analizar cómo podría ser un manejador de servicios web completo. Aquí no hay autenticación, solo confiamos en que el parámetro userId de la solicitud sea válido: en una aplicación del mundo real, el manejador del servicio web probablemente extraería al usuario solicitante de la sesión, que se transporta utilizando, por ejemplo, cookies.

Whoa, espera, ya tenemos clientes y usuarios, ¿ahora también tenemos sesiones y cookies? Todo el tiempo estos son más o menos lo mismo?

Bueno, solo más o menos, ese es el punto. Cada uno de ellos vive en un nivel conceptual diferente. Las cookies son un mecanismo de muy bajo nivel, que trata de una bolsa de bytes en la memoria de algunos navegadores y encabezados HTTP. Las sesiones ya son un poco más abstractas, un concepto de diferentes solicitudes sin estado pertenecientes a un cliente, con cookies utilizadas para clasificar los detalles.

Los usuarios ya son de alto nivel, una idea muy abstracta de "una persona identificable que interactúa con la aplicación", con sesiones utilizadas para clasificar los detalles. Y, por último, está el cliente, una entidad que es reconocida en términos comerciales puros, con los usuarios acostumbrados a ... bueno, se entiende la idea.

Recomiendo hacer explícitas estas diferencias en lugar de lidiar con el dolor que surge al usar la misma representación en diferentes niveles conceptuales. Si elige reemplazar el mecanismo de transporte de la sesión de las cookies a los certificados de cliente SSL, solo necesita introducir una nueva biblioteca para los detalles de bajo nivel de estos certificados en su capa de infraestructura, y debe cambiar el código en la capa de interfaces que identifica sesiones basadas en esos detalles de HTTP de bajo nivel: los usuarios y los clientes no son tangentes a este cambio.

También en su capa de interfaces vive el código que crea respuestas HTML a partir de las estructuras de datos que recibe de la capa de casos de uso. En una aplicación real, probablemente se haga usando una biblioteca de plantillas que viva en la capa de infraestructura.

Veamos ahora el último bloque de construcción de nuestra aplicación: persistencia. Tenemos un dominio empresarial en funcionamiento, tenemos casos de uso que ponen en movimiento el dominio, y hemos implementado una interfaz que permite a los usuarios acceder a nuestra aplicación a través de la web. Ahora todo lo que tenemos que hacer es implementar los mecanismos que almacenan nuestros datos comerciales y de aplicaciones en un disco duro, y estamos listos para una oferta pública inicial.

Esto se hace creando las implementaciones concretas de las interfaces del repositorio abstracto de nuestro dominio y las capas de casos de uso. Esta implementación pertenece a la capa de interfaces, ya que los repositorios son una interfaz entre el bajo nivel de las bases de datos, por un lado, y el alto nivel de nuestro negocio, por el otro lado: ¿qué es una secuencia de bytes en un disco duro? el lado debe convertirse en un objeto de entidad en el otro. El trabajo de transformar el uno en el otro es el de un repositorio.

Algunas implementaciones de repositorio pueden estar limitadas, en sus dependencias, a la capa de interfaces y a continuación, por ejemplo cuando se escriben cachés de objetos en tiempo de ejecución puros en memoria, o cuando se burla de un repositorio para una prueba unitaria. La mayoría de los repositorios del mundo real, sin embargo, necesitan hablar con un mecanismo de persistencia externo como una base de datos, probablemente utilizando una biblioteca que maneje la conexión de bajo nivel y los detalles de la consulta, y que viva en la capa de infraestructura del sistema. Por lo tanto, como en otras capas, una vez más debemos asegurarnos de no violar la Regla de dependencia.

¡No es que el repositorio sea independiente de la base de datos! Es consciente del hecho de que habla con una base de datos SQL. Pero está directamente relacionado solo con los aspectos de alto nivel, o podría decirse, "lógicos" de esta conversación. Obtenga datos de esta tabla, coloque datos en esa tabla. Los aspectos de bajo nivel o "físicos" están fuera de su alcance: cosas como conectarse al daemon de la base de datos a través de la red, decidir usar un esclavo para las lecturas y el maestro para las escrituras, manejar los tiempos de espera, etc., son infraestructuras cuestiones.

En otras palabras, a nuestro repositorio le gustaría utilizar una interfaz de nivel razonablemente alto que oculte todos esos desagradables detalles de infraestructura y simplemente hable un poco de SQL a lo que parece ser un servidor que simplemente está ahí y que simplemente funciona.

Creemos una interfaz de este tipo en src / interfaces / repositories.go:

```
type DbHandler interface {
  Execute(statement string)
  Query(statement string) Row
}

type Row interface {
  Scan(dest ...interface{})
  Next() bool
}
```

Esa es realmente una interfaz muy limitada, pero permite todas las operaciones que los repositorios deben realizar: leer, insertar, actualizar y eliminar filas.

En la capa de infraestructura, implementaremos un código de pegamento que usa una biblioteca sqlite3 para hablar realmente con la base de datos, al mismo tiempo que satisfacemos esta interfaz, pero primero, implementemos completamente los repositorios:

```
$ GOPATH / src / interfaces / repositories.go

package interfaces

import (
    "domain"
    "fmt"
    "usecases"
)

type DbHandler interface {
    Execute(statement string)
    Query(statement string) Row
}

type Row interface {
    Scan(dest ...interface{})
    Next() bool
}

type DbRepo struct {
    dbHandlers map[string]DbHandler
    dbHandler  DbHandler
}

type DbUserRepo DbRepo
type DbCustomerRepo DbRepo
type DbOrderRepo DbRepo
type DbItemRepo DbRepo

func NewDbUserRepo(dbHandlers map[string]DbHandler) *DbUserRepo {
    dbUserRepo := new(DbUserRepo)
    dbUserRepo.dbHandlers = dbHandlers
    dbUserRepo.dbHandler = dbHandlers["DbUserRepo"]
    return dbUserRepo
}

func (repo *DbUserRepo) Store(user usecases.User) {
    isAdmin := "no"
    if user.IsAdmin {
        isAdmin = "yes"
    }
    repo.dbHandler.Execute(fmt.Sprintf(`INSERT INTO users (id, customer_id, is_admin)
                                        VALUES ('%d', '%d', '%v')`,
                                        user.Id, user.Customer.Id, isAdmin))
    customerRepo := NewDbCustomerRepo(repo.dbHandlers)
    customerRepo.Store(user.Customer)
}

func (repo *DbUserRepo) FindById(id int) usecases.User {
    row := repo.dbHandler.Query(fmt.Sprintf(`SELECT is_admin, customer_id
                                             FROM users WHERE id = '%d' LIMIT 1`,
                                             id))
    var isAdmin string
    var customerId int
    row.Next()
    row.Scan(&isAdmin, &customerId)
    customerRepo := NewDbCustomerRepo(repo.dbHandlers)
    u := usecases.User{Id: id, Customer: customerRepo.FindById(customerId)}
    u.IsAdmin = false
    if isAdmin == "yes" {
        u.IsAdmin = true
    }
    return u
}

func NewDbCustomerRepo(dbHandlers map[string]DbHandler) *DbCustomerRepo {
    dbCustomerRepo := new(DbCustomerRepo)
    dbCustomerRepo.dbHandlers = dbHandlers
    dbCustomerRepo.dbHandler = dbHandlers["DbCustomerRepo"]
    return dbCustomerRepo
}

func (repo *DbCustomerRepo) Store(customer domain.Customer) {
    repo.dbHandler.Execute(fmt.Sprintf(`INSERT INTO customers (id, name)
                                        VALUES ('%d', '%v')`,
                                        customer.Id, customer.Name))
}

func (repo *DbCustomerRepo) FindById(id int) domain.Customer {
    row := repo.dbHandler.Query(fmt.Sprintf(`SELECT name FROM customers
                                             WHERE id = '%d' LIMIT 1`,
                                             id))
    var name string
    row.Next()
    row.Scan(&name)
    return domain.Customer{Id: id, Name: name}
}

func NewDbOrderRepo(dbHandlers map[string]DbHandler) *DbOrderRepo {
    dbOrderRepo := new(DbOrderRepo)
    dbOrderRepo.dbHandlers = dbHandlers
    dbOrderRepo.dbHandler = dbHandlers["DbOrderRepo"]
    return dbOrderRepo
}

func (repo *DbOrderRepo) Store(order domain.Order) {
    repo.dbHandler.Execute(fmt.Sprintf(`INSERT INTO orders (id, customer_id)
                                        VALUES ('%d', '%v')`,
                                        order.Id, order.Customer.Id))
    for _, item := range order.Items {
        repo.dbHandler.Execute(fmt.Sprintf(`INSERT INTO items2orders (item_id, order_id)
                                            VALUES ('%d', '%d')`,
                                            item.Id, order.Id))
    }
}

func (repo *DbOrderRepo) FindById(id int) domain.Order {
    row := repo.dbHandler.Query(fmt.Sprintf(`SELECT customer_id FROM orders
                                             WHERE id = '%d' LIMIT 1`,
                                             id))
    var customerId int
    row.Next()
    row.Scan(&customerId)
    customerRepo := NewDbCustomerRepo(repo.dbHandlers)
    order := domain.Order{Id: id, Customer: customerRepo.FindById(customerId)}
    var itemId int
    itemRepo := NewDbItemRepo(repo.dbHandlers)
    row = repo.dbHandler.Query(fmt.Sprintf(`SELECT item_id FROM items2orders
                                            WHERE order_id = '%d'`,
                                            order.Id))
    for row.Next() {
        row.Scan(&itemId)
        order.Add(itemRepo.FindById(itemId))
    }
    return order
}

func NewDbItemRepo(dbHandlers map[string]DbHandler) *DbItemRepo {
    dbItemRepo := new(DbItemRepo)
    dbItemRepo.dbHandlers = dbHandlers
    dbItemRepo.dbHandler = dbHandlers["DbItemRepo"]
    return dbItemRepo
}

func (repo *DbItemRepo) Store(item domain.Item) {
    available := "no"
    if item.Available {
        available = "yes"
    }
    repo.dbHandler.Execute(fmt.Sprintf(`INSERT INTO items (id, name, value, available)
                                        VALUES ('%d', '%v', '%f', '%v')`,
                                        item.Id, item.Name, item.Value, available))
}

func (repo *DbItemRepo) FindById(id int) domain.Item {
    row := repo.dbHandler.Query(fmt.Sprintf(`SELECT name, value, available
                                             FROM items WHERE id = '%d' LIMIT 1`,
                                             id))
    var name string
    var value float64
    var available string
    row.Next()
    row.Scan(&name, &value, &available)
    item := domain.Item{Id: id, Name: name, Value: value}
    item.Available = false
    if available == "yes" {
        item.Available = true
    }
    return item
}
```

Te escucho: desde más de un punto de vista, ¡este es un código terrible! Una gran cantidad de duplicaciones, sin manejo de errores y muchos otros olores. Pero el objetivo de este tutorial no es ni el estilo de código ni los patrones de diseño: se trata de la arquitectura de la aplicación, y por lo tanto tomé la libertad de crear un código muy simple que solo tiene que ser sencillo y comprensible, no elegante e inteligente, oh y sí, todavía soy un principiante Go, lo que demuestra.

Observe el mapa de dbHandlers en cada repositorio, eso es aquí para que cada repositorio pueda usar cualquier otro repositorio sin renunciar a Inyección de Dependencia. Si algunos de los repositorios utilizan una implementación de DbHandler diferente que otros, los repositorios que usan otros repositorios no necesitan saber quién usa qué; es una especie de contenedor de inyección de dependencia de un hombre pobre.

Analicemos uno de los métodos más interesantes, DbUserRepo.FindById (). Es un buen ejemplo para ilustrar que, en nuestra arquitectura, las interfaces realmente tienen que ver con la transformación de datos de una capa a otra. FindById lee las filas de la base de datos y produce el dominio y usa las entidades. Deliberadamente hice que la representación de la base de datos del atributo User.IsAdmin fuera más complicada de lo necesario, al almacenarla como varchars "yes" y "no" en la base de datos. En el usuario de la entidad usecases, se representa como un valor booleano, por supuesto. Salvar la brecha de estas representaciones muy diferentes es el trabajo del repositorio.

Las entidades de usuario tienen un atributo de Cliente, que a su vez es una entidad de dominio; el repositorio de usuarios simplemente usa el repositorio del cliente para recuperar la entidad que necesita.

Es fácil imaginar cómo nuestra arquitectura puede ayudarnos cuando la aplicación crece. Al seguir la Regla de Dependencia, podremos volver a trabajar los detalles de la persistencia de la entidad sin la necesidad de tocar las entidades mismas. Podríamos decidir dividir los datos de las entidades de usuario en varias tablas: el repositorio tendrá que ordenar los detalles de reunir una única entidad de varias tablas, pero los clientes de los repositorios no se verán afectados.

## La infraestructura

Como se indicó anteriormente, nuestros repositorios ven "The Database" como un resumen donde se pueden enviar consultas SQL y se pueden recuperar las filas. No les importan los problemas de infraestructura, como conectarse a la base de datos o incluso averiguar qué base de datos usar. Esto se hace en src / infrastructure / sqlitehandler.go, donde la interfaz DbHandler de alto nivel se implementa utilizando medios de bajo nivel:

```
$ GOPATH / src / infrastructure / sqlitehandler.go

package infrastructure

import (
    "database/sql"
    "fmt"
    _ "github.com/mattn/go-sqlite3"
    "interfaces"
)

type SqliteHandler struct {
    Conn *sql.DB
}

func (handler *SqliteHandler) Execute(statement string) {
    handler.Conn.Exec(statement)
}

func (handler *SqliteHandler) Query(statement string) interfaces.Row {
    rows, err := handler.Conn.Query(statement)
    if err != nil {
        fmt.Println(err)
        return new(SqliteRow)
    }
    row := new(SqliteRow)
    row.Rows = rows
    return row
}

type SqliteRow struct {
    Rows *sql.Rows
}

func (r SqliteRow) Scan(dest ...interface{}) {
    r.Rows.Scan(dest...)
}

func (r SqliteRow) Next() bool {
    return r.Rows.Next()
}

func NewSqliteHandler(dbfileName string) *SqliteHandler {
    conn, _ := sql.Open("sqlite3", dbfileName)
    sqliteHandler := new(SqliteHandler)
    sqliteHandler.Conn = conn
    return sqliteHandler
}
```

(Nuevamente, manejo de errores cero, entre otras cosas, para mantener fuera el código que no contribuye a las ideas arquitectónicas).

Usando la biblioteca sqlite3 de Yasuhiro Matsumoto, este código de infraestructura implementa la interfaz DbHandler que permite a los repositorios hablar con la base de datos sin la necesidad de jugar con detalles de bajo nivel.

## Poniendolo todo junto

Eso es todo, todos nuestros componentes arquitectónicos están en su lugar. Reunámoslos en main.go:

```
$ GOPATH / main.go

package main

import (
    "usecases"
    "interfaces"
    "infrastructure"
    "net/http"
)

func main() {
    dbHandler := infrastructure.NewSqliteHandler("/var/tmp/production.sqlite")

    handlers := make(map[string] interfaces.DbHandler)
    handlers["DbUserRepo"] = dbHandler
    handlers["DbCustomerRepo"] = dbHandler
    handlers["DbItemRepo"] = dbHandler
    handlers["DbOrderRepo"] = dbHandler

    orderInteractor := new(usecases.OrderInteractor)
    orderInteractor.UserRepository = interfaces.NewDbUserRepo(handlers)
    orderInteractor.ItemRepository = interfaces.NewDbItemRepo(handlers)
    orderInteractor.OrderRepository = interfaces.NewDbOrderRepo(handlers)

    webserviceHandler := interfaces.WebserviceHandler{}
    webserviceHandler.OrderInteractor = orderInteractor

    http.HandleFunc("/orders", func(res http.ResponseWriter, req *http.Request) {
        webserviceHandler.ShowOrder(res, req)
    })
    http.ListenAndServe(":8080", nil)
}
```

Debido a nuestro uso excesivo de la inyección de dependencia, es necesario realizar algunos trabajos de construcción antes de que los elementos básicos de nuestra aplicación puedan comenzar a moverse. Nuestros repositorios deben ser inyectados con una implementación de DbHandler, y a su vez, se inyectan en el interactor de casos de uso. El interactor se inyecta en el controlador del servicio web, que luego se configura en el servidor para una ruta específica. Por fin, el servidor http comienza.

Las cajas en cajas en cajas, y cada una se pueden intercambiar con algo que funciona completamente diferente bajo el capó: siempre que sirva la misma API, funcionará.

Podemos usar el siguiente SQL para crear un conjunto mínimo de datos en /var/tmp/production.sqlite:

```
CREATE TABLE users (id INTEGER, customer_id INTEGER, is_admin VARCHAR(3));
CREATE TABLE customers (id INTEGER, name VARCHAR(42));
CREATE TABLE orders (id INTEGER, customer_id INTEGER);
CREATE TABLE items (id INTEGER, name VARCHAR(42), value FLOAT, available VARCHAR(3));
CREATE TABLE items2orders (item_id INTEGER, order_id INTEGER);

INSERT INTO users (id, customer_id, is_admin) VALUES (40, 50, "yes");
INSERT INTO customers (id, name) VALUES (50, "John Doe");
INSERT INTO orders (id, customer_id) VALUES (60, 50);
INSERT INTO items (id, name, value, available) VALUES (101, "Soap", 4.99, "yes");
INSERT INTO items (id, name, value, available) VALUES (102, "Fork", 2.99, "yes");
INSERT INTO items (id, name, value, available) VALUES (103, "Bottle", 6.99, "no");
INSERT INTO items (id, name, value, available) VALUES (104, "Chair", 43.00, "yes");

INSERT INTO items2orders (item_id, order_id) VALUES (101, 60);
INSERT INTO items2orders (item_id, order_id) VALUES (104, 60);
```

Ahora, podemos iniciar la aplicación y apuntar nuestro navegador a http: // localhost: 8080 / orders? UserId = 40 & orderId = 60. El resultado debería ser:

```
item id: 101
item name: Soap
item value: 4.990000
item id: 104
item name: Chair
item value: 43.000000
```

Y con esto, es hora de darnos una palmadita en el hombro.

## Pensamientos posteriores

Lo cual no significa que la aplicación no pueda mejorarse aún más. Por ejemplo, los repositorios que usan otros repositorios están actualmente limitados porque todos los repositorios deben ser repositorios de DbHandler; si decidimos almacenar elementos en un MongoDB mientras mantenemos los pedidos en una base de datos SQL relacional, entonces nuestro DbOrderRepo no puede crear el DbItemRepo de la manera en que lo hace; la solución sería crear un contenedor de registro o inyección de dependencia que proporcione los repositorios completos, no solo los manejadores de db.

Sin embargo, hemos creado una arquitectura que permite dichos cambios fácilmente. Solo partes muy específicas de las aplicaciones necesitarían ser cambiadas, sin riesgo de romper casos de uso o lógica de dominio. Cuál es la belleza que es The Clean Architecture.

## Expresiones de gratitud

Este tutorial no existiría si "el tío" Bob Martin no nos enseñara inquietamente cómo desarrollar software y arquitectura de software.

Muchas personas de la lista de correo de golang-nuts dieron comentarios valiosos, entre ellos, sin ningún orden en particular: Gheorghe Postelnicu, Hannes Baldursson, Francesc Campoy Flores, Christoph Hack, Gaurav Garg, Paddy Foran, Sanjay Menakuru, Larry Clapp, Steven Degutis, Sanjay , Jesse McNelis, Mateusz Czapliński y Rob Pike. Jon Jagger ha sido nuevamente un mentor crítico y útil.
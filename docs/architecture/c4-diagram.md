# Esquema de contexto — C4 nivel 1

El esquema representa a Zulip, sus usuarios y los servicios externos
que pueden participar según la configuración del despliegue.
Los servicios externos no forman parte de las mejoras propuestas.

```mermaid
C4Context
      title System Context diagram for Zulip

      Person(member, "Miembro", "Miembro de la organización de trabajo.")
      Person(admin, "Administrador", "Administrador de la organización de trabajo")

      %% 2. Core System
      System(zulip, "Zulip", "Comunicación por canales, temas y mensajes privados.")

      %% 3. External Systems
      System_Ext(smtp, "Sistema de correo electrónico", "Notificaciones y correo")
      System_Ext(auth, "Proveedor de identidad", "Autenticación externa")
      System_Ext(other, "Servicios e integraciones externas", "Webhooks, bots, APIs y aplicaciones de terceros")
      SystemDb_Ext(file, "Servicio de almacenamiento", "Maneja archivos adjuntos.")

     %% Relationships
      Rel(member, zulip, "Lee y envía mensajes, navega y busca información")
      Rel(admin, zulip, "Gestiona usuarios, permisos, configuraciones")
      BiRel(smtp, zulip, "Envía y recibe correo")
      BiRel(file, zulip, "Guarda y recupera archivos")
      Rel(zulip, auth, "Solicita autenticación")
      Rel(zulip, other, "Intercambia eventos y mensajes")

      UpdateRelStyle(member, zulip, $offsetY="-30", $offsetX="-200")
      UpdateRelStyle(admin, zulip, $offsetX="-80")
      UpdateRelStyle(smtp, zulip, $offsetX="-50", $offsetY="20")
      UpdateRelStyle(file, zulip, $offsetX="-50", $offsetY="100")

      UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")

```

# Esquema de contenedores — C4 nivel 2

El esquema representa los contenedores que forman parte de Zulip. La cual hace referencia a lo expuesto en [su documentación](https://zulip.readthedocs.io/en/latest/overview/architecture-overview.html#components)

```mermaid
C4Container
    title Container diagram for Zulip

    Person(user, "Usuario", "Participa en conversaciones de equipo")

    System_Boundary(zulip, "Zulip") {
        Container(web, "Aplicación Web", "JavaScript / TypeScript", "Interfaz de chat")
        Container(mobile, "Aplicación móvil", "Flutter", "Cliente iOS y Android")
        Container(nginx, "NGINX", "Servidor web / proxy", "Archivos estáticos y enruta requests")
        Container(django, "Servidor de Aplicación Django", "Python / Django", "Lógica de negocio, autenticación y APIs")
        Container(tornado, "Servidor de Eventos Tornado", "Python / Tornado", "Entrega de eventos en tiempo real")
        Container(workers, "Background Workers", "Python", "Procesa tareas asíncronas y notificaciones")
        ContainerDb(postgres, "PostgreSQL", "Base de datos Relacional", "Información persistente de la aplicación")
        ContainerDb(memcached, "Memcached", "Cache", "Caché de data accesada frecuentemente")
        ContainerDb(redis, "Redis", "Almacenamiento de datos en memoria", "Información temporal y Rate Limit")
        ContainerQueue(rabbitmq, "RabbitMQ", "Broker de mensajes", "Distribución de eventos y jobs asíncronos")
    }

    System_Ext(email, "Sistema de correo electrónico", "Notificaciones y correo")
    System_Ext(push, "Servicio de notificaciones push", "Sends mobile notifications")

    Rel(user, web, "Usa", "HTTPS")
    Rel(user, mobile, "Usa", "HTTPS")
    Rel(web, nginx, "Envía requests", "HTTPS")
    Rel(mobile, nginx, "Invoca APIs", "HTTPS")
    Rel(nginx, django, "Enruta HTTP requests", "uWSGI")
    Rel(nginx, tornado, "Enruta requests en tiempo real", "HTTP / WebSocket")
    Rel(nginx, web, "Sirve recursos estáticos", "HTTPS")
    Rel(django, postgres, "Lee y escribe", "SQL")
    Rel(django, memcached, "Almacena objetos en caché", "Protocolo de caché")
    Rel(django, redis, "Usa datos temporales", "Protocolo de Redis")
    Rel(django, rabbitmq, "Publica jobs y eventos", "AMQP")
    Rel(workers, rabbitmq, "Consume jobs", "AMQP")
    Rel(workers, postgres, "Lee y escribe", "SQL")
    Rel(tornado, rabbitmq, "Recibe eventos en tiempo real", "AMQP")
    Rel(workers, email, "Envía notificaciones", "SMTP / API")
    Rel(workers, push, "Envía notificaciones push", "API")


```

# Esquema de componentes — C4 nivel 3 - Servidor de Aplicación Django


Este esquema de componentes representa la aplicación Djando de Zulip, así como las dependencias internas que utiliza.

```mermaid


C4Component
    title Zulip - Componentes del Django Backend

    ContainerDb(postgres, "PostgreSQL", "Base de datos Relacional", "Almacena datos persistentes de la aplicación")
    ContainerDb(memcached, "Memcached", "Cache", "Almacena datos en caché")
    Container(redis, "Redis", "Almacenamiento de datos en memoria", "Información temporal y Rate Limit")
    Container(rabbitmq, "RabbitMQ", "Broker de mensajes", "Distribución de eventos y jobs asíncronos")
    Container(workers, "Background Workers", "Python", "Processes asynchronous jobs")
    Container(tornado, "Tornado Server", "Python", "Delivers real-time events")

    Container_Boundary(django, "Django Application Server") {
        Component(views, "HTTP Views / API", "Django", "Maneja requests HTTP requests y endpoints API")
        Component(auth, "Autenticación and Autorización", "Python", "Valida usuarios, sesiones y permisos")
        Component(actions, "Lógica de Negocio", "Python", "Ejecuta operaciones de la aplicación")
        Component(models, "Modelos de datos", "Django ORM", "Define entidades y operaciones de la base de datos")
        Component(events, "Manejo de eventos", "Python", "Crea y programa eventos")
        Component(shared, "Librerías compartidas", "Python", "Brinda utilidades comunes")
    }

    Rel(views, auth, "Valida requests")
    Rel(views, actions, "Invoca operaciones")
    Rel(views, shared, "Usa")
    Rel(actions, models, "Lee y modifica entidades")
    Rel(actions, events, "Programa eventos")
    Rel(actions, shared, "Usa")
    Rel(auth, models, "Recupera datos de usuario")
    Rel(models, postgres, "Lee y escribe")
    Rel(shared, memcached, "Usa caché")
    Rel(shared, redis, "Usa almacenamiento temporal")
    Rel(shared, rabbitmq, "Publica jobs y eventos")
    Rel(events, shared, "Usa servicios de publicación de eventos")
    Rel(workers, rabbitmq, "Consume jobs")
    Rel(tornado, rabbitmq, "Recibe eventos")


```

# Esquema de componentes — C4 nivel 3 - Servidor de Eventos Tornado
Este esquema de componentes representa la aplicación de eventos Tornado de Zulip, así como las dependencias internas que utiliza.

```mermaid


C4Component
    title Zulip - Componentes del sistema de eventos en tiempo real

    Container(nginx, "NGINX", "Servidor Web / Proxy", "Enruta requests en tiempo real a Tornado")
    Container(rabbitmq, "RabbitMQ", "Broker de Mensajes", "Provee la cola de notify_tornado")
    Container(django, "Server de Aplicación Django", "Python / Django", "Registra colas de eventos y genera el estado inicial del cliente")
    Container(web, "Clientes Web y Móvil", "JavaScript / Flutter", "Recibe actualizaciones de la aplicación en tiempo real")

    Container_Boundary(tornado, "Sistema de eventos en tiempo real Tornado") {

        Component(api, "Handlers de eventos HTTP", "Tornado / Python", "Maneja el registro de clientes y requests para recuperación de eventos")

        Component(queue_manager, "Administrador de la cola de Eventos", "Python", "Crea y mantiene colas de eventos individuales para clientes conectados")

        Component(rabbit_consumer, "Consumidor de eventos de RabbitMQ", "Python / AMQP", "Consume notificaciones de la cola notify_tornado")

        Component(dispatcher, "Dispatcher de eventos", "Python", "Enruta eventos que ingresan a las colas de los usuarios")

        Component(longpoll, "Long-Polling Handler", "Tornado / Python", "Mantiene requests HTTP abiertas hasta que los eventos estén disponibles")

        Component(queue_lifecycle, "Administrador del ciclo de vida de las colas", "Python", "Maneja acknowledgments de eventos, expiración y garbage collection")
    }

    Rel(web, nginx, "Solicita y recibe eventos", "HTTPS")
    Rel(nginx, api, "Reenvía /json/register y /json/events", "HTTP")
    Rel(django, api, "Solicita registro de colas y recuperación de eventos", "HTTP")
    Rel(rabbitmq, rabbit_consumer, "Entrega notificaciones de mensajes", "AMQP")

    Rel(api, queue_manager, "Crea y accede colas de eventos")
    Rel(api, longpoll, "Maneja polling requests de eventos")
    Rel(rabbit_consumer, dispatcher, "Pasa los eventos recibidos")
    Rel(dispatcher, queue_manager, "Distribuye eventos a sus respectivas colas")
    Rel(longpoll, queue_manager, "Revisa eventos pendientes")
    Rel(queue_manager, queue_lifecycle, "Maneja el estado de la cola")
    Rel(longpoll, web, "Retorna eventos en respuestas HTTP", "HTTPS")
    Rel(queue_lifecycle, queue_manager, "Elimina colas y eventos expirados")


```
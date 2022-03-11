### **Explicación conceptual del patrón**
En el patron observador hay un objeto que llamamos subject el cual mantiene una lista de sus suscriptores que son llamados observadores. Este subject notifica a los observadores automáticamente si cualquier estado cambia y lo hacen a través de un llamado de sus métodos.

### **Explicación de la implementación del patrón.**
Primero debemos definir el objeto subject con sus métodos. Esta es a la clase a la que se van a suscribir. Ella cuenta con una lista de suscriptores y los métodos para agregar, eliminar o notificarlos.
Luego definimos el objeto observer que es la clase que se suscribe a subject. Esta deja crear un nuevo observador y también cuenta con un método destroy y otro notificar que significa que este recibe y actualiza la noticia.
Cada uno de estos objetos funcionan independientemente pero para que estos estén relacionados, el observador se debe suscribir al sujeto como dice el patron observador, y consecuentemente, el subject va a notificar a los observadores automáticamente si cualquier estado cambia. 

### **Tutorial que muestre cómo usar el patrón mediante un ejemplo. No olvides indicarle al usuario cómo compilar el código, cómo probarlo y si desea adicionar más subjects y/o observer cómo lo podría hacer.**
En el ejemplo que hice el subject es un mail que envía noticias a sus observadores, y los observadores son personas que se suscriben al mail. Cada vez que hay una noticia nueva, mail notifica al observador entonces los clientes o suscriptores la reciben. El subject mail tiene los métodos noticia nueva para enviar las noticias, destruir, suscribir observador y desuscribir observador.

Para compilar el código, se debe abrir la terminal y ejecutar el comando gcc -Wall -c para todos los archivos .c entonces ej/cliente.c -o cliente.o luego observer/observer.c -o observer.o  luego observer/subject.c -o subject.o luego ej/mail.c -o mail.o  y por ultimo ejecutamos el main gcc -Wall -c ej/main.c -o main.o. Después de hacer esto, corremos un comando con todos los .o que creamos y lo almacenamos en una variable, yo decidí llamarla .exe: gcc -Wall main.o subject.o observer.o mail.o cliente.o -o exe. Por ultimo, ejecutamos el .exe con el siguiente comando: ./exe

Al hacer esto, se retorna algo como: [nombre del suscriptor] just subscribed to [titulo del mail] cuando un usuario nuevo se suscribe al mail
también puede salir algo como: "Noticia de ultima hora de [titulo del mail]" cuando se hace una actualizacion del subject
o algo como [nombre del suscriptor] just received [titulo del mail] cuando el observer recibe la actualizacion.

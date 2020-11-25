
> # Descripción
Un servidor web es un programa que almacena, procesa y entrega páginas web a los
usuarios que las solicitan
(ver figura 1)
. La comunicación se realiza mediante el protocolo de
transferencia de hipertexto (HTTP) y HTTP Seguro (HTTPS). Las páginas web pueden estar
formadas por contenido estático que incluye documentos HTML, imágenes y hojas de estilo

> # Reglas

Las reglas de HTTP son claras HTTP sobre la forma cómo se comunican un cliente y
un servidor. Por lo que debe tener en cuenta que solo los clientes pueden realizar solicitudes
HTTP a los servidores HTTP, y
estos solo pueden responder a la solicitud de un cliente
HTTP. Cuando los clientes solicitan un archivo deben proporcionar la URL del archivo, y el
servidor debe responder todas las solicitudes HTTP, y si no encuentra la página solicitada,
debe hacerlo con un mensaje de error.


> # Consideraciones Importantes
Es importante tener en consideración que ni el servidor ni el cliente recuerdan las
comunicaciones anteriores cuando utilizan HTTP. Por lo que, por ejemplo, el servidor no
puede recordar una contraseña que ingresó o recordar su prog
reso en una transacción
incompleta, debe implementar el código necesario para efectuar este tipo de operaciones.
Tanto el funcionamiento HTTP como HTTPS es similar en cuanto a los aspectos
mencionados. La principal diferencia radica en que HTTPS realiza
las comunicaciones de forma encriptada utilizando SSL



> # Requerimientos
Desarrollar un servidor web utilizando Java como lenguaje de programación que utilice los
protocolos HTTP y HTTPS. El contenido que servirá de forma prioritaria será HTML,
imágenes y CSS, y deberá permitir navegar en sitio simple, manteniendo el estado de la
operación si es necesario. La funcionalidad del servidor se probará usando cualquiera de los
principales servidores web.
Este caso de uso responde a la necesidad de cumplimentar lo regulado en la Instrucción 18/ V- 132 de la DGT y en el [RD 159/2021, de 16 de marzo, por el que se regulan los servicios de auxilio en las vías públicas](https://www.boe.es/boe/dias/2021/03/17/pdfs/BOE-A-2021-4194.pdf), en el que se obliga a los nuevos dispositivos de la señal V-16, a enviar un mensaje a la plaraforma DGT3.0. Se detalla por tanto, la comunicación entre la nube del fabricante de estos dispositivos y la plataforma DGT3.0

Así mismo, las empresas que esten interesadas en consumir esta información podrán hacerlo con la siguiente [documentación](https://gitlab.cmobility30.es/dgt3.0_esp/caso-de-uso-4/-/wikis/home).


Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL (URL base):

> https://dgt30v16input-dev.cmobility30.es

## Publicación

Para **publicar** información se dispone una API REST:

###  Identificación en el servicio

Para llevar a cabo las operaciones del API es necesario obtener un token de sesión que caducará de forma aleatoria a lo largo de la misma. La operación de identifiación está descrita en la [siguiente documentación](publicacion/identificacion)

- Los detalles de las tablas maestras y datos que pueden componer el evento:

> [Tablas Maestras](publicacion/Tablas-Maestras)

- Información relativa al evento que se debe enviar:

> [Evento](publicacion/Evento)
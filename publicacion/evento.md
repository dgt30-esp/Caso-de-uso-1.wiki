La conjunto de los atributos del mensaje se encuentra descrita en el mensaje

```json
{
	"message_ver" : "1.0",
	"idcompany":"v16.example.com",
	"token": "asdfasdfasdfasdf",
	"actionid": "1",
	"event_detection_type":1,
	"detection_time": "2020-02-24 07:17:27",
	"lon": -3.5 ,
	"lat": 40.5,
	"device_event_type": 1,
	"device_event_type_value": 1,
	"information_quality": 1,
	"heading": 100,
	"station_type": 1,
	"speed": 0,
	"ambient_temperature": 25,
	"lane_position": 1,
	"use": 1
}
```

Atributo| Significado
|--|--|
idcompany | Common Name del certificado de cliente
actionid | Identificador único del evento anonimizando al dispositivo de origen,desde la activación a la desactivación
token | Token generado para plataforma cliente durante la autenticación
detection_time|  Timestamp del instante en el que ocurre el evento, en formato ISO  8601 YYYY-MM-DDTHH:MM:SSZ
lon | Longitud geográfica del evento en coordenadas WGS84
Lat | Latitud geográfica del evento en coordenada WGS84
device_event_type | Tipo de evento con la plataforma 1 – Vehículo detenido
device_event_type_value | Valor del tipo de evento. 1 – activación; 2 – activado; 3 - desactivación
information_quality|  Precisión GPS estimada en metros
heading|  Orientación del vehículo en grados desde el Norte hacia el Este
speed|  Velocidad, en nuestro caso 0, ya que el vehículo debe estar en reposo
use|  Uso correspondiente al modo de transporte
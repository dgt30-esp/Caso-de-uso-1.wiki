Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.


#### Tipos de Eventos

- Method: GET

- URL: {baseUrl}/v1/mastertables/device_event_types

- Devuelve lista de elementos (id, description)
  
```json

{
  "info_code": "infoid_example",
  "info_desc": "infodesc_example",
  "data": [
    {
      "id": 1,
      "description": "example"
    }
  ]
}

```

#### Valores de los tipos de eventos

- Method: GET

- URL: {baseUrl}/v1/mastertables/device_event_types_values

- Devuelve lista de elementos (id, description)
  
```json
{
  "info_code": "infoid_example",
  "info_desc": "infodesc_example",
  "data": [
    {
      "id": 1,
      "description": "example"
    }
  ]
```


#### Tipos de informaciones devueltas

- Method: GET

- URL: {baseUrl}/v1/mastertables/infos

- Devuelve lista de elementos (id, description)

```json
{
  "info_code": "infoid_example",
  "info_desc": "infodesc_example",
  "data": [
    {
      "id": 1,
      "description": "example"
    }
  ]
}
```


  ```
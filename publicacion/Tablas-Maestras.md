Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.


#### Tipos de Usos

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getUses**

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

#### Tipos de Estaciones de envío

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getStationTypes**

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

#### Tipos de carriles

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getLanePositions**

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

#### Tipos de tipos de dispositivos de eventos 

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getDeviceEventTypes**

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

#### Tipos de tipos de eventos detectados

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getEventDetectionTypes**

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

#### Tipos de informaciones

- Method: GET

- URL: {baseUrl}/masterTables/v1/**getInfos**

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
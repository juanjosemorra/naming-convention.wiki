# Definición de nombres de recursos:

Un recurso es una presentación de un modelo que se identifica de manero única. Se debe entender que dicha representación **NO** debe ser la representación explicita de una entidad de base de datos.

### Los nombres de los recursos deben ser sustantivos preferentemente en plural y no verbos.
_**Correcto:**_ `http://api.example/customers`

_**Incorrecto:**_ `http://api.example/getcustomers`

_**Incorrecto:**_ `http://api.example/customers/getlist`


El movito por el cual los sustantivos deberían ser preferiblemente en plurar se debe a que las uri representan colecciones de datos.
En el caso de necesitar nombres compuestos se debe utilizar un guión medio.
_**Ejemplo:**_ `http://api.example/premium-customers`


### Categorias de recursos:
1. Collection: Listado de recursos: `http://api.example/customers`

1. Instance/Document: Recurso particular: `http://api.example/customers/{customerId}`
1. Controller: Representación de acciones que no modifican el estado de un recurso o modelado de una acción.

    **_Ejecutar proceso batch:_** `http://api.example/customers/notification`

    **_Ejecutar vuelco de datos batch:_** `http://api.example/customers/bulk`
			

### Granularidad del recurso:
Se puede medir en dos dimensiones: 
1. Modelado grueso: Cubrir operaciones para toda una entidad, ejemplo: `http://api.example/customers/{customerId}`
1. Modelado fino: Cubrir operaciones para clasificaciones más especificas de una entidad, ejemplos:
 
    `http://api.example/premium-customers/{customerId}`

    `http://api.example/base-customers/{customerId}`



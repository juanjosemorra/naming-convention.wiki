### Directrices de nomenclatura de campos
Las siguientes reglas describen las pautas de nomenclatura para campos.:

- No utilice campos de instancia que sean públicos o protegidos.
- Evite acceder de forma directa a los campos, siempre debería hacerlo a tráves de las propiedades `get` y `set`. Los accesos de propiedad permiten mejoras posteriores, como la creación de un objeto a pedido, al usar la propiedad o al recibir una notificación de cambio de propiedad.

- Utilice la palabra clave `const` para declarar campos constantes que no cambiarán. Los compiladores de lenguaje guardan los valores de los campos constantes directamente en el código de llamada.

- Utilice campos públicos estáticos de solo lectura (`static readonly`) para instancias de objetos predefinidos. Si hay instancias predefinidas de un objeto, declárelas como campos públicos estáticos de solo lectura del propio objeto.

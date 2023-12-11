### Directrices de nomenclatura de tipos de enumeración
Las siguientes reglas describen las pautas de nomenclatura para las enumeraciones:

- No utilice un sufijo `Enum` en los nombres de tipo **Enum**.
- Use un nombre singular para la mayoría de los tipos de **Enum**, pero use un nombre plural para los tipos de **Enum** que son campos de bits.
- Siempre agregue el atributo  `[Flags]` para un tipo de enumeración de campo de bits.

#### Importante:
Nunca debe crear un tipo de enumeración cuyo tipo subyacente no sea `Integer` o `Char`. Aunque puede crear un tipo de enumeración de este tipo mediante la reflexión, las llamadas a métodos que usan el tipo resultante no son confiables y también pueden generar excepciones adicionales.


Para más información visitar [Clase Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum?redirectedfrom=MSDN&view=net-6.0)

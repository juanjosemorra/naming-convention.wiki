### Pautas de nomenclatura de parámetros
Las siguientes reglas describen las pautas de nomenclatura para los parámetros:

- Utilice la menor cantidad de parámetros posibles aprovechando la posibilidad de usar objetos. De esta forma, logrará una firma más simple y evitara refactorizar todas las llamadas al momento de agregar nuevos parámetros.

> Ejemplo:
> > * `GetCustomersByFilter(Filter filter)`
> > * `GetCustomersByFilter(string name, string surname)`

- Utilice nombres de parámetros descriptivos. Los nombres de los parámetros deben ser lo suficientemente descriptivos para que el nombre del parámetro y su tipo puedan usarse para determinar su significado en la mayoría de los escenarios. Por ejemplo, las herramientas de diseño visual que brindan ayuda sensible al contexto muestran los parámetros del método al desarrollador mientras escribe. Los nombres de los parámetros deben ser lo suficientemente descriptivos en este escenario para permitir que el desarrollador proporcione los parámetros correctos.
- Utilice nombres que describan el significado de un parámetro en lugar de nombres que describan el tipo de un parámetro. Las herramientas de desarrollo deben proporcionar información significativa sobre el tipo de parámetro. Por lo tanto, el nombre de un parámetro se puede utilizar mejor describiendo el significado. Utilice nombres de parámetros basados en tipos con moderación y solo cuando sea apropiado.
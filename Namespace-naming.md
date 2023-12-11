# Directrices de nomenclatura de espacios de nombres
La regla general para nombrar espacios de nombres es usar el nombre de la empresa seguido del nombre de la tecnología y, opcionalmente, la característica y el diseño de la siguiente manera.

`CompanyName.TechnologyName[.Feature][.Design]`

**Por ejemplo:**

```
Microsoft.Media
Microsoft.Media.Design
```
Use nombres de espacios de nombres en plural si es semánticamente apropiado. Por ejemplo, use `System.Collections` en lugar de `System.Collection`. Las excepciones a esta regla son las marcas y las abreviaturas. Por ejemplo, use `System.IO` en lugar de `System.IOs`.

No utilice el mismo nombre para un espacio de nombres y una clase. Por ejemplo, no proporcione tanto un espacio de `Debug` nombres como una clase `Debug`.

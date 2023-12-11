### Directrices de nomenclatura de propiedades
Las siguientes reglas describen las pautas de nomenclatura para las propiedades:

- Use un sustantivo o una frase nominal para nombrar propiedades.

- Considere crear una propiedad con el mismo nombre que su tipo subyacente. Por ejemplo, si declara una propiedad denominada `Color`, el tipo de propiedad también debería ser `Color`.



##### Uso correcto de la propiedad Color:
```
public class Control 
{
   public Color Color 
   { 
      get {// Insert code here.} 
      set {// Insert code here.} 
   }
}
```

##### Uso incorrecto de la propiedad Color:
```
public class Control 
{
   public int Color 
   { 
      get {// Insert code here.} 
      set {// Insert code here.}  
   }
}
```

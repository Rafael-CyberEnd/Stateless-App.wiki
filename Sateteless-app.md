Stateless son widgets cuyo estado no puede cambiar a través del tiempo. En otras palabras, no contienen ningún estado mutable que se necesite rastrear. son útiles cuando la parte de la interfaz de usuario que está describiendo no depende de nada más que la información de configuración en el objeto mismo y el BuildContext en el que se infla el widget. Para composiciones que pueden cambiar dinámicamente, por ejemplo, debido a que tienen un estado controlado por reloj interno, o dependiendo de algún estado del sistema, considere usar StatefulWidget.

![image](https://user-images.githubusercontent.com/77692110/194120293-17f9611b-ba17-4203-bb3c-5601f062be09.png)

la intención de esta practica era crear una app de tipo stateless creando widgets card y reutilizar el código.   
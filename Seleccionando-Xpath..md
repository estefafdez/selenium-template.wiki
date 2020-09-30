El complemento que usaremos para seleccionar y evaluar xPath es: https://chrome.google.com/webstore/detail/chropath/ljngjbnaijcbncmcnjfhigebomdlkcjo

## ¿Qué es un Xpath?

XPath (XML Path Language) es un lenguaje que permite recuperar información de un documento XML definiendo una sintaxis para establecer partes en un documento XML, permitiendo navegar a través de sus elementos y atributos, además permite manipular de forma básica booleanos, números y cadenas.

Nosotros usaremos este lenguaje adaptado a Selenium pudiendo así buscar elementos dentro de una web. Para poder hacer esto, necesitamos Cgropath como extensión en el navegador.  ChroPath es una extensión que nos permite buscar elementos haciendo simplemente encima del elemento a buscar click con el botón derecho y darle a inspeccionar elemento. Además nos permite evaluar expresiones tanto Xpath como CSS para comprobar que la expresión que hemos construido es correcta.

## ¿Cómo podemos seleccionar entonces el Xpath de la barra de búsqueda de la mejor forma? Ejemplo con la web de google. 

- Primero abrimos http://www.google.com en nuestro navegador, seleccionamos un elemento y hacemos click en el botón derecho y le damos a inspeccionar elemento.
- Cuando se nos abran las dev tools, buscamos ChroPath. 
- Al volver a inspeccionar el elemento podremos ver en Chropath varias opciones: 

```
- Rel XPath
- Abs XPath
- CSS sel...
```

El xPath relativo es el que nos interesaría pero vamos a intentar crearlo nosotros en lugar de utilizar xPath auto-generados. 

- Vamos a seleccionar el cuadro de búsqueda de Google. 
- Vemos dentro del DOM que el elemento que queremos seleccionar está incluido en un DIV con un ID, por lo tanto es lo que usaremos para encontrarlo. Un Xpath siempre comienza con // seguido de el elemento que queremos buscar, en este caso el DIV y dentro de ese DIV buscamos un ID (que ya sabemos) indicando el nombre siempre entre comillas simples. La expresión Xpath nos quedaría de la siguiente forma:

`//div[@id=’sb_ifc0′]`

- Si le damos click a evaluar vemos que el elemento se encuentra pero que dentro de él hay otro sub-nivel que podríamos usar para tener más precisión, para ello evaluaremos el elemento hijo dentro de ese DIV usando / para identificar que es el hijo dentro de ese DIV. Este hijo DIV también tiene un ID que podremos usar para identificarlo. Siguiendo los pasos previos que hemos comentado, la nueva expresión por tanto quedaría así:

`//div[@id=’sb_ifc0′]/div[@id=’gs_lc0′]`

- Si en el campo de selectors escribimos la expresión se evaluará y nos dirá los resultados que ha encontrado dentro de la web. 

Este ha sido un elemento fácil de seleccionar, pero, ¿cómo hacemos por ejemplo para seleccionar un elemento que contenta un texto concreto que queramos buscar? Usando **contains** dentro de nuestra expresión Xpath.

Vamos a buscar el link: Publicidad en el footer de la web de Google usando una expresión Xpath con contains. 

La expresión Xpath quedaría de la siguiente forma:

`//a[@class=’_Gs’ and contains(., “Publicidad”)]`

Hemos visto que el elemento está dentro de un a (si el a no tuviera clase, cogeríamos la clase padre span para buscar ese elemento). Dentro de ese a podemos encontrar el texto “Publicidad” que es el que queremos encontrar. Para indicar el texto que queremos encontrar pondremos que, además de la clase de nuestro elemento a deba contener el texto “Publicidad”. Cuando vamos a escribir un texto a buscar, éste siempre va entre comillas dobles.

Una vez que tenemos la expresión, volvemos a evaluar con ChroPath para comprobar que se selecciona el elemento que estábamos buscando.

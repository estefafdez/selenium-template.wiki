En Selenium hay varios tipos de elementos complejos con los que nos vamos a encontrar, uno de ellos son los iFrames. 

## ¿Cómo identificamos un iframe?

Al inspeccionar el DOM de la página, veremos dentro de ella un nuevo HTML con dentro una etiqueta iframe. Eso nos indicará que ese elemento es un iframe. 

## ¿Cómo podemos ver cuántos iframes hay en la página? 

Para ver el número de iframes que tenemos en la página que estamos probando podemos utilizar este comando: 

```
Int size = driver.findElements(By.tagName("iframe")).size();
System.out.println("El número de iframes que tenemos es: " + size);
```

Esto nos escribirá en el log los iframes que tenemos. Con este dato podremos saber a cual de los iframes queremos movernos. 

Tenemos que tener en cuenta que 0 será el primer iframe de la página. 

## ¿Cómo cambiar de contexto a un iframe?

Para poder interaccionar con un iframe tenemos que cambiar de contexto, de la página actual al iframe con el que queremos interacturar. Para ello hacemos lo siguiente: 

```
driver.switchTo().frame(0);
```

Esto nos cambiará al iframe 1 que en nuestro caso sería el de las cookies de google ya que era el único que teníamos en la página.

## Más información. 

Más información sobre iframes y comandos para jugar con ellos: https://www.guru99.com/handling-iframes-selenium.html 
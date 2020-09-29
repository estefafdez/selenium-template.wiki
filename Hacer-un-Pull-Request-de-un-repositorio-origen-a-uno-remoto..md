Ya que tenemos nuestro fork hecho desde un repositorio upstream con cambios subidos a nuestro fork, vamos a hacer el primer Pull Request al repositorio upstream. 

**Pasos a seguir:**

- Subimos el código nuevo a nuestro fork. 
- En nuestro fork, hacemos click en la pestaña _Pull Request_ 
- Hacemos click en el botón _New pull request_ 
- Hacemos click en la opción _Compare across forks_ para que compruebe los cambios entre nuestros repos: origin y upstream. 
- Seleccionamos:
> - Base: repositorio upstream. 
> - Head: reopsitorio origin (el que tiene los cambios). 

- Al seleccionarlos, deben detectarse los cambios que se han realizado. 
- Cuando comprobamos que los cambios son los correctos, hacemos click en _create pull request_.

Con esto dejamos el pull request hecho en el repositorio upstream. Ahora la persona encargada de revistarlos deberá hacerlo, comprobar que todo está correcto y mergearlo en el caso de que todo vaya bien. 

### ¿Qué pasa si el PR no está bien?

Puede pasar que haya algo mal en ese pull request. Cuando detectamos algo así debemos: 

- Escribir un comentario indicando el problema para que la persona que ha hecho el PR lo resuelva. 
- Una vez que esté resuelto, se subirán los cambios y quedarán en el mismo PR. 
- Si hay conflictos hay que resolverlos antes de realizar un PR. 


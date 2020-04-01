## Cada pagina creada puede contener distintas secciones

* En este caso creare una lista de de lenguajes de programacion:
  * Java
  * C++
  * Python
  * Javascript

Puedo insertar distintas imagenes:

![imagen](https://picsum.photos/seed/picsum/200/300)

o agregar lineas de codigo:

    for (int i = 0; i < input.length(); i++) {
                    if (input.charAt(i) == '(') 
                        counter += 1;
                    
                    if (input.charAt(i) == ')') {
                        if (counter > 0) 
                            counter -= 1;
                        else{
                            counter = -1;
                            break;
                        }
                    }
                }
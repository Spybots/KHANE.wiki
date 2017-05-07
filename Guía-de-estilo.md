En esta página serán descritos los lineamientos del estilo de codificación y documentación de los archivos que conforman a KHANE.

### Reglas generales

1. Los nombres de variables, métodos y clases estarán escritos en español.
2. Los nombres de variables, métodos y clases estarán escritos usando notación camello (miVariable, miFuncion, miClase).
3. Cada nivel de indentación será de 4 espacios.

### Comentarios

Los comentarios de línea deberán separarse con un espacio de la doble diagonal.
    
    // Texto del comentario.

Los bloques de comentarios serán marcados en cada renglón con "*" siguiendo la indentación generada por el inicio del bloque y cada línea de texto también deberá estar separada por un espacio.
    
    /*
     * Linea de texto.
     * Linea de texto.
     */

Cada archivo contendrá al inicio un bloque de comentarios que describa el contenido del mismo así como el autor o autores y la fecha de la última modificación.

    /*
     * Descripción del archivo.
     *
     * Autor(es): 
     * Última modificación: 
     */

### Métodos

1. Las llaves que delimitan a la función deberán estar en líneas separadas del código, i.e.:
    
    ```
    void miFuncion()
    {
        instrucciones
    }

2. La documentación de cada método debe hacer uso de las etiquetas @param y @return.

### Clases

1. Los atributos de las clases estarán al principio de la definición de la clase.

### Estructuras de control

1. La llave inicial del par que encierra el bloque de código de la estructura de control estará en la misma línea.
    ```
    if (condición) {
        Instrucciones
    }
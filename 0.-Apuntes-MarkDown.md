##Apuntes MarkDown

###Párrafos y saltos de línea
Los párrafos se crean al insertar dos espacios y un salto de línea o dos saltos de línea.  

###Encabezados
Se indican con el carácter \#, el nivel depende del número de caracteres \#: 1, 2, 3...

###Citas
Para sangrar párrafos estilo e-Mail hay que usar el carácter \>
> Párrafo sangrado
>> Doble sangrado

###Listas
Listas numeradas: empiezan con un número y punto, cualquier número. La numeración se ajustará automáticamente al número de elementos.

1. Item 1  
1. Item 3  
1. Item 4  

Las listas con viñetas van precedidas de los caracteres \* \+ ó \-  

* Item 1  
- Item 2  
+ Item 3  


###Bloques de código
Para identar un bloque de código hay identar todo el bloque con 4 espacios o un tabulador.

    <!DOCTYPE html>
    <html>
        <body>
            <h1>My First Heading</h1>
            <p>My first paragraph.</p>
        </body>
    </html>


###Código Inline

Se indica marcando la expresión entre tildes inversas:  
ej.- Pulsa la tecla `Intro` y escribe `myFunc(var1, var2)`

###Líneas horizontales  
Se crean insertando 3 guiones, asteriscos o subrayados

---

###Enlaces
En markdown hay dos tipos de enlaces: inline y reference.   
En los enlaces inline el texto del enlace va entre barras:\[ \] y el enlace entre paréntesis. 
Se admiten paths absolutos o relativos.  

Ej. \[GitHub\]\(https://github.com/)  
[GitHub](https://github.com/)

Las referencias van entre dos barras dobles y el texto va separado por una barra vertical:  

\[\[my internal link\|internal-ref\]\] 

[[my internal link|internal-ref]] 

###Énfasis
*Cursiva*: Se indica con el carácter *asterisco* o _subrayado_ (em)  

**Negrita**: Doble asterisco o doble subrayado (strong)

###Imágenes
Los enlaces a imágenes se marcan como los enlaces pero precedidos por un signo de admiración.

Ej.- \!\[My Unicorn\]\(https://github.com/unicorn.png)   

![My Unicorn](https://github.com/unicorn.png)

###Enlaces automáticos
URLs entre \< y \>:  <https://github.com/>

###Scaping
Para que se muestren los caracteres propios de Markdown tienen que ir precedidos del carácter de escape \\







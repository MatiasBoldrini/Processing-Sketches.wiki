### [Donde encuentro la librería Textbox?](https://github.com/MatiasBoldrini/Processing-Sketches/tree/master/2020/TextBox)

## Como usar la Librería TextBox?
`TextBox textBox;` <- Se declara el objeto de tipo TextBox

### Dentro del void setup ()

`textBox = new TextBox(100,100,300,50,25,255,255,125);`
Se inicializa el Objeto TextBox, Luego de eso se le dan 8 parámetros: 

1. `x1` Coordenadas del punto incial en X (_A la izquierda_) del **textBox**

1. `y1` Coordenadas del punto incial en Y (_Arriba_) del **textBox**

1. `ancho` **Ancho** del textBox

1. `alto` **Alto** del textBox

1. `tamanoDeTexto` Indica el **textSize** del textBox

1. `colorDeBoton` Indica el Color del boton (textBox) cuando el Mouse está sobre él. 

1. `colorDelBotonSinFoco` Indica el Color del boton (textBox) cuando el Mouse **no** está sobre él.

1. `colorDelTexto` Indica el Color del Texto que aparecerá en el textbox.

### Dentro del void loop()

`textBox.drawTextBox();`

### Dentro del void keyPressed()

* `textBox.detectData("str");`
* `textBox.detectData("int");`

`Nota :` Cualquiera de estos dos argumentos pueden usarse, la diferencia es que el "int" solo permitirá ingresar al textBox numeros

***

## Métodos

* `getNumbers()` Devuelve el valor **float** del Textbox
* `getText()` Devuelve el texto del TextBox
* `setText(_texto_a_cambiar_)` Cambia el texto del TextBox
* `estoySobreElBoton()` Devuelve un valor **booleano** dependiendo si el mouse esta sobre el textbox
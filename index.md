![Generalitat](./images/generalitat.png) ![Calidad](./images/calidad.png) &nbsp;&nbsp;![Union europea](./images/unioneuropea.png) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  ![Mare Nostrum](./images/iesmarenostrum.png)

<br>
<br>

# Tema 8. Herencia y Polimorfismo

[*1.	Introducción*](#_apartado1)

[*2.	Utilizando la herencia.*](#_apartado2)

[*3.	Declaración de métodos virtuales y sobreescritura de métodos*](#_apartado3)

[*4.	Clases y métodos abstractos*](#_apartado4)

[*5.	Recapitulamos*](#_apartado5)

[*6.	Creación de más clases que heredan. La clase Cuadrado*](#_apartado6)

[*7.	Polimorfismo*](#_apartado7)

[*8.	Más polimorfismo. Ejemplo final*](#_apartado8)

<br>
<br>

# <a name="_apartado1"></a>1. Introducción

La herencia es uno de los conceptos más importantes de la Programación Orientada a Objetos (POO) y uno de los fundamentos sobre los cuales está construido C#. 

Herencia se refiere a la capacidad de crear clases que **heredan** ciertos aspectos o funcionalidades de otras clases primarias. 

Todo el framework de .NET se basa en el concepto de Herencia y por esto en .NET "todo es un objeto". Incluso un simple número es una instancia de una clase que se hereda de la clase `System.Object`.

<br>
<br>

# <a name="_apartado2"></a>2. Utilizando la herencia.

En C# declaramos que una clase hereda de otra con la siguiente sintaxis:

```csharp	
public class ClaseDerivada: ClaseBase
{
	...
}
``` 

La clase hereda de la **clase base**, y los miembros, propiedades y métodos de la clase base pasan a formar parte ("se heredan"), de la **clase derivada**.

Existen varias formas de llamar a las clases de las que se hereda y las que heredan: superclase y subclase, clase padre y clase hija, clase base y clase derivada.

Vamos a ir **desarrollando un ejemplo** en el que trabajemos con clases bases y clases derivadas.

### Imaginemos que queremos hacer un programa que trabaje con **formas geométricas**. 

Vamos a hacer una clase `Figura` (repasad en el tema anterior cómo crear una nueva clase) que tendrá los datos comunes a distintas figuras y luego haremos clases para cada tipo de figura.

Podríamos tener una clase `Figura` así:

```csharp
public class Figura
{
    private int _posicionX, _posicionY;
    private string _color;

    public string Color
    {
        get { return _color; }
        set {_color = value; }
    }

    // Constructor de la figura
    public Figura (int x, int y, string color)
    {
        _posicionX = x;
        _posicionY = y;
        _color = color;
    }
}
```

<br>

Y podríamos tener una clase `Circulo` que de momento heredaría de la clase `Figura`:

```csharp
public class Circulo: Figura
{
    private int _radio;

    public int Radio
    {
        get { return _radio; }
        set {_radio = value; }
    }

    public Circulo(int x, int y, string color, int radio) : base(x, y, color)
    {
        _radio = radio;
    }
}
```

<br>

### Accesibilidad.

Fijémonos en varios detalles:

Lo que estamos haciendo es que la clase `Circulo` **hereda la funcionalidad** de la clase `Figura`.

La clase `Circulo` **puede añadir** los miembros, propiedades o métodos que le interesen, para aumentar la funcionalidad de la clase `Figura`. Por ejemplo, añade el miembro `_radio`.

El **constructor** de la clase `Circulo` llama al constructor de la clase base, para que, además de inicializar sus miembros (_radio), inicialice los miembros de la clase base (`_posicionX`, `_posicionY`, `_color`).

```csharp
    public Circulo(int x, int y, string color, int radio) : base(x, y, color)
```    

<br>

Por otro lado, **todo lo que es público** en la clase base, también es público en la clase derivada. 

Así nosotros podríamos, al declarar un objeto de tipo `Circulo`, acceder a su propiedad `Radio`, pero también a su propiedad heredada, `Color`. Por ejemplo, en un botón de formulario podríamos hacer:

```csharp
private void btnCrearCirculo_Click(object sender, EventArgs e)
{       
    Circulo circulo = new Circulo(10, 20, "Azul", 5);

    circulo.Color = "Rojo";
    circulo.Radio = 10;

}
```

<br>

No podríamos, sin embargo, acceder a `_posicionX`, ni `_posicionY` porque **son miembros privados**. De hecho, no podemos acceder a ellos ni siquiera dentro de la clase heredada `Circulo`.

<br>

Si quisiéramos poder acceder a ellos desde las clases heredadas tendríamos que haber utilizado el modificador `protected`:

```csharp
protected int _posicionX, _posicionY;
```

De esta forma sí que podríamos acceder a ellos en las clases que hereden de `Figura`.

<br>

**En resumen**, si un miembro, método o propiedad:

- Es declarado `private`, únicamente se puede acceder ellos dentro de la propia clase.
  
- Es declarado `public`, se puede acceder ellos desde fuera de la clase, haciendo `objeto.método` (por ejemplo).
  
- Es declarado `protected`, no se puede acceder al mismo desde fuera de la clase, pero sí pueden acceder a ellos las clases que hereden de la clase base.

<br>

### Declaración de nuevos métodos

Hemos visto que una clase hija (o derivada) puede utilizar las propiedades y miembros de la clase padre. También puede utilizar los métodos. 

Imaginemos que hacemos un método en Figura que devuelve qué clase es:

```csharp
public class Figura
{
    ...
    ...

    public string QuienSoy()
    {
        return "Soy una figura";
    }

}
```

<br>

Si nosotros llamamos a ese método con un objeto de tipo Circulo, nos dirá que **"Soy una figura."**

```csharp
private void btnCrearCirculo_Click(object sender, EventArgs e)
{       
    Circulo circulo = new Circulo(10, 20, "Azul", 5);

    MessageBox.Show(circulo.QuienSoy());

}
```

<br>

Pero las clases heredadas pueden redefinir los métodos:

```csharp
public class Circulo: Figura
{
    ...
    ...

    new public string QuienSoy()
    {
        return "Soy un círculo.";
    }
}
```

La palabra reservada `new` indica al compilador que estamos redefiniendo un método heredado. Si no la ponemos el programa compila, pero tendremos un warning (aviso).

Si ahora ejecutamos lo del formulario, nos dirá **"Soy un círculo"**, en vez de **"Soy una figura"**.

<br>
<br>

# <a name="_apartado3"></a>3. Declaración de métodos virtuales y sobreescritura de métodos.

Con lo que hemos hecho en el apartado anterior, lo que conseguimos es hacer una **"nueva"** función `QuienSoy`. 

Pero esta **no es la manera correcta** de encarar esa situación en **POO**. 

Para ello es mejor utilizar **métodos virtuales** en las clases base y **sobreescribirlos** (override) en las clases heredadas.  
Esto es así para permitir el **polimorfismo**. 

El polimorfismo consiste en que podemos hacer que **una instancia de una clase base "apunte" a un objeto de una clase derivada**.  
Esto nos permite hacer cosas como:

```csharp
Circulo circulo = new Circulo(10, 20, "Azul", 5);

Figura figura = circulo;
```
<br>
 
<hr>

¿Por qué es interesante el **polimorfismo**? Estamos adelantando conceptos, pero la idea es que, si por ejemplo tenemos la clase `Circulo` y la clase `Cuadrado`, y quisiera tener listas de elementos, no me haría falta tener una lista para los círculos y otra para los cuadrados, sino que podría tener una lista de figuras (y en ella tener círculos y cuadrados). 

**Tranquilos**. Lo veremos más adelante.

<hr>
<br>

El problema que se nos plantea ahora es que si yo hago algo como esto:

```csharp
Circulo circulo = new Circulo(10, 20, "Azul", 5);

MessageBox.Show(circulo.QuienSoy());

Figura figura = circulo;
MessageBox.Show(figura.QuienSoy());
```

el segundo mensaje me dice que soy una figura, cuando realmente soy un círculo y me puede interesar decir que soy un círculo. Esto es así porque QuienSoy de Circulo es una **nueva** función (**no sobreescribe**).
	
Esto se soluciona mediante la utilización de **funciones virtuales (`virtual`)** en las clases bases y **sobreescribir (`override`)** estas funciones en las clases derivadas:

```csharp
public class Figura
{
    ...
    ...

    public virtual string QuienSoy()
    {
        return "Soy una figura";
    }
}
```

y sobrescribimos en `Circulo` la función:

```csharp
public class Circulo: Figura
{
    ...
    ...

    public override string QuienSoy()
    {
        return "Soy un círculo.";
    }
}
```

Si ahora hacemos lo de antes:

```csharp
Circulo circulo = new Circulo(10, 20, "Azul", 5);

MessageBox.Show(circulo.QuienSoy());

Figura figura = circulo;
MessageBox.Show(figura.QuienSoy());		
```

Ambos mensajes me dicen ahora que soy un círculo. Esto es así porque `QuienSoy` de `Circulo` es una función que hemos **sobrescrito**.

Incluso podemos llamar a la función `QuienSoy` de la clase base en la clase derivada:

```csharp
public class Circulo: Figura
{
    ...
    ...

    public override string QuienSoy()
    {
        string texto = base.QuienSoy();
        texto = texto + "\nSoy un círculo.";

        return texto;
    }
}
```

En este caso lo del formulario nos diría:
**Soy una figura.** 
**Soy un círculo.**

<br>

### Sobreescritura del método `ToString()`

En temas anteriores hemos utilizado el método `ToString()` para conseguir el texto de un entero, por ejemplo.

Realmente `ToString` es un método `virtual` de la clase `System.Object`, de la cual **heredan todas las clases de C#**. Podemos, por tanto, **sobrescribirla** en las clases que nos interese. 

Por ejemplo, en la clase `Figura`:

```csharp
public class Figura
{
    ...
    ...
    
    public override string ToString()
    {
        string texto;

        texto = "Posición X: " + _posicionX +
                "\nPosición Y: " + _posicionY +
                "\nColor: " + _color;

        return texto;
    }
}
```
<br>

Y **volverla a sobreescribir** en `Círculo` (utilizando `ToString` de `Figura`):

```csharp
public class Circulo: Figura
{
    ...
    ...

    public override string ToString()
    {
        string texto = base.ToString();
        texto = texto + "\nRadio: " + _radio;

        return texto;
    }
}
```

Podemos hacer ahora por ejemplo `MessageBox.Show(circulo.ToString());`

<br>
<br>

# <a name="_apartado4"></a>4. Clases y métodos abstractos

Vamos a estudiar a continuación el **concepto de clase abstracta**. 

Una **clase abstracta** es una clase **de la cual no van a existir objetos**, pero sí que va a implementar cosas que luego se van a utilizar en las clases que deriven de ella.

Por ejemplo, en el programa que vamos a desarrollar nosotros **no vamos a crear objetos de tipo `Figura`**. Nuestros objetos serán círculos, cuadrados…  
Por tanto, nuestra clase será **abstracta**. Habrá clases que hereden de ella, pero **no tendremos objetos** de la misma.

La forma de hacer abstracta una clase es con la palabra reservada `abstract`:

```csharp
public abstract class Figura
{
    ...
}
```

Las clases abstractas nos permiten declarar **métodos abstractos**. 
Los métodos abstractos son **aquellos que no tienen cuerpo**, porque luego **se van a reescribir** completamente en las clases hijas.

Por ejemplo, podemos tener en `Figura` un método abstracto `Area()`. 

Una figura no tiene forma de calcular el área, pero esa función abstracta se **redefinirá** en los círculos, cuadrados … que sí tienen área.

```csharp
public abstract class Figura
{
    ...
    ...

    public abstract double Area();
}
```

<br>

En nuestra clase `Circulo` reescribimos ese método `Area`. De hecho, es **imprescindible** que lo reescribamos. En otro caso, el compilador nos da un error.

```csharp
public class Circulo: Figura
{
    ...
    ...

    public override double Area()
    {
        return Math.PI * _radio * _radio;
    }
}
```

<br>

Así podemos luego llamar al método `Area` en el formulario:

```csharp
private void btnCrearCirculo_Click(object sender, EventArgs e)
{    
    Circulo circulo = new Circulo(10, 20, "Azul", 5);

    MessageBox.Show("El area es: " + circulo.Area());
}
```

<br>

Es importante que entendamos que **no podemos crear objetos de tipo `Figura`**:

```csharp
    Figura figura = new Figura(10, 20, "Azul");
```
	
Esta línea **nos da un error de compilación**, porque `Figura` es una clase abstracta.

<br>

Sin embargo, sí podemos hacer que una figura "apunte" a un círculo:

```csharp
    Figura figura = circulo;
```
	
algo que es **importante para el polimorfismo** como veremos más adelante.

Si hacemos:

```csharp
    Circulo circulo = new Circulo(10, 20, "Azul", 5);

    Figura figura = circulo;

    MessageBox.Show("El area es: " + figura.Area());
```

El mensaje me **mostrará el área del círculo** al cual apunta la figura.


<br>
<br>

# <a name="_apartado5"></a>5. Recapitulamos

Tenemos dos clases. Una **clase base abstracta** llamada `Figura` y otra clase llamada `Circulo` que **hereda de la clase Figura**.

La clase abstracta `Figura` quedaría así:

```csharp
public abstract class Figura
{
    // Miembros de la clase
    private int _posicionX, _posicionY;
    private string _color;

    // Propiedades de la clase
    public int PosicionX
    {
        get { return _posicionX; }
        set { _posicionX = value; }
    }

    public int PosicionY
    {
        get { return _posicionY; }
        set { _posicionY = value; }
    }

    public string Color
    {
        get { return _color; }
        set { _color = value; }
    }

    // Constructor de la figura
    public Figura (int x, int y, string color)
    {
        _posicionX = x;
        _posicionY = y;
        _color = color;
    }

    // Método virtual QuienSoy. Se puede reescribir en las clases que heredan
    public virtual string QuienSoy()
    {
        return "Soy una figura";
    }

    // Sobreescritura del método ToString que heredamos de System.Object
    public override string ToString()
    {
        string texto;

        texto = "Posición X: " + _posicionX +
                "\nPosición Y: " + _posicionY +
                "\nColor: " + _color;

        return texto;
    }

    // Método abstracto Area. No tiene cuerpo.
    // Se reescribe en las clases que heredan de Figura
    public abstract double Area();

}
```

<br>

La clase `Circulo` que hereda de `Figura`:

```csharp
public class Circulo: Figura
{
    // Miembros privados
    private int _radio;

    public int Radio
    {
        get { return _radio; }
        set { _radio = value; }
    }

    // Constructor. Llama al constructor de Figura
    public Circulo(int x, int y, string color, int radio) : base(x, y, color)
    {
        _radio = radio;
    }

    // Sobreescritura del método virtual QuienSoy
    public override string QuienSoy()
    {
        return "Soy un círculo.\n";
    }


    // Sobreescritura de ToString
    public override string ToString()
    {
        string texto = base.ToString();
        texto = texto + "\nRadio: " + _radio;

        return texto;
    }

    // Sobreescritura del método abstracto Area
    public override double Area()
    {
        return Math.PI * _radio * _radio;
    }
}
```

<br>
<br>

# <a name="_apartado6"></a>6. Creación de más clases que heredan. La clase Cuadrado

Con lo que hemos visto hasta ahora realmente podríamos haber hecho todo dentro de la misma clase `Circulo`. Es decir, hasta el momento la herencia no tiene más sentido que haber aprendido cómo crear clases heredadas.

Lo que vamos a hacer a continuación es crear una **nueva clase `Cuadrado`** que también herede de `Figura` y aprovechemos funcionalidad ya implementada en esa clase.

```csharp
public class Cuadrado: Figura
{
    // Miembros privados
    private int _lado;

    public int Lado
    {
        get { return _lado; }
        set { _lado = value; }
    }

    // Constructor. Llama al constructor de Figura
    public Cuadrado(int x, int y, string color, int lado) : base(x, y, color)
    {
        _lado = lado;
    }

    // Sobreescritura del método virtual QuienSoy
    public override string QuienSoy()
    {
        return "Soy un cuadrado.\n";
    }

    // Sobreescritura de ToString
    public override string ToString()
    {
        string texto = base.ToString();
        texto = texto + "\nLado: " + _lado;

        return texto;
    }

    // Sobreescritura del método abstracto Area
    public override double Area()
    {
        return _lado * _lado;
    }
}
```

<br>

En el formulario podemos crear un objeto de tipo Cuadrado y llamar a los métodos que nos interese:

```csharp
    private void btnCrearCuadrado_Click(object sender, EventArgs e)
    {       
        Cuadrado cuadrado = new Cuadrado(20, 40, "Rojo", 10);

        MessageBox.Show(cuadrado.QuienSoy());
        MessageBox.Show(cuadrado.ToString());
        MessageBox.Show("El área es " + cuadrado.Area());
    }
```

<br>	
<hr>

**Os recomendamos hacer en este punto el ejercicio 1 de la lista de ejercicios.**

<hr>

<br>
<br>

# <a name="_apartado7"></a>7. Polimorfismo

El **polimorfismo** es una palabra que nos dice que algo puede tener muchas formas. 

Ya lo hemos visto anteriormente, pero, resumiendo, aplicado a la POO y la herencia, el polimorfismo hace referencia a que un **objeto puede tener distintas formas**.

Esto, que ya hemos visto brevemente en apartados anteriores, **se consigue mediante la herencia**, ya que un objeto de una **clase base**, puede "ser" en un momento dado un objeto de una **clase heredada**.

En los ejemplos que hemos estado haciendo, un objeto de clase `Figura`, en un momento dado puede ser un círculo y en otro puede ser un cuadrado…

```csharp
    Circulo circulo = new Circulo(10, 20, "Azul", 5);
    Cuadrado cuadrado = new Cuadrado(20, 40, "Rojo", 10);

    // En este momento pasa a referenciar un objeto de tipo círculo
    figura = circulo;
    // En este momento pasa a referenciar un objeto de tipo cuadrado
    figura = cuadrado;
```

Como vemos, un objeto de tipo `Figura` puede "apuntar" o referenciar a objetos de tipos distintos (`Circulo` y `Cuadrado`), porque heredan de la clase `Figura`.

Incluso puedo crear un objeto de `Circulo` en una instancia o variable de `Figura`:

```csharp
Figura figura = new Circulo(10, 20, "Verde", 3);
```

<br>

Una de las cosas importantes del polimorfismo es que cuando se ejecuten métodos virtuales o abstractos que han sido sobrescritos en una clase heredada, **se ejecutarán esos métodos sobrescritos**.

Es decir, si mi figura apunta a un objeto de tipo `Circulo` y ejecutamos `QuienSoy` dirá que es un círculo…ya que ejecuta el `QuienSoy` de la clase `Circulo`.

Veamos el siguiente código y el resultado de ejecutarlo:

```csharp
private void btnCrearFiguras_Click(object sender, EventArgs e)
{       
    Circulo circulo = new Circulo(10, 20, "Azul", 5);
    Cuadrado cuadrado = new Cuadrado(20, 40, "Rojo", 10);
    Figura figura;
    string texto;

    // En este momento pasa a referenciar un objeto de tipo círculo
    figura = circulo;
    texto = figura.QuienSoy();
    texto = texto + figura.ToString();
    texto = texto + "\nMi area es: " + figura.Area();
    MessageBox.Show(texto);

    // En este momento pasa a referenciar un objeto de tipo cuadrado
    figura = cuadrado;
    texto = figura.QuienSoy();
    texto = texto + figura.ToString();
    texto = texto + "\nMi area es: " + figura.Area();
    MessageBox.Show(texto);
}
```

El primer mensaje será:

![Circulo](./images/imagen71.png)

Y el segundo:

![Cuadrado](./images/imagen72.png)

Como vemos a pesar de que estamos utilizando una variable de tipo `Figura` se ejecutan los métodos de `Circulo` y `Cuadrado` dependiendo de a qué objeto apunta la figura.

<br>
<br>

# <a name="_apartado8"></a>8. Más polimorfismo. Ejemplo final.

Vamos a hacer un ejemplo final en el que entendamos bien **una de las ventajas del polimorfismo**. 

Utilizando las clases que hemos definido hasta ahora, vamos a hacer un formulario que nos permita introducir cuadrados y círculos, los introduzca en una lista y luego podamos mostrar las distintas figuras que tenemos. 

![Formulario](./images/imagen81.png)

Tengamos en cuenta que en nuestro proyecto hemos definido, tal y como hemos visto antes, las clases `Figura`, `Circulo` y `Cuadrado`.

Tendríamos **definida una lista de figuras en el formulario** y también un método para obtener posiciones y color:

```csharp
// Declaramos una lista donde meteremos TODAS las figuras
List<Figura> listaFiguras = new List<Figura>();

// Subprograma que devuelve posiciones x e y y el color
void ObtenerPosicionesYColor(out int posX, out int posY, out string color)
{
    posX = FuncionesInterfaz.LeerEntero("Introduzca la posición X");
    posY = FuncionesInterfaz.LeerEntero("Introduzca la posición Y");
    color = FuncionesInterfaz.LeerTexto("Introduzca el color");
}
```

<br>

Este sería el código al introducir un círculo:

```csharp
private void btnCrearCirculo_Click(object sender, EventArgs e)
{
    int posX, posY, radio;
    string color;

    // Obtenemos los datos del círculo
    ObtenerPosicionesYColor(out posX, out posY, out color);
    radio = FuncionesInterfaz.LeerEntero ("Introduzca el radio del círculo");

    // Creamos el objeto círculo
    Circulo circulo = new Circulo(posX, posY, color, radio);

    // Lo añadimos a la lista de figuras
    listaFiguras.Add(circulo);
}
```

<br>

Este sería el código al introducir un cuadrado:

```csharp
private void btnCrearCuadrado_Click(object sender, EventArgs e)
{
    int posX, posY, lado;
    string color;

    // Obtenemos los datos del cuadrado
    ObtenerPosicionesYColor(out posX, out posY, out color);
    lado = FuncionesInterfaz.LeerEntero ("Introduzca el lado del cuadrado");

    // Creamos el objeto cuadrado
    Cuadrado cuadrado = new Cuadrado(posX, posY, color, lado);

    // Lo añadimos a la lista de figuras
    listaFiguras.Add(cuadrado);
}
```

<br>

Y, por último, este es el código que **recorre toda la lista**:

```csharp
private void btnMostrarFiguras_Click(object sender, EventArgs e)
{
    int cont = 1;
    // Recorremos toda la lista
    // Utilizamos Figura
    foreach(Figura figura in listaFiguras)
    {
        string texto;

        texto = "Figura num " + cont + "\n";
        texto = texto + figura.QuienSoy() + "\n";
        texto = texto + figura.ToString() + "\n";
        texto = texto + "Mi área es " + figura.Area();
        MessageBox.Show(texto);
        cont++;
    }
}
```

Aquí vemos un ejemplo de utilización del polimorfismo. 

El objeto que utilizamos para recorrer los elementos de la lista es de tipo `Figura`, pero cuando instancia o "apunta" a un objeto de un tipo heredado, los métodos que ejecuta son **los de ese tipo heredado**.

Es decir, cuando la figura instancia a un objeto de tipo `Circulo` calcula el área, utilizando el método `Area()` de `Circulo` que hace **2 * PI * radio**.

Igualmente, cuando figura instancia a un objeto de tipo `Cuadrado` utiliza el método `Area()` de `Cuadrado` que hace **lado * lado**.

<br>

### ¿Cómo obtener de qué tipo es un objeto?

Cuando recorremos una lista de objetos de distinto tipo, todos derivados de una clase base común (como `Figura`), es habitual que necesitemos saber el tipo real de cada objeto.

Esto puede ser útil, por ejemplo:

- Para mostrar solo los círculos de la lista.
- Para acceder a métodos exclusivos de una subclase, como el Perímetro de los cuadrados.

<br>

### Utilizando `GetType()` y `typeof()`

Una forma clásica de comprobar el tipo de un objeto es utilizando el método `GetType()` (heredado de `System.Object`) y compararlo con `typeof(...)`.

A continuación, mostramos un ejemplo de función que recorre una lista de figuras y devuelve un texto con los datos de todos los círculos:

```csharp
string MostrarDatosCirculos(List<Figura> listaFiguras)
{
    string texto = "Datos de los círculos:\n\n";
    int cont = 1;

    foreach (Figura figura in listaFiguras)
    {
        // Con este if comprobamos si la figura es un círculo

        if (figura.GetType() == typeof(Circulo))
        {
            texto = texto + "Círculo num " + cont + "\n";
            texto = texto + figura.ToString() + "\n";
            texto = texto + "Mi área es " + figura.Area() + "\n\n";
            cont++;
        }
    }

    return texto;
}

private void btnMostrarCirculos_Click(object sender, EventArgs e)
{
    MessageBox.Show(MostrarDatosCirculos(listaFiguras));
}
```

<br>

Hemos creado también una clase estática llamada `FuncionesInterfaz` para agrupar las funciones de interfaz utilizadas.

```csharp
static class FuncionesInterfaz
{
    static public int LeerEntero(string mensaje)
    {
        int num;
        bool correcto;

        do
        {
            // Si lo que leemos no es un entero devuelve false
            correcto = int.TryParse(Interaction.InputBox(mensaje), out num);

            if (!correcto)
            {
                MessageBox.Show("El texto introducido no es un entero correcto.");
            }

        } while (!correcto);
        // Continuamos pidiendo el número mientras no sea correcto

        return num;
    }


    static public string LeerTexto(string mensaje)
    {
        string texto;
        bool correcto;
        
        do
        {
            correcto = true;
            texto = Interaction.InputBox(mensaje);
                
            if (string.IsNullOrWhiteSpace(texto))
            {
                MessageBox.Show("Ha de introducir un texto válido");
                correcto = false;
            }
            else if (!texto.All(char.IsLetter)) //Comprueba que todo el texto son      //caracteres
            {
                MessageBox.Show("Sólo se permiten letras");
                correcto = false;
            }

        } while (!correcto);
       // Continuamos pidiendo el texto mientras sea vacío o sea una cadena con         //espacios/tabuladores o null
       // Si el usuario cancela el texto sería null
                       
        return texto;
    }
}
```

<br>
 
### Cálculo del perímetro de los cuadrados.

Supongamos ahora que queremos **calcular la suma de los perímetros de todos los cuadrados**. Para ello, debemos tener un método en la clase `Cuadrado` que devuelva su perímetro:

```csharp
    public double CalcularPerimetro()
    {
        return 4 * _lado;
    }
```

<br>

Después, en el formulario, podríamos hacer una función que recorriera todas las figuras seleccionando los cuadrados y obteniendo la suma de todos los perímetros:

```csharp
    double CalcularSumaPerimetrosCuadrados(List<Figura> listaFiguras)
    {
        double suma = 0;

        foreach (Figura figura in listaFiguras)
        {
            if (figura.GetType() == typeof(Cuadrado))
            {
    
            // Necesario el casting
                suma = suma + ((Cuadrado)figura).CalcularPerimetro();
            }
        }

        return suma;
    }
```

⚠️ Al hacer el casting `((Cuadrado)figura)`, estamos diciendo al compilador que "sabemos" que el objeto es realmente de tipo Cuadrado, y así podemos usar su método `CalcularPerimetro()`.
 
<br>

### Alternativa moderna: Pattern Matching con is

Desde C# 7 en adelante, existe una forma más moderna y segura de comprobar el tipo de un objeto: **pattern matching** con el operador `is`. 

Pattern matching es una técnica de programación que permite comprobar si un valor cumple con un patrón específico y, si es así, extraer partes de ese valor para su uso posterior. 

Es una forma de simplificar y hacer más legible el código evitando el uso explícito de GetType() y casting. Además, esta técnica hace más seguro el código al trabajar con diferentes tipos de datos. 

```csharp
double CalcularSumarPerimetrosCuadrados(List<Figura> listaFiguras)
{
    double suma = 0;

    foreach (Figura figura in listaFiguras)
    {
        if (figura is Cuadrado cuadrado)
        {
            suma += cuadrado.CalcularPerimetro();
        }
    }

    return suma;
}
```

En este caso, la variable figura es de tipo `Figura`, pero durante la ejecución puede estar apuntando a un objeto de tipo Cuadrado.

La expresión `figura is Cuadrado cuadrado` hace dos cosas a la vez:

- Comprueba si figura es realmente un Cuadrado (comprobación de tipos).
  
- Si lo es, declara automáticamente una variable local llamada `cuadrado` (de tipo `Cuadrado`), que podremos utilizar dentro del if (extracción para uso posterior)

Esta opción **es más recomendable**, especialmente si se usa una versión moderna de C#. Es más segura, compacta y clara.


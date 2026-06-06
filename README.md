# Staacks

# Actividad — OOP + Estructuras de Datos · C#

| Campo | Dato |
|---|---|
| Nombre | ZURISADAI GRANADOS MARTINEZ |
| Grupo | 3A |
| Materia | ESTRUCTURA DE DATOS |
| Fecha | 2026-06-06 |

## Puntaje opción múltiple
*12 / 12* (100%)

## Etapa 01 — Calentamiento

*1. Después de ejecutar las líneas A, B, C y D ¿cuántos elementos tiene la pila?*
Respuesta: 4 — ✔️ Correcto

*2. ¿Qué imprime la línea E? (historial.Peek())*
Respuesta: Jugo naranja — ✔️ Correcto

*3. ¿Cuántos elementos quedan en la pila después de la línea F? (historial.Pop())*
Respuesta: 3 — ✔️ Correcto

*4. ¿Qué imprime la línea G? (historial.Count)*
Respuesta: 3 — ✔️ Correcto

*5. ¿Qué imprime la línea H? (historial.Peek() después del Pop)*
Respuesta: Torta de jamón — ✔️ Correcto

*6. Si declaras Stack<string> y llamas Push(42), ¿qué ocurre?*
Respuesta: Error de compilación — Stack<string> solo acepta textos — ✔️ Correcto

## Etapa 02 — Stack en vivo

*1. Tienes una pila con: Torta (tope) → Agua → Tacos (fondo). Llamas Pop() dos veces. ¿Qué queda en la pila?*
Respuesta: Solo Tacos — ✔️ Correcto

*2. ¿En qué orden imprime el foreach una pila con: A (tope) → B → C (fondo)?*
Respuesta: A, B, C — ✔️ Correcto

*3. ¿Cuál es la DIFERENCIA real entre Peek() y Pop()?*
Respuesta: Peek() mira el tope sin quitarlo; Pop() lo quita y lo devuelve — ✔️ Correcto

*4. ¿Qué error lanza C# si llamas Pop() en una pila vacía?*
Respuesta: InvalidOperationException — ✔️ Correcto

*5. ¿Por qué Stack<T> es la estructura ideal para implementar Ctrl+Z?*
Respuesta: Porque siempre expone el último elemento agregado — LIFO coincide con 'deshacer lo más reciente' — ✔️ Correcto

*6. ¿Cuál de estas declaraciones es correcta para una pila de números enteros?*
Respuesta: Stack<int> pila = new Stack<int>(); — ✔️ Correcto

## Etapa 03 — Bugs

*Bug #1:*
El usuario debió utilizar peek en lugar de pop, ya que peek permite visualizar sin alterar los registros, mientras que pop ha quitado el ultimo pedido.
La solución es ingresar nuevamente el ultimo elemento (si se conoce)

*Bug #2:*
Error de complicación
Si se necesita guardar números se deberá declarar la stack como <int> 
o bien agregar comillas para que se lean como texto precios.Push("15");

*Bug #3:*
Igualmente tendremos un "InvalidOperationException" porque la lista quedara vacía al ejecutar el segundo pop

Si se desea eliminar los resgistros solo se deben usar dos comandos del pop
Stack<string> historial = new Stack<string>();
historial.Push("Acción 1");
historial.Push("Acción 2");


historial.Pop(); 
historial.Pop(); 

## Etapa 04 — Diseño

*Reto elegido:* 🎵 App de música — Lista de reproducción LIFO

*Solución:*
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Stack<string> canciones = new Stack<string>();
        canciones.Push("anybody out there"); 
        canciones.Push("Creepy Techno");
        canciones.Push("Kult");

      
        string actual = canciones.Peek();
        Console.WriteLine($"Ultima agregada: {actual}");   
        Console.WriteLine(canciones.Count); //Total
        string retirado = canciones.Pop();
        Console.WriteLine($"Se esta reproduciendo: {retirado}");   
        Console.WriteLine(canciones.Count);   //en fila
          
    }
}

*Reflexión:*
Responde: ¿Cuál era la operación más frecuente en el problema (acceso, inserción, eliminación)? 

R= Para mi es el conteo, se me dificulta identificar el ultimo elementro agregado o bien el inicio de la fila 

¿Por qué la estructura elegida es la más eficiente para eso? 
R= Por que es mas fácil acceder al ultimo elemento agregado con stack

¿Qué pasaría si usaras otra?
R= Seria mas difícil el acceso a los registros

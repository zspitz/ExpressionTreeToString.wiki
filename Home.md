Welcome to the wiki for the ExpressionTreeToString library!

This library generates string representations of expression trees and related types:

    ```csharp
    Expression<Func<Person, bool>> expr = p => 
        p.LastName.StartsWith("A");

    Console.WriteLine(expr.ToString("C#"));
    /*
        (Person p) => p.LastName.StartsWith("A")
    */

    Console.WriteLine(expr.ToString("Visual Basic"));
    /*
        Function(p As Person) p.LastName.StartsWith("A")
    */
    ```
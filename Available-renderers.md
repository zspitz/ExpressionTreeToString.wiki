There are currently 8 available renderers, which can be referred to either by a string or an enum value from `BuiltinRenderer`.

<table>
<thead>
  <tr>
    <th>Renderer</th>
    <th>String</th>
    <th>Enum</th>
    <th>Language</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C#</td>
    <td>

`"C#"`</td>
    <td>

`BuiltinRenderer.CSharp`</td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Expression<Func<Person, bool>> expr = p => p.DOB.DayOfWeek == DayOfWeek.Tuesday;
Console.WriteLine(expr.ToString("C#"));
/*
    (Person p) => p.DOB.DayOfWeek == DayOfWeek.Tuesday
*/
```

</td>
  </tr>
  <tr>
    <td>Visual Basic</td>
    <td>

`"Visual Basic"`</td>
    <td>

`BuiltinRenderer.VisualBasic`</td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr.ToString("Visual Basic"));
/*
    Function(p As Person) p.DOB.DayOfWeek = DayOfWeek.Tuesday
*/
```

</td>
  </tr>
  <tr>
    <td>Factory methods which produce this expression</td>
    <td>

`Factory methods`</td>
    <td>

`BuiltinRenderer.FactoryMethods`</td>
    <td>Required</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr.ToString("Factory methods"));
/*
    // using static System.Linq.Expressions.Expression

    var p = Parameter(
        typeof(Person),
        "p"
    );

    Lambda(
        Equal(
            Convert(
                MakeMemberAccess(
                    MakeMemberAccess(p,
                        typeof(Person).GetProperty("DOB")
                    ),
                    typeof(DateTime).GetProperty("DayOfWeek")
                ),
                typeof(int)
            ),
            Constant(2)
        ),
        p
    )
*/
```

</td>
  </tr>
  <tr>
    <td>Dynamic LINQ equivalent of the expression</td>
    <td>

`Dynamic LINQ`</td>
    <td>

`BuiltinRenderer.DynamicLinq`</td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Expression<Func<Person, bool>> expr1 = p => 
    p.DOB.DayOfWeek == DayOfWeek.Tuesday || 
    p.DOB.DayOfWeek == DayOfWeek.Thursday;
Console.WriteLine(expr1.ToString("Dynamic LINQ"));
/*
    DOB.DayOfWeek in (DayOfWeek.Tuesday, DayOfWeek.Thursday)
*/
```

</td>
  </tr>
  <tr>
    <td>Tree-like text view of NodeType, Type and Name</td>
    <td>

`Textual tree`</td>
    <td>
`BuiltinRenderer.TextualTree`</td>
    <td>Optional</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Expression<Func<Person, bool>> expr2 = p => true;
Console.WriteLine(expr2.ToString("Textual tree", "C#"));
/*
    Lambda (Func<Person, bool>)
        · Parameters[0] - Parameter (Person) p
        · Body - Constant (bool) = true
*/
```

</td>
  </tr>
  <tr>
    <td>Object graph, described using object/collection initializers</td>
    <td>

`Object notation`</td>
    <td>

`BuiltinRenderer.ObjectNotation`</td>
    <td>Required</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr2.ToString("Object notation", "C#"));
/*
    var p = new ParameterExpression {
        Type = typeof(Person),
        IsByRef = false,
        Name = "p"
    };

    new Expression<Func<Person, bool>> {
        NodeType = ExpressionType.Lambda,
        Type = typeof(Func<Person, bool>),
        Parameters = new ReadOnlyCollection<ParameterExpression> {
            p
        },
        Body = new ConstantExpression {
            Type = typeof(bool),
            Value = true
        },
        ReturnType = typeof(bool)
    }
*/
```

</td>
  </tr>
  <tr>
    <td>.NET ToString</td>
    <td>

`ToString`</td>
    <td>
`BuiltinRenderer.ToStringRenderer`</td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr2.ToString("ToString"));
/*
    p => True
*/
```

</td>
  </tr>
  <tr>
    <td>.NET DebugView</td>
    <td>

`DebugView`</td>
    <td>
`BuiltinRenderer.DebugView`</td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr2.ToString("DebugView"));
/*
    .Lambda #Lambda1<System.Func`2[_tests.Person,System.Boolean]>(_tests.Person $p) {
        True
    }
*/
```

</td>
  </tr>
</tbody>
</table>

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
    <td>C# pseudo-code</td>
    <td nowrap=1><code>"C#"</code></td>
    <td nowrap=1><code>BuiltinRenderer.CSharp</code></td>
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
    <td>Visual Basic pseudo-code</td>
    <td nowrap=1><code>"Visual Basic"</code></td>
    <td nowrap=1><code>BuiltinRenderer.VisualBasic</code></td>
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
  <tr id="factory-methods">
    <td>Factory methods which produce this expression</td>
    <td nowrap=1><code>"Factory methods"</code></td>
    <td nowrap=1><code>BuiltinRenderer.FactoryMethods</code></td>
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
    <td nowrap=1><code>"Dynamic LINQ"</code></td>
    <td nowrap=1><code>BuiltinRenderer.DynamicLinq</code></td>
    <td>Required</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Expression<Func<Person, bool>> expr1 = p => 
    p.DOB.DayOfWeek == DayOfWeek.Tuesday || 
    p.DOB.DayOfWeek == DayOfWeek.Thursday;
Console.WriteLine(expr1.ToString("Dynamic LINQ", "C#"));
/*
    "DOB.DayOfWeek in (DayOfWeek.Tuesday, DayOfWeek.Thursday)"
*/

Expression expr2 = Enumerable.Empty<Person>()
    .AsQueryable()
    .Where(x => x.Age <= 20)
    .OrderBy(x => x != null && x.LastName != null ? x.LastName[0] : ' ')
    .ThenBy(x => x != null && x.FirstName != null ? x.FirstName[0] : ' ')
    .Expression;
Console.WriteLine(expr2.ToString("Dynamic LINQ", "C#"));
/*
    #EnumerableQuery<Person>.Where("Age <= 20").OrderBy("np(LastName[0], \' \')").ThenBy("np(FirstName[0], \' \')")    
*/
```

</td>
  </tr>
  <tr>
    <td>Tree-like text view of NodeType, Type and Name</td>
    <td nowrap=1><code>"Textual tree"</code></td>
    <td nowrap=1><code>BuiltinRenderer.TextualTree</code></td>
    <td>Optional</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Expression<Func<Person, bool>> expr3 = p => true;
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
    <td nowrap=1><code>"Object notation"</code></td>
    <td nowrap=1><code>BuiltinRenderer.ObjectNotation</code></td>
    <td>Required</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr3.ToString("Object notation", "C#"));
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
    <td nowrap=1><code>"ToString"</code></td>
    <td nowrap=1><code>BuiltinRenderer.ToStringRenderer</code></td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr3.ToString("ToString"));
/*
    p => True
*/
```

</td>
  </tr>
  <tr>
    <td>.NET DebugView</td>
    <td nowrap=1><code>"DebugView"</code></td>
    <td nowrap=1><code>BuiltinRenderer.DebugView</code></td>
    <td>Ignored</td>
  </tr>
  <tr>
    <td colspan="4">

```csharp
Console.WriteLine(expr3.ToString("DebugView"));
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

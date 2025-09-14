## One-Way Data Binding with Base Classes in Blazor

### What is One-Way Data Binding?
- One-way data binding means data flows **from the component (C# code)** to the UI.  
- The UI reflects changes in the data, but the UI itself does **not update the data** directly.  

---

### Using Base Classes
Instead of writing all logic inside the `.razor` file, you can separate the C# logic into a **base class**.  
This makes the component cleaner and encourages reuse.

#### Example: Counter Component with One-Way Binding

**Counter.razor**
```razor
@page "/counter"
@inherits CounterBase

<h3>Counter</h3>

<p>Current count: @CurrentCount</p>

<button @onclick="IncrementCount">Click me</button>
```

**CounterBase.cs**
```using Microsoft.AspNetCore.Components;

public class CounterBase : ComponentBase
{
    protected int CurrentCount { get; set; } = 0;

    protected void IncrementCount()
    {
        CurrentCount++;
    }
}
```


## `@key` in Blazor

The `@key` directive is used to give Blazor a stable identity for elements when rendering lists or repeated components.

### Why it’s useful
- **Helps the diffing mechanism**: Blazor uses a diffing algorithm to compare the old and new render trees. Without `@key`, Blazor may reuse the wrong elements when the data changes.
- **Prevents UI glitches**: Ensures that components and DOM elements are matched correctly to their data item.
- **Improves performance**: Avoids unnecessary re-renders or recreating components when only the data changes.

### Example
```razor
@foreach (var person in people)
{
    <p @key="person.Id">@person.Name</p>
}
```
## Two-Way Data Binding in Blazor

### What is Two-Way Data Binding?
- Two-way data binding means the data flows **both ways**:
  - From the **component (C# code)** to the UI.  
  - From the **UI back** to the component when the user changes input.  
- In Blazor, this is done with the `@bind` attribute.

---

### Example: Input with Two-Way Binding
```razor
@page "/form"

<h3>Two-Way Binding Example</h3>

<input @bind="Name" placeholder="Enter your name" />

<p>Hello, @Name!</p>

@code {
    private string Name { get; set; } = "";
}
```

## Calling Back with `EventCallback` in Blazor

### What is `EventCallback`?
- `EventCallback` is a way for a **child component** to notify its **parent component** about an event.  
- It allows passing actions/events from parent → child and calling them back when something happens.  
- Think of it as a safe, Blazor-friendly way to handle events between components.

---

### Example: Child Button Component

**Child.razor**
```razor
<button @onclick="OnClick">Click Me</button>

@code {
    [Parameter]
    public EventCallback OnClick { get; set; }
}
```

```
<Child OnClick="HandleChildClick" />

<p>Child clicked: @clickCount times</p>

@code {
    private int clickCount = 0;

    private void HandleChildClick()
    {
        clickCount++;
    }
}
```

## Calling Back with `EventCallback<T>` with parameters in Blazor

```
<button @onclick="() => OnClick.InvokeAsync("Hello from child")">Send Message</button>

@code {
    [Parameter]
    public EventCallback<string> OnClick { get; set; }
}
```

```
<Child OnClick="HandleMessage" />

@code {
    private void HandleMessage(string message)
    {
        Console.WriteLine(message);
    }
}
```

## Chained Binds in Blazor

### What is Chained Binding?
- Chained binding is when **multiple components share a common value** and updates flow through them in a chain.  
- Typically done with **two-way data binding (`@bind`)** and **EventCallbacks**.  
- Useful when a parent component passes a value to a child, and the child updates it, notifying the parent.

---

### Example: Chained Binds

**Parent.razor**
```razor
<Child Value="@ParentValue" ValueChanged="OnValueChanged" />

<p>Parent Value: @ParentValue</p>

@code {
    private string ParentValue { get; set; } = "Hello";

    private void OnValueChanged(string newValue)
    {
        ParentValue = newValue;
    }
}
```
**Child.razor**
```
<input @bind="Value" />

@code {
    [Parameter]
    public string Value { get; set; }

    [Parameter]
    public EventCallback<string> ValueChanged { get; set; }

    private async Task OnInputChanged(ChangeEventArgs e)
    {
        Value = e.Value?.ToString();
        await ValueChanged.InvokeAsync(Value);
    }
}

```

## Cascading Values in Blazor

### What are Cascading Values?
- Cascading values allow a **parent component** to provide a value to **all its descendants**, without having to pass it through every intermediate component as a parameter.  
- Useful for **shared state**, such as themes, user info, or settings.

---

### Example: Providing a Cascading Value

**Parent.razor**
```razor
<CascadingValue Value="ThemeColor">
    <Child />
</CascadingValue>

@code {
    private string ThemeColor = "lightblue";
}
```

**Child.razor**
```
<p>The theme color is: @ThemeColor</p>

@code {
    [CascadingParameter]
    public string ThemeColor { get; set; }
}
```
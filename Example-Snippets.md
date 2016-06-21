# Example Epoch Snippets
Curious what the language looks like, or how certain common coding problems are solved in Epoch? Look no further!

## Hello World
<details>
<summary>Here's a simple example of what Epoch programs look like. This is a slightly over-engineered version of Hello World that illustrates some common type system idioms from Epoch:</summary>

```
    //
    // A simple Epoch program
    //
    
    // Declare an algebraic sum type
    type OptionalString : string | nothing
    
    // Define a function
    Display : string optstr
    {
        print(optstr)
    }
    
    // Overload the function
    Display : nothing
    {
        print("End of line.")
    }
    
    // Entry point function
    entrypoint :
    {
        OptionalString hello = "Hello, world!"
        OptionalString blank = nothing
        
        Display(hello)
        Display(blank)
    }
```
</details>

## More Examples
There is plenty more to see! We recommend exploring the `.epoch` files in the repository for more examples of how the code looks and feels.


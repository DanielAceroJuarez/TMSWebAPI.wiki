# Design Patterns

## Singleton

The Singleton pattern is used to ensure that a class has only one instance and provides a global point of access to it.

### Implementation

`ShipmentManager` is implemented as a singleton.

```csharp
public sealed class ShipmentManager
{
    private static readonly ShipmentManager _instance = new ShipmentManager();
    private ShipmentManager() { }
    public static ShipmentManager Instance => _instance;
}

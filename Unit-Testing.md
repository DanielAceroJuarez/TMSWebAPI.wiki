
#### Unit Testing

# Unit Testing

Unit tests ensure the reliability and correctness of the system. The TMS Web API uses NUnit for unit testing.

## Running Tests

1. Navigate to the Tests directory:

    ```bash
    cd TMSWebAPI.Tests
    ```

2. Run the tests:

    ```bash
    dotnet test
    ```

## Test Cases

### ShipmentRepositoryTests

Tests for the `ShipmentRepository` class.

#### AddShipment_ShouldAddShipment

Tests that a shipment is added correctly.

```csharp
[Test]
public void AddShipment_ShouldAddShipment()
{
    var shipment = new Shipment(1, "New York", "Los Angeles", DateTime.Now, 100);
    _repository.Add(shipment);
    var retrievedShipment = _repository.Get(1);

    Assert.AreEqual(shipment, retrievedShipment);
}
```

#### GetShipment_ShouldReturnShipment
Tests that a shipment is retrieved correctly.

```csharp
[Test]
public void GetShipment_ShouldReturnShipment()
{
    var shipment = new Shipment(2, "Chicago", "Houston", DateTime.Now, 200);
    _repository.Add(shipment);
    var retrievedShipment = _repository.Get(2);

    Assert.AreEqual(shipment, retrievedShipment);
}

```

#### Additional test cases should be added for updating and deleting shipments.


#### Extension Methods

# Extension Methods

Extension methods allow you to add new methods to existing types without modifying the original type.

## ShipmentExtensions

Provides an extension method for calculating the shipping cost.

### Implementation

```csharp
public static class ShipmentExtensions
{
    public static decimal CalculateShippingCost(this Shipment shipment, decimal ratePerKg)
    {
        return shipment.Weight * ratePerKg;
    }
}
```

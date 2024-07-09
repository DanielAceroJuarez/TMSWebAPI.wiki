
#### Unit Testing

```markdown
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

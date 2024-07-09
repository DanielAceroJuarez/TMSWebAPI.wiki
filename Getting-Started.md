# Getting Started

## Prerequisites

- .NET Core SDK
- Visual Studio or Visual Studio Code
- Git

## Installation

1. Clone the repository:

    ```bash
    git clone https://github.com/yourusername/TMSWebAPI.git
    cd TMSWebAPI
    ```

2. Restore dependencies:

    ```bash
    dotnet restore
    ```

3. Run the application:

    ```bash
    dotnet run
    ```

## Running Tests

1. Navigate to the Tests directory:

    ```bash
    cd TMSWebAPI.Tests
    ```

2. Run the tests:

    ```bash
    dotnet test
    ```

## Usage

Use an HTTP client like Postman or curl to interact with the API:

- Get all shipments:

    ```bash
    curl -X GET https://localhost:5001/api/shipments
    ```

- Create a new shipment:

    ```bash
    curl -X POST https://localhost:5001/api/shipments -H "Content-Type: application/json" -d '{"shipmentId":1,"origin":"New York","destination":"Los Angeles","shipmentDate":"2024-01-01T00:00:00Z","weight":100}'
    ```

For more details, refer to the [API Reference](API-Reference).

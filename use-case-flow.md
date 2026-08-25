# Use-Case Flow Specification

## Use Case Name
Generate Optimized Collection Route

## Primary Actor
Sanitation Supervisor

## Preconditions

- The Sanitation Supervisor is logged into the system.
- Smart trash bin fill-level data is available.
- At least one garbage truck is available for collection.

## Postconditions

- An optimized collection route is generated.
- The route is assigned to a truck and made available to the Truck Driver.

## Main Success Scenario

1. The Sanitation Supervisor selects the option to generate a collection route.
2. The system retrieves the current fill-level data from smart trash bins.
3. The system identifies bins that have exceeded the 80% fill threshold.
4. The system calculates an optimized collection route for the selected bins.
5. The system displays the generated route to the Sanitation Supervisor.
6. The Sanitation Supervisor reviews the route.
7. The Sanitation Supervisor assigns the route to an available truck.
8. The system saves the assigned route.
9. The Truck Driver can view the assigned route.

## Alternate Flow

### A1: No bins exceed the fill threshold

1. The system retrieves the current fill-level data from smart trash bins.
2. The system finds that no bins have exceeded the 80% fill threshold.
3. The system informs the Sanitation Supervisor that no collection route is currently required.
4. The use case ends.

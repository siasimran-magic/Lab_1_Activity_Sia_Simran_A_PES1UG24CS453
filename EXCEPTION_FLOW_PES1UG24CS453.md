Exception Flow Specification
Use Case Name

Generate Optimized Collection Route

Exception Flow E1: Smart Bin Data Unavailable
The Sanitation Supervisor selects the option to generate a collection route.
The system attempts to retrieve the current fill-level data from smart trash bins.
The system detects that the bin fill-level data is unavailable.
The system displays an error message indicating that bin data cannot be retrieved.
The route generation process is stopped.
The Sanitation Supervisor may try again later.

Exception Flow E2: No Garbage Truck Available
The system generates an optimized collection route.
The Sanitation Supervisor attempts to assign the route to a truck.
The system checks for available garbage trucks.
The system finds that no truck is available.
The system displays a message indicating that no truck is currently available.
The generated route remains unassigned.
The Sanitation Supervisor can assign the route when a truck becomes available.

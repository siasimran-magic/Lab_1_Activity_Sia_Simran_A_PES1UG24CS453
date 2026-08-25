# Municipal Solid Waste Route Optimizer

## Functional Requirements

| ID | Type | Description | Priority | Acceptance Criteria | Rationale |
|---|---|---|---|---|---|
| FR-001 | Functional | The system shall generate optimized daily collection routes including bins that have exceeded the 80% fill threshold. | High | Pass: The generated route includes all bins above 80% fill level unless manually excluded. Fail: An overflowing bin is omitted from the route. | Prevents overflowing bins and prioritizes urgent waste collection. |
| FR-002 | Functional | The system shall allow the Sanitation Supervisor to manually add or remove bins from a generated collection route. | High | Pass: The supervisor can successfully add or remove a bin before assigning the route. Fail: Route changes are not saved. | Allows human intervention when special situations occur. |
| FR-003 | Functional | The system shall allow the Truck Driver to view the assigned daily collection route. | High | Pass: The driver can view the correct route and list of assigned bins. Fail: The assigned route is not displayed. | Ensures drivers know which bins they must collect. |
| FR-004 | Functional | The system shall allow the Truck Driver to mark a bin as collected after completing the pickup. | High | Pass: The collection status of the selected bin changes to collected. Fail: The system does not update the collection status. | Helps track completed waste collection. |
| FR-005 | Functional | The system shall allow the Sanitation Supervisor to view and manage missed-pickup citizen complaints. | Medium | Pass: The supervisor can view a complaint and update its status. Fail: Complaint details or status cannot be accessed. | Helps ensure missed collections are tracked and resolved. |

## Non-Functional Requirements

| ID | Type | Description | Priority | Acceptance Criteria | Rationale |
|---|---|---|---|---|---|
| NFR-001 | Performance | The system shall recalculate routes for a fleet of 50 trucks across 10,000 bins in under 45 seconds. | High | Pass: Performance testing confirms route generation completes in under 45 seconds. Fail: Route generation exceeds 45 seconds. | Fast route generation is necessary for efficient daily operations. |
| NFR-002 | Security | The system shall allow only authorized users to access system features based on their assigned role. | High | Pass: A Sanitation Supervisor and Truck Driver can access only their authorized features. Fail: A user can access features belonging to another role. | Protects the system and prevents unauthorized actions. |

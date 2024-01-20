# 4+1 View Model
We describe our system architecture using the 4+1 view model [1].

## Scenarios View - Use Case Diagram
![image](uploads/79287bfe0b8b696e3cad986deaab30f3/image.png)

## Logical View - ER Diagram
**Important Remark:** id denotes postgres ID, whereas objectID denotes mongoDB ID -- this is important for database consistency
![ToothCheck_ER_Diagram](uploads/3f24cb6c644703fa87fcb95f35b806f9/ToothCheck_ER_Diagram.png)

## Process View - Sequence Diagram 
**Typical Use Case:** patient logs in and creates a booking.
![Screenshot_2024-01-09_085512](uploads/b77a3ffece8c2d0c5e424635ee0306b7/Screenshot_2024-01-09_085512.png)

## Development View - Component Diagram
![ToothCheck_System_Architecture](uploads/901de378f4d5b504a98bffa438b9667b/ToothCheck_System_Architecture.png)

## Physical View - Deployment Diagram
![ToothCheck_Deployment_Diagram](uploads/b08326dd6384733452fe29fb9f68c737/ToothCheck_Deployment_Diagram.png)

### References
[1] Kruchten, P. B. (1995). The 4+ 1 view model of architecture. IEEE software, 12(6), 42-50.
# Experiment 6 — UML Class, Use Case and Activity Diagrams for an Online Food Delivery System

**Student:** Rakul K (192525143)
**Course:** CSA1021 Software Engineering — Slot C
**Tool:** Umbrello

## Aim

To design the Class, Use Case and Activity diagrams for an Online Food Delivery System, showing its classes, attributes, methods, actors and workflow.

## Diagrams

### Class Diagram

Classes: `Customer`, `Restaurant`, `Menu`, `FoodItem`, `Order`, `Payment`, `DeliveryAgent`, `Delivery` — with attributes, methods, relationships and multiplicities (Customer places Order 1 to 0..*; Restaurant owns Menu and Menu contains FoodItem by composition; Order includes FoodItem by aggregation; Order has Payment and Delivery by composition; Restaurant receives Order; DeliveryAgent performs Delivery).

![Class Diagram](class-diagram.png)

### Use Case Diagram

Actors: Customer, Restaurant, Delivery Agent, Administrator.
Use cases: Browse Restaurants, Place Order, Make Payment, Track Order, Manage Menu, Accept Delivery.
Place Order `<<include>>` Make Payment.

![Use Case Diagram](use-case-diagram.png)

### Activity Diagram

Initial Node → Browse Restaurants → Select Restaurant and Food Items → Place Order → Make Payment → decision **Payment Successful?** — [No] Payment Failed – Retry Payment loops back to Make Payment; [Yes] Order Confirmed by Restaurant → Food Prepared and Picked Up → Out for Delivery → Order Delivered → Final Node.

![Activity Diagram](activity-diagram.png)

## Project file

- [Online_Food_Delivery_System.xmi](Online_Food_Delivery_System.xmi) — Umbrello project containing all three diagrams. Open it in Umbrello (or StarUML) to verify/edit; the PNGs above are the diagrams exported from Umbrello.

## Result

The Class, Use Case and Activity diagrams for the Online Food Delivery System were designed in Umbrello, saved as `Online_Food_Delivery_System.xmi`, exported as PNG images and verified successfully.

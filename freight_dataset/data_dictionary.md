# Freight dataset (synthetic)

Simulated road-freight company in India, 8 hubs. Bookings 1 Oct 2024 to 30 Sep 2026. Extract date: 30 Sep 2026.

|File|One row is|Key|Links|
|-|-|-|-|
|shipments|a shipment|shipment\_id|customer\_id, warehouse\_id, route\_id, vehicle\_id, driver\_id, trip\_id|
|delivery\_events|a tracking scan|event\_id|shipment\_id|
|customers|a customer|customer\_id||
|warehouses|an origin hub|warehouse\_id||
|routes|a hub to destination lane|route\_id||
|vehicles|a vehicle|vehicle\_id|home\_warehouse\_id|
|drivers|a driver|driver\_id|home\_warehouse\_id|

## Business rules

* A trip (trip\_id) is one vehicle run on one route, carrying one or more shipments.
* Trip cost (INR) = fixed\_cost\_per\_trip\_inr + distance\_km x cost\_per\_km\_inr + toll\_cost\_inr. Count it once per trip.
* Revenue = sum of freight\_charge\_inr.
* Late = actual\_delivery\_date after expected\_delivery\_date (delivered shipments only).
* Cancelled shipments have no trip, vehicle or driver.
* dates are day first (dd-mm-yyyy).
* weight\_kg is meant to be in kilograms.




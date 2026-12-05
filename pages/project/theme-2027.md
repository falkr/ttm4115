## Theme for 2027: An Online Marketplace for the Rental of Private Vehicles

---
type: figure
source: figures/Peer-to-Peer-Vehicle-Sharing-Marketplace.png
---

There are many ways to rent a vehicle ranging from traditional car-rental companies to various sharing companies for cars, bicycles, or e-scooters. However, there are usually no organizations to rent out one's private vehicles, when one does not need them. This is different than in the housing sector, in which organizations like Airbnb, Inc. offer online marketplaces for renting out houses, flats, or rooms, when they are not used by their owners. (At least that was the original idea.) Since it is well-known that private vehicles, particularly cars, demand significant space in the cities, especially if they are rarely used by their owners, such a service would be helpful for a better utilization of them.

From a technological point of view, a marketplace for private vehicles can be organized diffently. For instance, shared vehicles are often operated with the help of mobile phone apps, that allow their owners to localize the vehicles in their vicinity, to unlock them, and to pay. You should create a system for handling vehicles that provides some interesting features for the vehicles. For that, you should program components for the vehicles and the apps. Here, you are completely free to decide if you want to restrict yourself to particular types of private vehicles, or if you want a solution that can be used for all of them.

You will receive two Raspberry Pi computers, one of them with a [Sense HAT](https://www.raspberrypi.com/documentation/accessories/sense-hat.html). With these you could simulate for instance the control unit of a drone. 

**Scope of your project:** you may ask how many features a project should realize. This of course depends heavily on the complexity of the particular features you are aiming to implement. However, if you manage to realize three to four [use cases at the sea level](https://ttm4115.iik.ntnu.no/unit-4-req/preparation-1.html), preferably those that have some logical relationships with each other, it should be fine. Feel free to discuss the outline of the semester project on the discussion forum, we will refine the guidelines as we learn more together. 

Apart from being related to handling a marketplace for private vehicles, you have a lot of freedom. In the following, you will find **some ideas for possible** new features: 

* **Real-time tracking and simulated telemetry**, showing drone position, speed, battery level, and estimated delivery time. 

* **Fleet management and drone assignment logic**, where the system selects the best drone based on location, load capacity, and battery status. 

* **Battery simulation and energy modeling**, including automated decisions for charging, landing in charging stations, or forced return. 

* **Delivery prioritization rules**, where urgent or high-value deliveries override default standard route for delivery. 

* **User notifications and communication flow**, informing customers about each delivery stage (takeoff, flying & real-time location, issue detected, delivered, etc.).
  
* **Other interesting features...?**

**Note on the drone’s location data:** The RPi nodes are not equipped with GPS sensors. However, you can either develop a simple algorithm to generate the drone’s real-time location based on the packet source and destination, along with the UAV’s speed, or you may use publicly available open-source datasets that provide drone location data. Such datasets can be found on platforms like Kaggle, GitHub, and Hugging Face (e.g., [1](https://www.kaggle.com/datasets/ziya07/uav-coordination-dataset), [2](https://github.com/uavdelievery/Dataset?tab=readme-ov-file), [3](https://www.kaggle.com/datasets/ziya07/uav-autonomous-navigation-dataset), etc.).


We emphasize once again that the above features are **only examples** meant to illustrate the scope and possible direction of the project. You are encouraged to develop **your own ideas**, explore creative alternatives, and propose new features that align with your system concept or introduce novel features.  



[Theme 2026](theme-2026.html)


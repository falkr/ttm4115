## Theme for 2027: An Online Marketplace for the Rental of Private Vehicles

---
type: figure
source: figures/Peer-to-Peer-Vehicle-Sharing-Marketplace.png
---

There are many ways to rent a vehicle. The possibilities range from using traditional car-rental companies to various sharing models for cars, bicycles, or e-scooters. However, most organizations have their own fleets that are rented out. In contrast, we are interested in peer-to-peer vehicle sharing, in which people can rent out their own private vehicle to other people, when they do not need it themselves. Some peer-to-peer vehicle sharing organizations exist, for example, Getaround but they are not yet as common. This is different to the housing sector, in which organizations and companies like Airbnb, Inc. offer online marketplaces for renting out houses, flats, or rooms, when they are not used by their owners. It is well-known that private vehicles, particularly cars, demand significant space in the cities. This holds especially for vehicles that are rarely used by their owners so that they are mostly parked somewhere. An online marketplace for renting out private vehicles could be helpful to utilize them better, while the increased possibility for rentals might reduce the overall number of private vehicles existing.

From a technological point of view, a marketplace for private vehicles can be organized in various ways. For instance, shared e-scooters are often operated with the help of mobile phone apps, that allow their owners to localize free e-scooters in their vicinity, to unlock them, and to pay, while shared bicycles can be picked up at certain points using an access card.

Your team should create a system for handling the rental of private vehicles that provides some interesting features. To achieve this, you shall develop software for simulating vehicle functionality and implementing the online marketplace services. You are completely free to decide on which aspects of such a system you like to focus. For your inspiration, however, we added **some ideas for possible** new features that came to our minds: 

* **Smart ways to bring renters and owners of the vehicles together:** Above, we already named some possibilities but, maybe, you find a nice alternative. 

* **Methods to support the technical aspects of the rental:** Here, one can think of ways to access a vehicle like an automatic door opener linked to the rental application. Also solutions for the process of refueling/loading the vehicles or handling accident situations could be interesting.

* **Event-driven communication and notifications:** Use a pub/sub communication model to enable asynchronous information exchange between vehicles, the marketplace, and users. For example, vehicles can publish events related to their availability, location, battery level, or lock status, while interested users can subscribe to relevant events and receive automatic updates.

* **Communication flow between owners and renters:** What kinds of connection between the owner and renter are useful to realize? For instance, it might be reasonable to allow owners to track their vehicles, but how can that be realized in a manner that preserves the renters' privacy?

* **Protection of the environment:** Do you have any good idea how the system can be developed in order to improve environmental factors like reducing the CO<sub>2</sub> emission? 

You will receive two Raspberry Pi computers, one of them with a [Sense HAT](https://www.raspberrypi.com/documentation/accessories/sense-hat.html). With these you can, for instance, simulate functionality allowing a renter to unlock a vehicle. 

**Scope of your project:** You may ask how many features a project should realize. Of course, this depends on the complexity of the particular features you are aiming to implement. However, if you manage to realize three to four [use cases at the sea level](https://ttm4115.iik.ntnu.no/unit-4-req/preparation-1.html), preferably those that have some logical relationships with each other, it should be fine. Feel free to discuss the outline of the semester project on the discussion forum, we will refine the guidelines as we learn more together. 

We like to emphasize again that the above-mentioned features are **only examples** meant to illustrate the scope and possible direction of the project. You are encouraged to develop **your own ideas**, explore creative alternatives, and propose new features that align with your system concept or introduce novel features. The only condition is that your solution should be related to handling a marketplace for private vehicles.

[Theme 2026](theme-2026.html)


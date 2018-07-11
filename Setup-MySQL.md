## Installation
1. [Download](https://dev.mysql.com/downloads/workbench/) MySQL Workbench 
2. Install (follow installation wizard)
3. Create new connection

   * **Connection Name:** localhost
   * **Connection Method:** Standard (TCP/IP)
   * **Hostname:** 127.0.0.1
   * **Port:** 3306
   * **Username:** root   
   * **Default Schema:** (empty)

## Conventions
There are different types of conventions, everyone has their own preference. This is what I use:

*  **Table names:** One word, all lowercase, singular 

   _(example: "booking", "order", "ticket")_

*  **Primary keys:** One word, all lowercase, singular, ends with _id 

   _(example: "booking_id", "order_id", "ticket_id")_

*  **Attributes:** Underscore_case, all lowercase, singular 

   _(example: "booking_description", "order_cost", "ticket_number")_

*  **Many-to-many table name:** Underscore_case, all lowercase, singular, both tables' names 

   _(example: "user_booking", "order_item", "ticket_user")_

## Relationships
> Imagine a picnic by a river in the woods where there are bears. The river has fish and bears eat fish. Bears can also scare the picnic-goers by crashing the picnic
*  **Entities**

      - Bear

      - Picnic

      - Fish

*  **One-to-many:**
One bear crashes many picnics

One fish type can be eaten at many picnics

*  **Many-to-many** (bridge entity) 
Many types of bears eat many types of fish - each entry should be unique

## ERD
![bearspicnincs.png](https://github.com/Erik-Jonker/webdesign2/blob/master/bearspicnics.png)

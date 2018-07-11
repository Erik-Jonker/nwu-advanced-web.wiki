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

*  **Table name:** One word, all lowercase, singular 

   _(example: "booking", "order", "ticket")_

*  **Primary key:** One word, all lowercase, singular, ends with _id 

   _(example: "booking_id", "order_id", "ticket_id")_

*  **Attribute:** Underscore_case, all lowercase, singular 

   _(example: "booking_description", "order_cost", "ticket_number")_
## Relationships
## ERD
## Problem definition
    
 * need to build scalable & resilient architecture.

 * want to avoid any blocking to achieve best performance.
  
## Solution

 * Use microService Architecture.
  
 * To achieve async behaviour within microService, implement microService on Scala, Akka & Spray.

So, to proof the concept we will create two microServices to handle Ping & Echo request:

 * [async-api](https://github.com/irybakov/async-api) - Async ReSTful API
 * [async-stub](https://github.com/irybakov/async-stub) - Async Ping & Echo Service

#### Smart-proxy diagram

![smart-proxy](images/SmartProxy.png)
_NOTE: Items preceded by "[future:]" are beyond the scope of the MVP, and are to be removed and documented in a separate design document._

##### MVP inventory definition:
 - This defines what is to be created when inventory is generated, added to, or refreshed.
 - 6 booster boxes of varying sets
 - card packs for individual purchase - consisting of 5% - 80% of booster box capacity from 5 different sets
 - all products contain arbitrary pricing for now
 - [future:] these parameters will be configurable in server configuration
##### MVP Inventory generation:
- Initial inventory is generated when the app starts
- inventory maintained within application memory 
- [future:] Inventory persists when server is stopped/restarted.
##### When the `GetShopInventory` endpoint is called, a check of the existing inventory is made:
 - If inventory is below a given threshold, new inventory is added to existing inventory
   - [future:] this threshold is configurable
 - If inventory is "stale" (last refresh or addition to inventory exceeds 2 days), 60% - 85% of existing inventory is replaced with fresh inventory.
   - [future:] refresh timeframe and refresh parameters configurable in server configuration
 - [future:] implement some measure to ensure performance even if this endpoint is called regularly and in rapid succession.

#### TODOs:
 - Define MVP request object for GetShopInventory endpoint
 - Define MVP response object for GetShopInventory endpoint
 - Design how booster packs/booster boxes are built (MVP)
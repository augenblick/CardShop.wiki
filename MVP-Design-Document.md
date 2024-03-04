## API Endpoints
### Shop
* **`GetShopInventory()`**
  - returns a list of current CardShop inventory that is available for purchase (see [Inventory Design](./Inventory-Design))
* **`PurchaseProduct(List<int> productIds, int playerId, decimal payment)`** 
  - removes requested product from the existing CardShop inventory and adds it to the requesting player's inventory.

### User Inventory
These calls will include reference to authenticated user (token?)
* **`GetUserInventory()`**
* **`OpenProduct(productId, int numberToOpen)`**

### Account
We may be able to use some existing authentication framework for these
* **`CreateAccount()`**
* **`DeleteAccount()`**
* **`LogIn()`**
* **`LogOut()`**
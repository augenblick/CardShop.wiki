## API Endpoints
### Shop
* **`GetShopInventory()`**
  - returns a list of current CardShop inventory that is available for purchase (see [Inventory Design](./Inventory-Design))
* **`PurchaseProduct(List<int> productIds, int playerId, decimal payment)`** 
  - returns requested purchase item and removes that item from the existing CardShop inventory.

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
### Permissions

| Permission | Description | Default |
|------------|------------|----------|
| `chestshoprestrictions.info` | Allows viewing ChestShopRestrictions info with `/csr`. | op |
| `chestshoprestrictions.reload` | Allows reloading the ChestShopRestrictions configuration with `/csr reload`. | op |
| `chestshoprestrictions.showlimits` | Allows viewing the current ChestShopRestrictions limits with `/csr limits`. | true |
| `chestshoprestrictions.min.sell.bypass` | Bypasses the minimum sell price restriction when creating a ChestShop. | false |
| `chestshoprestrictions.min.buy.bypass` | Bypasses the minimum buy price restriction when creating a ChestShop. | false |
| `chestshoprestrictions.wholenumber.bypass` | Bypasses the whole-number-only price restriction when creating a ChestShop. | false |
| `chestshoprestrictions.maxshops.#` | Sets the maximum number of shops a player can create (replace `#` with a number). | false |
| `chestshoprestrictions.maxshops.bypass` | Bypasses the maximum shop count restriction. | op |

### Commands

| Command | Description | Permission | Default |
|---------|------------|------------|----------|
| `/csr` | Displays ChestShopRestrictions plugin information. | `chestshoprestrictions.info` | op |
| `/csr reload` | Reloads the ChestShopRestrictions configuration file. | `chestshoprestrictions.reload` | op |
| `/csr limits` | Shows the currently configured price and shop limits. | `chestshoprestrictions.showlimits` | true |
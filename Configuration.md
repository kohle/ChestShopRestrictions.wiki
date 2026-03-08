The configuration file (`/plugins/ChestShopRestrictions/config.yml`) determines the plugin behavior and which features are enabled.

The default configuration file is available at [`/src/main/resources/config.yml`](https://github.com/kohle/ChestShopRestrictions/blob/main/src/main/resources/config.yml).

### Minimum prices
The `minimum-prices` section sets the lowest price that a chest shop can use when being created.

The `sell` value is for the chest shop owner SELLING items TO players. The `buy` value is for the chest shop owner BUYING items FROM players.

Players with the `chestshoprestrictions.min.sell.bypass` and `chestshoprestrictions.min.buy.bypass` permissions are exempt from the respective minimum.

```
minimum-prices:
  buy: 1
  sell: 1
```

### Whole numbers only
The `whole-numbers-only` setting toggles if players can use decimals in chest shop prices when being created. This setting is helpful if you use item based economy plugins and don't want fractional currency.

```
whole-numbers-only: true
```

### Maximum shops with permissions
The `max-shops-enabled` setting toggles if players are limited in how many shops they can create with permissions. View the [Shop Creation Limits](https://github.com/kohle/ChestShopRestrictions/wiki/Shop-Creation-Limits) wiki for more information.

The player's limit will be based on the permission `chestshoprestrictions.maxshops.#` and shop counts are stored in `/plugins/ChestShopRestrictions/data.yml`.

```
max-shops-enabled: false
```

### Messages
Each player message can be configured using the [MiniMessage format](https://docs.papermc.io/adventure/minimessage/) and placeholders.

```
minimum-prices:
  buy: "<red>The minimum price for selling items is <price> <currency>."
  sell: "<red>The minimum price for buying items is <price> <currency>."

# Error message shown when a player tries to create a shop with a non-whole number price.
whole-numbers-only: "<red>The price must be a whole number."

# Error message shown when a player has reached their maximum number of shops.
# Available placeholders:
#   <max> - the player's max shop limit
max-shops: "<red>You have reached the maximum number of shops (<max>)."

# Limits message shown with /csr limits.
# Available placeholders:
#   <min_buy>        - minimum buy price
#   <min_sell>       - minimum sell price
#   <currency_buy>   - currency name for the buy amount
#   <currency_sell>  - currency name for the sell amount
#   <whole_numbers>  - "Yes" or "No"
limits: |
  <gold>Limits for chest shops:
  <yellow>Minimum for selling items: <min_buy> <currency_buy>
  <yellow>Minimum for buying items: <min_sell> <currency_sell>
  <yellow>Whole numbers only: <whole_numbers>
```
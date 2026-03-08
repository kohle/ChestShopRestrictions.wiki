ChestShopRestrictions can limit how many ChestShops a player is allowed to create. This can be used to give different ranks different shop limits (for example, Members can create 3 shops, VIPs can create 6, etc.).

> **Important:** The plugin only tracks shops created after it has been installed.
>
> Existing shops made before installation will **NOT** be counted.

### How It Works

Shop limits are controlled entirely through permissions. The permission format is:

`chestshoprestrictions.maxshops.#`

Replace `#` with the maximum number of shops that player (or rank) is allowed to create.

### Example

`chestshoprestrictions.maxshops.5`

Allows a player to create up to **5 shops**.

### Required Configuration

In [`config.yml`](https://github.com/kohle/ChestShopRestrictions/wiki/Configuration), set `max-shops-enabled: true` and restart your server.

### Permissions

| Permission | Description |
|------------|------------|
| `chestshoprestrictions.maxshops.#` | Sets the maximum number of shops a player can create (replace `#` with a number). |
| `chestshoprestrictions.maxshops.bypass` | Allows unlimited shops and bypasses all shop count limits. |

View the [Permissions and Commands](https://github.com/kohle/ChestShopRestrictions/wiki/Permissions-and-Commands) page for more information.
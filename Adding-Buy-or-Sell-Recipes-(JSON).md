You can add buy or sell offers as JSON recipes, either by creating your own datapack and adding new JSON recipes, or with KubeJS. KubeJS is the recommended approach for modpack developers.

### Recipe Types
There are four different recipe types:
- `adminshop:item_buying`
- `adminshop:item_selling`
- `adminshop:fluid_buying`
- `adminshop:fluid_selling`

## Item Buy Recipe
Item buy offers add a new item in the shop's "buy" section. It specifies which item you are buying and the item's price.

```json
{
  "type": "adminshop:item_buying",
  "price": <long>,
  "permit": <string> (optional),
  "result": {
    "item": <string>,
    "nbt": <string> (optional),
    "count": <int> (optional)
  }
}
```

**Example:**
```json
{
  "type": "adminshop:item_buying",
  "price": 100,
  "permit": "special",
  "result": {
    "item": "minecraft:paper",
    "nbt": "{display:{Name:'{\"text\":\"Special Paper!\"}'}}",
    "count": 4
  }
}
```

**Notes:**
- Item buy offers do *not* support item tags such as `forge:ingots/iron`
- The `permit`, `nbt`, and `count` fields are optional

## Item Sell Recipe
Item sell offers add a new item in the shop's "sell" section. It specifies the item you are selling and its value.

### Item ID Format:
```json
{
  "type": "adminshop:item_selling",
  "price": <long>,
  "permit": <string> (optional),
  "input": {
    "item": {
      "item": <string>,
      "nbt": <string> (optional),
      "count": <int> (optional)
    }
  }
}
```

### Item Tag Format:
```json
{
  "type": "adminshop:item_selling",
  "price": <long>,
  "permit": <string> (optional),
  "input": {
    "tag": {
      "tag": <string>,
      "nbt": <string> (optional),
      "count": <int> (optional)
    }
  }
}
```

**Examples:**
```json
{
  "type": "adminshop:item_selling",
  "price": 100,
  "input": {
    "tag": {
      "tag": "minecraft:wool",
      "count": 16
    }
  }
}
```

```json
{
  "type": "adminshop:item_selling",
  "price": 100,
  "input": {
    "item": {
      "item": "minecraft:paper",
      "count": 4,
      "nbt": "{display:{Name:'{\"text\":\"Special Paper!\"}'}}"
    }
  }
}
```

**Notes:**
- The `permit`, `nbt`, and `count` fields are optional
- The `tag` field doesn't include a `#` prefix (use `forge:ingots` instead of `#forge:ingots`)

## Fluid Buy Recipe
Fluid buy offers add a new fluid in the shop's "buy" section.

```json
{
  "type": "adminshop:fluid_buying",
  "price": <long>,
  "permit": <string> (optional),
  "result": {
    "fluid": <string>,
    "amount": <int> (optional)
  }
}
```

**Example:**
```json
{
  "type": "adminshop:fluid_buying",
  "price": 100,
  "result": {
    "fluid": "minecraft:water",
    "amount": 1000
  }
}
```

**Notes:**
- The `permit` field is optional
- The `amount` field is optional and defaults to 1000 mB (1 bucket) if not specified

## Fluid Sell Recipe
Fluid sell offers add a new fluid in the shop's "sell" section.

```json
{
  "type": "adminshop:fluid_selling",
  "price": <long>,
  "permit": <string> (optional),
  "result": {
    "fluid": <string>,
    "amount": <int> (optional)
  }
}
```

**Example:**
```json
{
  "type": "adminshop:fluid_selling",
  "price": 100,
  "result": {
    "fluid": "minecraft:lava",
    "amount": 1000
  }
}
```

**Notes:**
- The `permit` field is optional
- The `amount` field is optional and defaults to 1000 mB (1 bucket) if not specified
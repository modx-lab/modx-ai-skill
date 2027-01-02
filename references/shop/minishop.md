# miniShop2 and MiniShop3: traps

First find out which shop it is: both use `msProducts`. MiniShop3 is for MODX 3 and its JavaScript, services and cart API differ. Do not copy miniShop2 code into it. Orders in miniShop2: [recipes](orders.md).

## Look for a setting before writing code

- **Free delivery from a sum** is a field of the delivery method: "Free shipping threshold" (`free_delivery_amount`). No plugin or class is needed. Shop settings → Deliveries → edit the method.
  - It removes the method price, fixed or percent. A price by weight is still added.
  - A custom delivery class that overrides `getCost()` ignores it unless the class handles it.
- Delivery price by weight, extra price in percent, available payments: also fields of the method.
- Letters and their recipients: order statuses and `ms2_email_manager`.
- Related products: product links. Options: product options, not TVs.

Write a class or plugin only for rules the form does not have. If a field is missing, check the installed version.

## Lists

```html
[[msProducts?
    &parents=`12`
    &limit=`8`
    &sortby=`Data.price`
    &sortdir=`ASC`
    &includeThumbs=`120x90`
    &tpl=`product_row`
]]
```

- Product fields need the `Data` alias: `Data.price`, `Data.article`. ``&where=`{"Data.price:>":1000}` ``.
- `[[+120x90]]` is the thumbnail. The size must exist in the gallery source settings.
- Use `msProducts`, not `pdoResources`: it also sees additional categories.
- Options are filtered with `optionFilters`, TVs with `includeTVs`.
- `[[+price]]` is a formatted string. Do not calculate with it.
- A plugin can change the price: compare with the cart, not the field.

## Cart and orders

- Keep the class `ms2_form`, hidden `id`, `count`, `options`, and the button `name="ms2_action" value="cart/add"`.
- Calculate totals on the server: `$ms2->cart->status()` gives `total_cost`, `total_count`, `total_weight`.
- Change a status with `changeOrderStatus($orderId, $statusId)`. `$order->set('status')` sends no letters and fires no events.
- **Never pass a request ID to `msGetOrder` as `&id`**: the owner check is skipped.
- Put custom classes in `core/components/minishop2/custom/`. Copy stock chunks before editing: an update replaces them.
- To stop an action in a plugin use `$modx->event->output('Text')`.
- MiniShop3: keep `variant_id` in the card if variants are on.

## mFilter2

```html
[[!mFilter2?
    &parents=`12`
    &class=`msProduct`
    &element=`msProducts`
    &filters=`ms|price:number`
    &tplFilter.outer.ms|price=`tpl.mFilter2.filter.slider`
    &tplFilter.row.ms|price=`tpl.mFilter2.filter.number`
]]
```

- Keys are `table|field:method`: `ms|price:number`, `resource|parent:parents`, `tv|color`, `msoption|size`.
- Keep the wrapper `#mse2_mfilter` with `[[+filters]]` and `[[+results]]`.
- Results are replaced by AJAX. Restart sliders or scroll to the list in `$(document).on('mse2_load', function () { ... })`. Bind it once, not inside a `change` handler, or it runs more times after each click.

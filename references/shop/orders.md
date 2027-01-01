# miniShop2 orders

Change: prices, field names, page and chunk names.

Checked against miniShop2 4.4.2. Change orders with plugins and handler classes, not with edits in the package. For the catalog and the cart see [miniShop2](minishop.md).

A plugin on a shop event stops the action with `$modx->event->output('Text')`. An empty answer lets it continue.

## Delivery price by order total

First look at the delivery method itself. It already has a fixed or percent price, a price by weight and a free delivery threshold. Write a class only for other rules.

Create `core/components/minishop2/custom/delivery/citydelivery.class.php`:

```php
<?php
class CityDelivery extends msDeliveryHandler
{
    private $base = 500;
    private $steps = array(3000 => 300, 10000 => 0); // from total => price, ascending

    public function getCost(msOrderInterface $order, msDelivery $delivery, $cost = 0.0)
    {
        $cart = $this->ms2->cart->status();
        $price = $this->base;
        foreach ($this->steps as $from => $value) {
            if ($cart['total_cost'] >= $from) {
                $price = $value;
            }
        }
        return $cost + $price;
    }
}
```

Enter `CityDelivery` as the class of the delivery method. Use `total_count` or `total_weight` for other rules. The method returns the incoming cost plus delivery, not the delivery alone. If the class is missing, the shop logs an error and uses the standard price.

## Minimum order total

Plugin on `msOnSubmitOrder`. Create the system setting `mysite_min_order` yourself.

```php
<?php
if ($modx->event->name !== 'msOnSubmitOrder') {
    return;
}
$min = (float) $modx->getOption('mysite_min_order', null, 0);
$cart = $order->ms2->cart->status();
if ($min > 0 && $cart['total_cost'] < $min) {
    $modx->event->output('Minimum order: ' . $min);
}
```

Show the same limit in the cart. The plugin is the real check, because a request can skip the page.

## Extra fields in an order

Put inputs with a common prefix inside the order form, for example `ext_company` and `ext_tax_id`. Save them with a plugin on `msOnBeforeCreateOrder`:

```php
<?php
if ($modx->event->name !== 'msOnBeforeCreateOrder') {
    return;
}
$fields = array('ext_company', 'ext_tax_id');
$address = $msOrder->getOne('Address');
if (!$address) {
    return;
}
$data = $address->get('properties');
$data = is_array($data) ? $data : array();
foreach ($fields as $key) {
    if (isset($_POST[$key]) && is_string($_POST[$key])) {
        $data[$key] = mb_substr(trim(strip_tags($_POST[$key])), 0, 200);
    }
}
$address->set('properties', $data);
if (!$address->isNew()) {
    $address->save();
}
```

`properties` is a JSON field. Pass an array and do not encode it yourself. Print a value in a letter with `{$address.properties.ext_company | esc}`. The order window in the Manager does not show these values. Add them there with a script on `msOnManagerCustomCssJs`, or copy them into `order_comment`.

## Letters

Status letters are chunks chosen in the status settings. They extend `tpl.msEmail` and fill its blocks `title`, `products`, `address`, `payment` and `delivery`. Make your own copy and select it in the status. An update can replace the stock chunks. Manager addresses come from `ms2_email_manager`.

## Order history for a customer

```html
{if $_modx->isAuthenticated($_modx->context.key)}
    {'!pdoPage' | snippet : [
        'element' => 'pdoResources',
        'class' => 'msOrder',
        'loadModels' => 'minishop2',
        'parents' => 0,
        'where' => ['user_id' => $_modx->user.id],
        'sortby' => 'id',
        'sortdir' => 'DESC',
        'limit' => 10,
        'tpl' => 'order_row'
    ]}
    {'page.nav' | placeholder}
{/if}
```

Link each row to a page that holds an uncached `[[!msGetOrder]]` and add `?msorder=` with the order ID. The snippet then checks that the order belongs to the visitor.

**Never pass the ID from the request as `&id`.** With that parameter `msGetOrder` skips the owner check and shows any order.

## Change a status in PHP

A fragment for a snippet, plugin or script:

```php
$result = $modx->getService('miniShop2')->changeOrderStatus($orderId, $statusId);
if ($result !== true) {
    $modx->log(modX::LOG_LEVEL_ERROR, 'Order status: ' . $result);
}
```

This writes the log, fires events and sends letters. Setting the field directly does none of that. A final status cannot be changed.

Test as a guest and as a customer: totals on both sides of each threshold, an order with extra fields, both letters, and another customer's order ID in the link.

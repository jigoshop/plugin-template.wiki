### Adding settings page
```php
add_filter('jigoshop\admin\settings', function($tabs){
    $tabs[] = new SettingsTab();
}
```
Where `SettingsTab()` must implement [Jigoshop\Admin\Settings\TabInterface](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Admin/Settings/TabInterface.php) interface. 
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Admin/Settings/GeneralTab.php)

### Adding payment gateways
```php
add_filter('jigoshop\payment\gateways', function($tabs){
    $tabs[] = new Gateway();
}
```
Where `Gateway()` must implement [Jigoshop\Payment\Method](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Payment/Method.php) interface. 
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Payment/Cheque.php)

### Adding shipping methods
```php
add_filter('jigoshop\shipping\methods', function($tabs){
    $tabs[] = new Method();
}
```
Where `Method()` must implement [Jigoshop\Shipping\Method](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Shipping/Method.php) interface.
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Shipping/FlatRate.php)

### Managing Jigoshop Options
To get access to [Jigoshop\Core\Options] object
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Core/Options.php)
use:
```php
$options = \Jigoshop\Integration::getOptions();
```
####To manage a single option
```php
$options->get('extensions.plugin_slug.settings.option1', $default);
$options->manage('extensions.plugin_slug.settings.option1', $value);
```
`$default` variable will be returned when `extensions.plugin_slug.settings.option1` does not exists.

####To get all plugin settings
```php
$options = \Jigoshop\Integration::getOptions()->get('extensions.plugin_slug', $default)
```
it will then return an array: 
```php
array(
    'settings' => array(
        'option1' => 'value'
    )
);### Adding settings page
```php
add_filter('jigoshop\admin\settings', function($tabs){
    $tabs[] = new SettingsTab();
}
```
Where `SettingsTab()` must implement [Jigoshop\Admin\Settings\TabInterface](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Admin/Settings/TabInterface.php) interface.
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Admin/Settings/GeneralTab.php)

### Adding payment gateways
```php
add_filter('jigoshop\payment\gateways', function($tabs){
    $tabs[] = new Gateway();
}
```
Where `Gateway()` must implement [Jigoshop\Payment\Method](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Payment/Method.php) interface.
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Payment/Cheque.php)

### Adding shipping methods
```php
add_filter('jigoshop\shipping\methods', function($tabs){
    $tabs[] = new Method();
}
```
Where `Method()` must implement [Jigoshop\Shipping\Method](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Shipping/Method.php) interface.
Here you can find an [implementation]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Shipping/FlatRate.php)

### Managing Jigoshop Options
To get access to object [Jigoshop\Core\Options]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Core/Options.php)
use:
```php
$options = \Jigoshop\Integration::getOptions();
```
To manage a single option use:
```php
$options->get('extensions.plugin_slug.settings.option1', $default);
$options->manage('extensions.plugin_slug.settings.option1', $value);
```
`$default` variable will be returned when `extensions.plugin_slug.settings.option1` does not exists.

To get all of your plugin settings use:
```php
$options = \Jigoshop\Integration::getOptions()->get('extensions.plugin_slug', $default)
```
It will then return an array: 
```php
array(
    'settings' => array(
        'option1' => 'value'
    )
);
```
###To get Cart for the current user use:
```php
\Jigoshop\Integration::getCart();
```
It will return a [\Jigoshop\Entity\Cart] object.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Cart.php)

###To get an Order object use:
```php
\Jigoshop\Integration::getOrderService()->find($id);
```
It will return a object specified by $id [\Jigoshop\Entity\Order]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Order.php).
To use other ways to get the order please check the implementation of [Jigoshop\Service\OrderService](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Service/OrderService.php)

###To get a Product object use:
```php
\Jigoshop\Integration::getProductService()->find($id);
```
It will return a [\Jigoshop\Entity\Product]object specified by $id.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Product.php)
To use other ways to get the product please check the implementation of [Jigoshop\Service\ProductService](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Service/ProductService.php)

### To check which Jigoshop page is loaded use:
```php
\Jigoshop\Frontend\Pages::is($page);
```
The list of avaliable pages you can find [here]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Frontend/Pages.php#L17)

```
###To get the Cart for the current user use:
```php
\Jigoshop\Integration::getCart();
```
It will return a [\Jigoshop\Entity\Cart] object.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Cart.php)

###To get an Order object use:
```php
\Jigoshop\Integration::getOrderService()->find($id);
```
It will return a [\Jigoshop\Entity\Order] object specified by $id.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Order.php)
To use other ways to get the order please check the implementation of [Jigoshop\Service\OrderService](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Service/OrderService.php)

###To get a Product object use:
```php
\Jigoshop\Integration::getProductService()->find($id);
```interface
It will return a [\Jigoshop\Entity\Product] object specified by $id.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Entity/Product.php)
To use other ways to get product please check the implementation of [Jigoshop\Service\ProductService](https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Service/ProductService.php)

### To check which Jigoshop page is loaded use:
#### For frontend
```php
\Jigoshop\Frontend\Pages::is($page);
```
The list of avaliable pages you can find [here]
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Frontend/Pages.php#L17)
#### For backend
```php
\Jigoshop\Integration::getAdminPages()->isProductsList();
```
Which will return an [\Jigoshop\Admin\Pages] object.
(https://github.com/jigoshop/Jigoshop2/blob/master/src/Jigoshop/Admin/Pages.php)


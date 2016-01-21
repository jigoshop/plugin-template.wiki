### apply_filters

* src\Jigoshop
	* Integration.php
		* apply_filters('jigoshop_order_product_title', $value, $product, $item);
		* apply_filters('jigoshop_product_get_regular_price', $state['regular_price'], $id);
		* apply_filters('jigoshop_product_get_price_html', $html, new \jigoshop_product($product), $price);
		* apply_filters('jigoshop_add_to_cart_validation', $value, $id, $quantity);
		* apply_filters('jigoshop_product_get_price', $price, $product->getId());
		* apply_filters('jigoshop_cart_product_title', $value, new \jigoshop_product($product));
		* apply_filters('jigoshop_product_price_display_in_cart', $value, $product->getId(), $values);
		* apply_filters('jigoshop_product_total_display_in_cart', $value, $product->getId(), $values);
		* apply_filters('jigoshop_product_subtotal_display_in_cart', $value, $product->getId(), $values);
		* apply_filters('jigoshop_payment_gateways', array());
		* apply_filters('jigoshop_shipping_methods', array());
* src\Jigoshop\Container
	* Configuration.php
		* apply_filters('jigoshop\container\configuration', $configurations);
* src\Jigoshop\Core
	* Emails.php
		* apply_filters('jigoshop_order_email_variables_description', array(
* src\Jigoshop\Entity\Order
	* Item.php
		* apply_filters('jigoshop\internal\order\item', null, $data['product']);
* src\Jigoshop\Frontend\Page
	* Product.php
		* apply_filters('jigoshop\product\image_classes', array(), $product);
* src\Jigoshop\Helper
	* Api.php
		* apply_filters('jigoshop_api_get_endpoint_url', $url, $endpoint, $value, $permalink);
	* Formatter.php
		* apply_filters('jigoshop\formatter\date', date($fullFormat, $timestamp), $fullFormat, $timestamp);
		* apply_filters('jigoshop\formatter\date', date($format, $timestamp), $format, $timestamp);
	* Order.php
		* apply_filters('jigoshop_get_cancel_order', $url);
	* Product.php
		* apply_filters('jigoshop\helper\product\get_price_html', __('Price not announced', 'jigoshop'), '', $product);
		* apply_filters('jigoshop\helper\product\get_price', '', $product);
		* apply_filters('jigoshop\helper\product\get_price_html', $result, $price, $product);
		* apply_filters('jigoshop\helper\product\is_on_sales', $status, $product);
		* apply_filters('jigoshop\helper\product\get_stock', '', $product);
		* apply_filters('jigoshop\helper\product\cart_form\type', $product->getType(), $product, $template);
		* apply_filters('jigoshop\helper\product\item_data', $data, $item);
		* apply_filters('jigoshop_star_rating_size' . $location, 16);
	* Scripts.php
		* apply_filters('jigoshop\script\register', $handle, $src, $dependencies, $options);
		* apply_filters('jigoshop\script\add', $handle, $src, $dependencies, $options);
		* apply_filters('jigoshop\script\localize', $handle, $variable, $value);
		* apply_filters('jigoshop\script\remove', $handle, $options);
	* Styles.php
		* apply_filters('jigoshop\style\register', $handle, $src, $dependencies, $options);
		* apply_filters('jigoshop\style\add', $handle, $src, $dependencies, $options);
		* apply_filters('jigoshop\style\remove', $handle, $options);
* src\Jigoshop\Widget
	* BestSellers.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Best Sellers', 'jigoshop'), $instance, $this->id_base);
	* Cart.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Cart', 'jigoshop'), $instance, $this->id_base);
	* FeaturedProducts.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Featured Products', 'jigoshop'), $instance, $this->id_base);
	* LayeredNav.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Filter by Attributes', 'jigoshop'), $instance, $this->id_base);
		* apply_filters('jigoshop_get_hidden_fields', array());
	* PriceFilter.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Filter by Price', 'jigoshop'), $instance, $this->id_base);
		* apply_filters('jigoshop\get_fields', array());
	* ProductCategories.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Product Categories', 'jigoshop'), $instance, $this->id_base);
		* apply_filters('jigoshop_product_cat_widget_terms', $category->term_id, $categories);
	* ProductSearch.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Product Search', 'jigoshop'), $instance, $this->id_base);
		* apply_filters('jigoshop\get_fields', array());
	* ProductsOnSale.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Special Offers', 'jigoshop'), $instance, $this->id_base);
	* ProductTagCloud.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Product Tags', 'jigoshop'), $instance, $this->id_base);
	* RandomProducts.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Random Products', 'jigoshop'), $instance, $this->id_base);
	* RecentlyViewedProducts.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Recently Viewed Products', 'jigoshop'), $instance, $this->id_base);
	* RecentProducts.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('New Products', 'jigoshop'), $instance, $this->id_base);
	* RecentReviews.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Recent Reviews', 'jigoshop'), $instance, $this->id_base);
	* TopRated.php
		* apply_filters('widget_title', ($instance['title']) ? $instance['title'] : __('Top Rated Products', 'jigoshop'), $instance, $this->id_base);
	* UserLogin.php
		* apply_filters('jigoshop_widget_logout_user_links', array(
		* apply_filters('jigoshop_widget_login_user_links', array());
		* apply_filters('jigoshop_widget_login_redirect', $accountUrl);
* templates
	* shop.php
		* apply_filters('jigoshop\shop\content\title', '<h1 class="page-title">' . $title . '</h1>');
		* apply_filters('the_content', $content);
* templates\admin\product\box\attributes
	* attribute.php
		* apply_filters('jigoshop\template\admin\product\attribute\multiselect\value', $option->getId(), $attribute, $option),
		* apply_filters('jigoshop\template\admin\product\attribute\select\value', $attribute->getValue(), $attribute),
		* apply_filters('jigoshop\template\admin\product\attribute\text\value', $attribute->getValue(), $attribute),
* templates\shop\cart\item
	* downloadable.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
		* apply_filters('jigoshop\template\shop\cart\product_title', $product->getName(), $product);
		* apply_filters('jigoshop\template\shop\cart\product_price', Product::formatPrice($price), $price, $product, $item);
		* apply_filters('jigoshop\template\shop\cart\product_subtotal', Product::formatPrice($item->getQuantity() * $price), $item->getQuantity() * $price, $product, $item);
	* simple.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
		* apply_filters('jigoshop\template\shop\cart\product_title', $product->getName(), $product);</a>
		* apply_filters('jigoshop\template\shop\cart\product_price', Product::formatPrice($price), $price, $product, $item);</td>
		* apply_filters('jigoshop\template\shop\cart\product_subtotal', Product::formatPrice($item->getQuantity() * $price), $item->getQuantity() * $price, $product, $item);
	* variable.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
		* apply_filters('jigoshop\template\shop\cart\product_title', $product->getName(), $product);
		* apply_filters('jigoshop\template\shop\cart\product_price', Product::formatPrice($price), $price, $product, $item);
		* apply_filters('jigoshop\template\shop\cart\product_subtotal', Product::formatPrice($item->getQuantity() * $price), $item->getQuantity() * $price, $product, $item);
* templates\shop\checkout\item
	* downloadable.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
	* simple.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
	* variable.php
		* apply_filters('jigoshop\cart\product_url', get_permalink($product->getId()), $key);
* templates\widget\product_categories
	* list.php
		* apply_filters('widget_product_categories_args', $args));
* templates\widget\product_tag_cloud
	* widget.php
		* apply_filters('widget_tag_cloud_args', array('taxonomy' => Types::PRODUCT_TAG)));

### ApllyFilters

* src\Jigoshop
	* Widget.php
		* $this->wp->applyFilters('jigoshop\widget\init', $this->getDefaultWidgets());
* src\Jigoshop\Admin\Page
	* Coupons.php
		* $this->wp->applyFilters('jigoshop\admin\coupons\columns', array(
	* Order.php
		* $this->wp->applyFilters('jigoshop\cart\add', null, $product);
		* $this->wp->applyFilters('jigoshop\admin\order\update_product', $item, $order);
		* $this->wp->applyFilters('jigoshop\admin\order\update_product', $item, $order);
		* $this->wp->applyFilters('jigoshop\admin\order\billing_fields', array(
		* $this->wp->applyFilters('jigoshop\admin\order\shipping_fields', array(
	* Orders.php
		* $this->wp->applyFilters('post_date_column_time', $date, $post);
	* Product.php
		* $this->wp->applyFilters('jigoshop\admin\product\menu', array(
		* $this->wp->applyFilters('jigoshop\admin\product\tabs', array(
* src\Jigoshop\Admin\Reports
	* Chart.php
		* $this->wp->applyFilters('jigoshop/admin/reports/chart/report_query_args', $args);
	* CustomersTab.php
		* $this->wp->applyFilters('jigoshop/admin/reports/customers/types', array(
	* SalesTab.php
		* $this->wp->applyFilters('jigoshop/admin/reports/sales/types', array(
	* StockTab.php
		* $this->wp->applyFilters('jigoshop/admin/reports/stock/types', array(
* src\Jigoshop\Admin\Reports\Chart
	* ByCategory.php
		* $this->wp->applyFilters('jigoshop/admin/reports/by_category/products_in_category', $productIds, $categoryId));
		* $this->wp->applyFilters('jigoshop/admin/reports/by_category/widgets', $widgets);
		* $this->wp->applyFilters('jigoshop/admin/reports/by_category/chart_colours', array(
	* ByDate.php
		* $this->wp->applyFilters('jigoshop/admin/reports/by_date/widgets', $widgets);
		* $this->wp->applyFilters('jigoshop/admin/reports/by_date/chart_colours', array(
	* ByProduct.php
		* $this->wp->applyFilters('jigoshop/admin/reports/by_product/widgets', $widgets);
		* $this->wp->applyFilters('jigoshop/admin/reports/by_product/chart_colours', array(
	* DiscountSummary.php
		* $this->wp->applyFilters('jigoshop/admin/reports/discount_summary/chart_colours', array(
* src\Jigoshop\Admin\Reports\Table
	* CustomerList.php
		* $this->wp->applyFilters('jigoshop/admin/reports/table/customer_list/columns', $this->columns);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/customer_list/user_actions', $actions, $user);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/customer_list/row', '', $user, $columnKey);
	* LowInStock.php
		* $this->wp->applyFilters('jigoshop/admin/reports/table/low_in_stock/columns', $this->columns);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/low_in_stock/user_actions', $actions, $item);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/low_in_stock/row', '', $item, $columnKey);
	* MostStocked.php
		* $this->wp->applyFilters('jigoshop/admin/reports/table/most_stocked/columns', $this->columns);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/most_stocked/user_actions', $actions, $item);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/most_stocked/row', '', $item, $columnKey);
	* OutOfStock.php
		* $this->wp->applyFilters('jigoshop/admin/reports/table/out_of_stock/columns', $this->columns);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/out_of_stock/user_actions', $actions, $item);
		* $this->wp->applyFilters('jigoshop/admin/reports/table/out_of_stock/row', '', $item, $columnKey);
* src\Jigoshop\Admin\Settings
	* ShoppingTab.php
		* $this->addToCartRedirectionOptions = $wp->applyFilters('jigoshop\admin\settings\shopping\add_to_cart_redirect', array(
		* $this->backToShopRedirectionOptions = $wp->applyFilters('jigoshop\admin\settings\shopping\continue_shopping_redirect', array(
		* $this->catalogOrderBy = $wp->applyFilters('jigoshop\admin\settings\shopping\catalog_order_by', array(
		* $this->catalogOrder = $wp->applyFilters('jigoshop\admin\settings\shopping\catalog_order', array(
* src\Jigoshop\Admin\SystemInfo
	* SystemStatusTab.php
		* $this->wp->applyFilters('jigoshop\admin\system_info\system_status\overrides_scan_paths', array('jigoshop' => JIGOSHOP_DIR . '/templates/'));
	* ToolsTab.php
		* $this->wp->applyFilters('jigoshop/admin/system_info/tools/log_files', array('jigoshop', 'jigoshop.debug'));
* src\Jigoshop\Api
	* DownloadFile.php
		* $this->wp->applyFilters('jigoshop\downloadable\file_path', $file, $itemKey, $order);
* src\Jigoshop\Core
	* Emails.php
		* $this->wp->applyFilters('jigoshop\emails\order_variables', array(
		* $this->wp->applyFilters('jigoshop\emails\product_title', $item->getName(), $product, $item), ENT_QUOTES, 'UTF-8');
		* $this->wp->applyFilters('jigoshop\emails\order_item', $itemResult, $item, $order);
	* Options.php
		* $this->wp->applyFilters('jigoshop\image\sizes', array(
		* $this->wp->applyFilters('jigoshop\image\size\crop', $sizes['tiny']['crop'], self::IMAGE_TINY),
		* $this->wp->applyFilters('jigoshop\image\size\crop', $sizes['thumbnail']['crop'], self::IMAGE_THUMBNAIL),
		* $this->wp->applyFilters('jigoshop\image\size\crop', $sizes['small']['crop'], self::IMAGE_SMALL),
		* $this->wp->applyFilters('jigoshop\image\size\crop', $sizes['large']['crop'], self::IMAGE_LARGE),
		* $this->wp->applyFilters('jigoshop\product\types', $this->get('enabled_product_types', array(
	* Roles.php
		* $wp->applyFilters('jigoshop\role\customer', array(
		* $wp->applyFilters('jigoshop\role\shop_manager', array(
		* $this->wp->applyFilters('jigoshop\capability\types', array(Types::PRODUCT, Types::ORDER, Types::EMAIL, Types::COUPON));
* src\Jigoshop\Core\Types\Product
	* Variable.php
		* $allowedSubtypes = $wp->applyFilters('jigoshop\core\types\variable\subtypes', array());
* src\Jigoshop\Entity
	* Cart.php
		* $this->wp->applyFilters('jigoshop\cart\validate_new_item', true, $product->getId(), $item->getQuantity());
		* $this->wp->applyFilters('jigoshop\cart\new_item', $item);
	* Order.php
		* $this->wp->applyFilters('jigoshop\order\shipping_tax', $this->shippingTax, $method, $this);
		* $this->wp->applyFilters('jigoshop\order\shipping_price', $this->shippingPrice, $method, $this);
	* Product.php
		* $this->wp->applyFilters('jigoshop\product\set_size', $size, $this);
		* $this->wp->applyFilters('jigoshop\product\add_attribute', $attribute, $this);
		* $this->wp->applyFilters('jigoshop\product\delete_attribute', $attribute, $this);
		* $this->wp->applyFilters('jigoshop\product\restore_state', $state);
* src\Jigoshop\Entity\Order
	* Status.php
		* self::$wp->applyFilters('jigoshop\order\statuses', array(
* src\Jigoshop\Entity\Product
	* External.php
		* $this->wp->applyFilters('jigoshop\product\get_price', $this->calculatePrice(), $this);
		* $this->wp->applyFilters('jigoshop\product\set_sales', $sales, $this);
	* Simple.php
		* $this->wp->applyFilters('jigoshop\product\get_price', $this->calculatePrice(), $this);
		* $this->wp->applyFilters('jigoshop\product\set_stock', $stock, $this);
		* $this->wp->applyFilters('jigoshop\product\set_sales', $sales, $this);
	* Variable.php
		* $this->wp->applyFilters('jigoshop\product\set_sales', $sales, $this);
	* Virtual.php
		* $this->wp->applyFilters('jigoshop\product\get_price', $this->calculatePrice(), $this);
		* $this->wp->applyFilters('jigoshop\product\set_stock', $stock, $this);
		* $this->wp->applyFilters('jigoshop\product\set_sales', $sales, $this);
* src\Jigoshop\Factory
	* Coupon.php
		* $this->wp->applyFilters('jigoshop\find\coupon', $coupon, $state);
	* Customer.php
		* $this->wp->applyFilters('jigoshop\find\customer', $customer, $state);
	* CustomerService.php
		* $this->wp->applyFilters('jigoshop\core\get_customer_service', $service);
	* Email.php
		* $this->wp->applyFilters('jigoshop\find\email', $email, $state);
	* Order.php
		* $this->wp->applyFilters('jigoshop\factory\order\create', $this->fill($order, $data));
		* $this->wp->applyFilters('jigoshop\factory\order\fetch\before', $order);
		* $this->wp->applyFilters('jigoshop\find\order', $order, $state);
		* $this->wp->applyFilters('jigoshop\factory\order\find_product', $product, $item);
		* $this->wp->applyFilters('jigoshop\factory\order\fetch\after_customer', $order);
		* $this->wp->applyFilters('jigoshop\factory\order\fill', $order);
	* OrderService.php
		* $this->wp->applyFilters('jigoshop\core\get_order_service', $service);
	* PaymentService.php
		* $this->wp->applyFilters('jigoshop\core\get_payment_service', $service);
	* Product.php
		* $this->wp->applyFilters('jigoshop\find\product', $product, $state);
		* $this->wp->applyFilters('jigoshop\factory\product\create_attribute', null, $type, $exists);
	* ProductService.php
		* $this->wp->applyFilters('jigoshop\core\get_product_service', $service);
	* ShippingService.php
		* $this->wp->applyFilters('jigoshop\core\get_shipping_service', $service);
	* TaxService.php
		* $this->wp->applyFilters('jigoshop\core\get_tax_service', $service);
* src\Jigoshop\Factory\Product
	* VariableService.php
		* $this->wp->applyFilters('jigoshop\core\get_product_variable_service', $service);
* src\Jigoshop\Frontend\Page
	* AbstractProductList.php
		* $this->wp->applyFilters('jigoshop\cart\add', null, $product);
	* Checkout.php
		* $this->wp->applyFilters('jigoshop\checkout\order', $order);
		* $this->wp->applyFilters('jigoshop\checkout\redirect_page_id', $this->options->getPageId(Pages::THANK_YOU)));
		* $this->wp->applyFilters('jigoshop\checkout\new_user_notification', true, $id))
		* $this->wp->applyFilters('jigoshop\checkout\is_shipping_required', false, $item))
		* $this->wp->applyFilters('jigoshop\checkout\billing_fields', self::getDefaultBillingFields($address));
		* $this->wp->applyFilters('jigoshop\checkout\shipping_fields', self::getDefaultShippingFields($address));
	* Product.php
		* $this->wp->applyFilters('jigoshop\cart\add', null, $product);
		* $this->wp->applyFilters('jigoshop\product\tabs', $tabs);
* src\Jigoshop\Frontend\Page\Checkout
	* Pay.php
		* $this->wp->applyFilters('jigoshop\checkout\redirect_page_id', $this->options->getPageId(Pages::THANK_YOU)));
		* $this->wp->applyFilters('jigoshop\pay\render', '', $order);
* src\Jigoshop\Payment
	* PayPal.php
		* $this->wp->applyFilters('jigoshop\checkout\redirect_page_id', $this->options->getPageId(Pages::THANK_YOU));
		* $this->wp->applyFilters('jigoshop\paypal\item_price', $item->getPrice(), $item), $this->decimals);
		* $this->wp->applyFilters('jigoshop\paypal\args', $args);
* src\Jigoshop\Query
	* Interceptor.php
		* $this->wp->applyFilters('jigoshop\query\cart', $request, $request);
		* $this->wp->applyFilters('jigoshop\query\account', $request, $request);
		* $this->wp->applyFilters('jigoshop\query\product_category_list', $result, $request);
		* $this->wp->applyFilters('jigoshop\query\product_list_base', $result, $request);
		* $this->wp->applyFilters('jigoshop\query\product_tag_list', $result, $request);
		* $this->wp->applyFilters('jigoshop\query\product_list', $result, $request);
		* $this->wp->applyFilters('jigoshop\query\product', $result, $request);
* src\Jigoshop\Service
	* CartService.php
		* $this->wp->applyFilters('jigoshop\service\cart\get', $cart, $state);
	* CouponService.php
		* $this->wp->applyFilters('jigoshop\service\coupon\types', array(
	* OrderService.php
		* $this->wp->applyFilters('jigoshop\service\order\find_for_post', $this->factory->fetch($post), $post);
		* $this->wp->applyFilters('jigoshop\service\order\create_from_cart', $this->factory->fromCart($cart), $cart);
		* $this->wp->applyFilters('jigoshop\product\reduce_stock_status', Order\Status::PROCESSING, $object);
		* $this->wp->applyFilters('jigoshop\product\get_stock', false, $item);
		* $this->wp->applyFilters('jigoshop\service\order\next_order_number', $wpdb->get_var($wpdb->prepare("SELECT MAX(ID)+1 FROM {$wpdb->posts} WHERE post_type = %s", array(Types::ORDER))));
		* $this->wp->applyFilters('jigoshop\service\order\add_note', $comment, $order, $note, $private);
		* $this->wp->applyFilters('jigoshop\service\order\find_by_query', $orders, $query);
		* $this->wp->applyFilters('jigoshop\service\order\find', $this->factory->fetch($post), $id);
		* $this->wp->applyFilters('jigoshop\service\order\find_for_user', $this->findByQuery($query), $userId);
	* ProductService.php
		* $this->wp->applyFilters('jigoshop\service\product\find', $this->factory->fetch($post), $id);
		* $this->wp->applyFilters('jigoshop\service\product\find_for_post', $this->factory->fetch($post), $post);
		* $this->wp->applyFilters('jigoshop\service\product\find_for_state', $product, $state);
		* $this->wp->applyFilters('jigoshop\service\product\find_like', $this->findByQuery($query), $name);
		* $this->wp->applyFilters('jigoshop\service\product\find_by_query', $products, $query);
		* $this->wp->applyFilters('jigoshop\cart\generate_item_key', $parts, $item);
* src\Jigoshop\Web
	* CategoryWalker.php
		* $this->wp->applyFilters('list_product_cats', $category->name, $category);
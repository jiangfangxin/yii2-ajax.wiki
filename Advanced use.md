# Advanced use
We have leaned how to use Ajax widget in [README.md](https://github.com/smallbearsoft/yii2-ajax). Now we begin to learn 
more useful usages of Ajax widget.

## Introduction
Because our Ajax widget is base on jQuery Ajax. So, you can refer to jQuery Ajax when you use this widget. In Ajax class 
we choose several params that ofen be used biuld in our widget like: `url`, `method`, `data`, `dataType`, `processData`, 
`contentType`, `success`, `error`, `beforeSend`, `complete`, `cache` and `timeout`. Other params in jQuery Ajax can be 
add through variable `$clientOptions`. For example:
```php
<?php 

use smallbearsoft\ajax\Ajax;

Ajax::begin([
	'clientOptions' => ['async' => false]
])?>

<?php Ajax::end();?>
```

## Ajax widget params
All memeber variables in Ajax class are config iteams of Ajax widget. Following is introduction of all memeber variables 
through which you can custom your Ajax widget.

### $options
This is a array. The HTML attributes for the widget container tag. See `\yii\helpers\Html::renderTagAttributes()` for 
details on how attributes are being rendered.

### $linkSelector
This is a string. The jQuery selector of the links that should trigger ajax requests.
If not set, all links with `data-ajax` attribute within the enclosed content of Ajax will trigger ajax requests.
     
### $formSelector
This is a string. The jQuery selector of the forms whose submissions should trigger ajax requests.
If not set, all forms with `data-ajax` attribute within the enclosed content of Ajax will trigger ajax requests.

### $url
This is a string. This is to set the jQuery Ajax url param.
If set in `begin()`, all link and form with `data-ajax` within the enclosed content of Ajax will use this url as the jQuery Ajax url's value.
If not set, a javascript method `ajaxHelper.getUrl(this)` will be setted as the value of the jQuery Ajax url.
For link, the `ajaxHelper.getUrl(this)` method will return the `href` attribute's value as jQuery Ajax url's value.
For form, the `ajaxHelper.getUrl(this)` method will return the `action` attribute's value as jQuery Ajax url's value.
If both `href` and `action` are not set, the `ajaxHelper.getUrl(this)` method will return null.
Besides, you can use your custom method to replace `ajaxHelper.getUrl(this)` method. You can define a method refer
to `ajaxHelper.getUrl(this)` in ajaxHelper.js. For example:
```php
<?

use smallbearsoft\ajax\Ajax;
use yii\web\JsExpression;

$this->registerJs("
    function myGetUrl(elem) {
        ...
    }
");

Ajax::begin([
    'url' => new JsExpression('myGetUrl(this)')
]);
...
Ajax::end();
```

### $method
This is a string. `GET` or `POST`. Refer to the jQuery Ajax method param.
If not set, a javascript method `ajaxHelper.getMethod(this)` will be setted as the value of the jQuery Ajax method.
For link, the `ajaxHelper.getMethod(this)` method will return the `ajax-method` attribute's value as jQuery Ajax 
method's value.
For form, the `ajaxHelper.getMethod(this)` method will return the `method` attribute's value as jQuery Ajax method's 
value.
If both `ajax-method` and `method` are not set, the `ajaxHelper.getMethod(this)` method will return "GET" for link, 
"POST" for from.
Besides, you can use your custom method to replace `ajaxHelper.getMethod(this)` method. You can define a method refer
to `ajaxHelper.getMethod(this)` in ajaxHelper.js.

Usage:

```php
<?php 

use smallbearsoft\ajax\Ajax;
use yii\helpers\Url;

Ajax::begin()?>
	<a href="<?= Url::to(['site/response']) ?>" data-ajax="1" ajax-method="post">This is an ajax link.</a>
<?php Ajax::end();?>
```

### $data
This can be a string, json object or FormData object. Refer to the jQuery Ajax data param.
Recommend you to use string like `name=Fangxin Jiang&age=22` as data's value, if you want to transfer some data.
If not set, a javascript method `ajaxHelper.getData(this)` will be setted as the value of the jQuery Ajax data.
For link, the `ajaxHelper.getData(this)` method will return the `ajax-data` attribute's value as jQuery Ajax data's 
value.
For form, the `ajaxHelper.getData(this)` method will return a FormData object as jQuery Ajax data's value.
If `ajax-data` is not set, the `ajaxHelper.getData(this)` method will return null.
Besides, you can use your custom method to replace `ajaxHelper.getData(this)` method. You can define a method refer to 
`ajaxHelper.getData(this)` in ajaxHelper.js.

Usage:

```php
<?php 

use smallbearsoft\ajax\Ajax;
use yii\helpers\Url;

Ajax::begin()?>
	<a href="<?= Url::to(['site/post']) ?>" data-ajax="1" ajax-method="post" ajax-data="name=Tom&age=22">This is an 
	ajax link.</a>
<?php Ajax::end();?>
```
 
### $dataType
This is a string. The type of data that you're expecting back from the server. Value can be `text`, `xml`, `json`,
`script`, `html` or `jsonp`. Refer to the jQuery Ajax dataType param.
If not set, a javascript method `ajaxHelper.getDataType(this)` will be setted as the value of the jQuery Ajax dataType.
For both link and form, the `ajaxHelper.getDataType(this)` method will return the `ajax-dataType` attribute's value
as jQuery Ajax dataType's value.
If `ajax-dataType` is not set, the `ajaxHelper.getDataType(this)` method will return null. And so, jQuery will try
to infer the back data based on the MIME type of the response.
Besides, you can use your custom method to replace `ajaxHelper.getDataType(this)` method. You can define a method refer
to `ajaxHelper.getDataType(this)` in ajaxHelper.js.

Usage:

Set `dataType` in `begin()` to make it global for links and forms enclosed content of Ajax.
```php
<?php 

use smallbearsoft\ajax\Ajax;

Ajax::begin(['dataType' => 'json'])?>
	...
<?php Ajax::end();?>
```
Or set `ajax-dataType` for link and form one by one.
```php
<?php 

use smallbearsoft\ajax\Ajax;
use yii\helpers\Url;

Ajax::begin()?>
	<a href="<?= Url::to(['site/response']) ?>" data-ajax="1" ajax-dataType="json">Get json data.</a>
	<a href="<?= Url::to(['site/string']) ?>" data-ajax="1" ajax-dataType="text">Get text data.</a>
<?php Ajax::end();?>
```

### $processData
This is a boolean. Whether process and transform object data to query string. Refer to the jQuery Ajax processData 
param.
If not set, a javascript method `ajaxHelper.getProcessData(this)` will be setted as the value of the jQuery Ajax 
processData.
For form, the `ajaxHelper.getProcessData(this)` method will return false as jQuery Ajax processData's value. That's
because we use FormData object to collect form's inputs by default, and set the FormData object as jQuery Ajax data's 
value.
We needn't process and transfer this data. So we should set false as jQuery Ajax processData's value.
Besides, you can use your custom method to replace `ajaxHelper.getProcessData(this)` method. You can define a method
refer to `ajaxHelper.getProcessData(this)` in ajaxHelper.js.

### $contentType
This is a string or boolean. When sending data to the server, use this content type. Refer to the jQuery Ajax contentType 
param.
If not set, a javascript method `ajaxHelper.getContentType(this)` will be setted as the value of the jQuery Ajax 
contentType.
For form, the `ajaxHelper.getContentType(this)` method will return false as jQuery Ajax contentType's value.
Besides, you can use your custom method to replace `ajaxHelper.getContentType(this)` method. You can define a method
refer to `ajaxHelper.getContentType(this)` in ajaxHelper.js.

### $success
This is a string This string is a javascript function. Refer to the jQuery Ajax success param.

### $error
This is a string This string is a javascript function. Refer to the jQuery Ajax error param.

### $beforeSend
This is a string This string is a javascript function. Refer to the jQuery Ajax beforeSend param.

### $complete
This is a string This string is a javascript function. Refer to the jQuery Ajax complete param.

### $cache
This is a Boolean Whether browser buffer requested pages. Refer to the jQuery Ajax cache param.

### $timeout
This is a Number Set a timeout (in milliseconds) for the request. Refer to the jQuery Ajax timeout param.

### $clientOptions
This is a array Additional options to be passed to the jQuery Ajax. Please refer to the
[jQuery Ajax](http://api.jquery.com/jQuery.ajax/) for available options.
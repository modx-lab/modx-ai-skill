# Custom TV types

For 2.x and 3.x. Files plus one plugin. Change: the folder `colortv`, the key `colorpicker`, the value pattern in input and output.

A TV type is a key, such as `colorpicker`, shared by these files in `core/components/colortv/tv/` (same layout in 2.x and 3.x):

- `input/colorpicker.class.php`, `input/tpl/colorpicker.tpl`: resource form
- `inputproperties/colorpicker.php`, `inputproperties/tpl/colorpicker.tpl`: TV settings
- `output/colorpicker.class.php`: frontend

The file name is the key: lowercase, not a built-in name. The class name is free, but the file must `return` it.

## Plugin

Bind it to `OnTVInputRenderList`, `OnTVOutputRenderList`, `OnTVInputPropertiesList`. Output settings use `OnTVOutputRenderPropertiesList` the same way; shared JS/CSS goes in `OnDocFormPrerender` via `$modx->controller->addJavascript($url)`.

```php
<?php
$dirs = array(
    'OnTVInputRenderList' => 'input/',
    'OnTVOutputRenderList' => 'output/',
    'OnTVInputPropertiesList' => 'inputproperties/', // keep the slash
);
$name = $modx->event->name;
if (isset($dirs[$name])) {
    $modx->event->output($modx->getOption('core_path') . 'components/colortv/tv/' . $dirs[$name]);
}
```

## Input

```php
<?php
class ColorPickerInputRender extends modTemplateVarInputRender
{
    public function getTemplate()
    {
        return $this->modx->getOption('core_path') . 'components/colortv/tv/input/tpl/colorpicker.tpl';
    }
}
return 'ColorPickerInputRender';
```

Smarty template. The text field stores the value (`#1a2b3c`), because a color input cannot be empty.

```html
<input type="color" id="tv{$tv->id}-pick" value="{$tv->get('value')|escape}">
<input type="text" id="tv{$tv->id}" name="tv{$tv->id}" value="{$tv->get('value')|escape}">
<script>
Ext.onReady(function () {
    var id = 'tv{$tv->id}';
    var blank = {if $params.allowBlank == 1 || $params.allowBlank == 'true'}true{else}false{/if};
{literal}
    var field = MODx.load({
        xtype: 'textfield', applyTo: id, itemId: id, width: 120,
        allowBlank: blank, regex: /^#[0-9a-f]{6}$/i, msgTarget: 'under',
        enableKeyEvents: true,
        listeners: {keydown: MODx.fireResourceFormChange, change: MODx.fireResourceFormChange}
    });
    Ext.getCmp('modx-panel-resource').getForm().add(field);
    document.getElementById(id + '-pick').addEventListener('input', function () {
        field.setValue(this.value);
        MODx.fireResourceFormChange(); // marks the form dirty
    });
{/literal}
});
</script>
```

## Required

`inputproperties/colorpicker.php` returns `$modx->controller->fetchTemplate(...)` with the full path of:

```html
<div id="tv-input-properties-form{$tv|default}"></div>
<script>
MODx.load({
    xtype: 'panel', layout: 'form', border: false,
    renderTo: 'tv-input-properties-form{$tv|default}',
    items: [{
        xtype: 'combo-boolean', fieldLabel: _('required'),
        name: 'inopt_allowBlank', hiddenName: 'inopt_allowBlank',
        value: {if $params.allowBlank === false || $params.allowBlank === 'false' || $params.allowBlank === 0 || $params.allowBlank === '0'}false{else}true{/if},
        listeners: {literal}{change: function () { Ext.getCmp('modx-panel-tv').markDirty(); } }{/literal}
    }]
});
</script>
```

The label reads "Allow Blank". The check runs only in the browser. To enforce it, validate `$_POST['tv5']` in [OnBeforeDocFormSave](../php/plugins.md).

## Output

```php
<?php
class ColorPickerOutputRender extends modTemplateVarOutputRender
{
    public function process($value, array $params = array())
    {
        return preg_match('/^#[0-9a-f]{6}\z/i', (string) $value) ? $value : 'transparent';
    }
}
return 'ColorPickerOutputRender';
```

Create a TV named `accent`, set **Input Type** and **Output Type** to `colorpicker`, assign a template. Use `<h2 style="color: [[*accent]]">`.

## Mistakes

- No plugin: the resource form shows a plain text field, even if the type is listed.
- Returning `''` from an output render: MODX may fall back to the raw value. Return a safe non-empty string.
- `$value` unescaped in Smarty or HTML.
- A field not added to the resource form skips validation.

## Simpler options

A fixed palette: `listbox` [TV](resources-tv.md). A format check only: text TV with `regex`. Repeating rows: [MIGX](resources-tv.md). Labels, defaults, hiding: [Form Customization](../manager/form-customization.md).

Verify: pick a color, save, reload the resource, check the stored value and page source.

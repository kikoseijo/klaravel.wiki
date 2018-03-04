# Vue components

Based on [element.io](http://element.eleme.io/)

### Media Upload component

If you have required spatie/laravel-media then you can use the following trait in your controller:

Add `Ksoft\Klaravel\Traits\CanUploadMedia` to your controller.

create routes similar to:

```php
Route::post('MODEL_PATH/{id}/media-upload', 'MODELController@upload')->name('MODEL_PATH.media.upload');
Route::get('MODEL_PATH/{id}/remove-media/{media?}', 'MODELController@remove')->name('MODEL_PATH.media.remove');
```



`props: ['fotos', 'recordId', 'baseUrl', 'isMultiple'],`

Component reference: [upload-component](http://element.eleme.io/#/en-US/component/upload#upload)

```php
    <file-upload-component
        :fotos="[]"
        :is-multiple="true"
        base-url="{{route($model_name.'.media.upload', $record->id)}}"
        record-id="{{$record->id}}">
    </file-upload-component>
```

```js
created() {
    //do something after creating vue instance
    this.uploadUrl = this.baseUrl + '?_token=' + Larapp.csrfToken;
    this.fileList = this.photos;
  },
```

### Select component

`props: [
    'value',
    'name',
    'options',
    'placeholder',
    'multiple',
    'clearable',
    'collapseTags'
  ],
`

Component reference: [select-component](http://element.eleme.io/#/en-US/component/select#select)

```php
  // multiple
    <select-component
      value="{{ request()->has('features') ? request('features') : '[]'}}"
      name="features"
      :multiple="true"
      :clearable="true"
      :options="{{json_encode($features)}}" // format: [label:'Label',value:'item_value']
      placeholder="Select features">
    </select-component>
```
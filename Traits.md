## Traits can save your TIME

- [Controller](#controller-traits)
- [Model](#model-traits)
- [Repositories](#repositories-traits)
- [Responses](#responses-traits)


### Controller traits

This are traits you can add to your controllers (KRUD based) to provide extra functionality. 

#### CanChangeStatuses [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Controllers/CanChangeStatuses.php)

```php
/**
 * Trait CanChangeStatuses.
 * ----------------
 * CONTROLLER
 * ----------------
 * protected $changeableStatus = [
 *           'active' => 'bool', // for booleans you can send true, on, 1
 *           'status' => ['A','B','C'] // for enums, must exist in array.
 *       ];
 * ----------------
 * Routes
 * ----------------
 * Route::get('MODEL/change-status/{id}/{key}/{status}/', 'YOUR__Controller@changeStatus')->name('MODEL.status_change');
 * ----------------
 * BLADE
 * ----------------
 * <a href="{{route($model_name.'.status_change',[$item->id,'active', $item->active ? '0' : '1'])}}">
 *  <i class="fas fa-circle text-{{ $item->active ? 'success' : 'danger' }}"></i>
 * </a>
 */
```

#### CanUploadMedia [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Controllers/CanUploadMedia.php)

```php
/**
 * Trait CanUploadMedia.
 * ----------------
 * Routes
 * ----------------
 * Route::post('MODEL_PATH/{id}/media-upload', 'MODELController@upload')->name('MODEL_PATH.media.upload');
 * Route::get('MODEL_PATH/{id}/remove-media/{media?}', 'MODELController@remove')->name('MODEL_PATH.media.remove');
 * ----------------
 * VUE
 * ----------------
 * <file-upload-component
 *    :fotos="[]"
 *        :is-multiple="true"
 *        base-url="{{route($model_name.'.media.upload', $record->id)}}"
 *        record-id="{{$record->id}}">
 *    </file-upload-component>
 * props: ['fotos', 'recordId', 'baseUrl', 'isMultiple'],
 */
```

#### CallsInteractions [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Controllers/CallsInteractions.php)
#### KrudControllerTrait [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Controllers/KrudControllerTrait.php)

### Model traits

#### ActiveScope [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Models/ActiveScope.php)
#### HasLogs [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Models/HasLogs.php)

### Repositories traits

#### QueryFiltersTrait [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Repositories/QueryFiltersTrait.php)

### Responses traits

#### JsonTrait [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Responses/JsonTrait.php)
#### LumenResponsesTrait [view source](https://github.com/kikoseijo/klaravel/blob/master/src/Traits/Responses/LumenResponsesTrait.php)
### Extra Cool features


- [Google Maps](#google-maps)



#### Google Maps

```html
<section class="my-map-wrapper container-fluid">
  <div id="google_map"></div>
</section>
```

```blade
@push('scripts')
    @include('klaravel::ui.map.script', [
        'elementID' => 'google_map',
        'key' => config('ksoft.maps.google_maps_key'),
        'zoom' => config('ksoft.maps.maps_zoom'),
        'lat' => config('ksoft.maps.latitude'),
        'lng' => config('ksoft.maps.longitude'),
        'marker' => config('ksoft.maps.maps_marker_image'),
        'title' => config('ksoft.contact.name'),
        'styles' => json_encode(config('ksoft.app.map_style'))
    ])
@endpush
```
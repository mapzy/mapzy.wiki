# Height and width

## Changing height and width (simple way)

Depending on where on your website you install your map, you might want to change its displayed size so it better fits in to your website. As you might remember, the default embed code looks like this (only with a different URL pointing to your map):

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy" allow="geolocation"
  title="Map by mapzy.io" loading="lazy" referrerpolicy="no-referrer"
  height="600px" width="100%">
</iframe> 
```

Unsurprisingly, you can change the height and width by changing the value for the `height` and `width` attributes of the iframe. You can choose to enter fixed pixel values (e.g., `height=600px`) or variable percentage values (e.g., `width="100%"`).

## Changing the height and width (advanced way)

If you're familiar with HTML and CSS, you probably know that you can also use more advanced CSS techniques to control how your map will be rendered. For example, you might want to display the map in different heights and widths depending on if the visitor is on a mobile or desktop device.

First, remove the height and width attributes and assign a class name to the iframe like so:

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy" allow="geolocation"
  title="Map by mapzy.io" loading="lazy" referrerpolicy="no-referrer"
  class="mapzy-map">
</iframe> 
```

Second, add CSS code that handles the different screen widths. Like this, for example

```css
// separate CSS file or inline CSS in your HTML with <style> tags

.mapzy-map {
  height: 300px;
  width: 100%;
}

@media (min-width: 768px) {
  .mapzy-map {
    height: 600px;
    width: 100%;
    max-width: 800px;
  }
}
```

This means that your map has a height of `300px` and a width of `100%` when the screen width of the browser is less than `768px`. This is most likely to be the case if somebody is on a mobile device. For wider screens, the map will have a height of `600px` and a maximum width of `800px`.

# Disable accidental zoom

Per default, your visitors can zoom into the map with scrolling. On desktop, this is usually done with a mouse or touchpad, and on a mobile device by dragging with one finger.

There are cases where this behavior is not ideal. For example, if your map takes the complete width and height of a screen, a user might get stuck because when they try to scroll away, it will just keep zooming in and out of the map. Super annoying! This is what we call accidental zoom.

To disable accidental zoom, simply append the URL parameter `no_accidental_zoom=true` to your map URL in the iframe. This will look like this (your map will have a different URL at the end):

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy?no_accidental_zoom=true"
  allow="geolocation" title="Map by mapzy.io" loading="lazy"
  referrerpolicy="no-referrer" height="600px" width="100%">
</iframe> 
```

Once enabled, your visitors will be able to zoom the map by either pressing cmd/control and zooming on desktop, or by using two fingers on mobile devices such as smartphones and tablets.

# Set language
You can set a specific language for the map. The language setting shows the names of the days in the opening times and the interface of the search field in the defined language. To set a language, append the `language=de` parameter to your embedded map URL with the desired language.

For example:

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy?language=de
  allow="geolocation" title="Map by Mapzy" loading="lazy"
  referrerpolicy="no-referrer" height="600px" width="100%">
</iframe> 
```

Currently supported languages are English (`en`), German (`de`) and French (`fr`). If you don't set this parameter, Mapzy will detect the user's browser's language, and if it's one of the supported languages, display the interface in that language. Unsupported languages fall back to English.

# Advanced styling

If you're somewhat familar with HTML and CSS, you can customize the look of your embedded map quite easily. Remember that the iframe is just a HTML element, and can therefore also be styled as one. The basic idea is that you assign a class name to the iframe, and then reference that class name in your CSS code to apply different styles.

Here, we assign the class name `mapzy-map` to the iframe.

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy" allow="geolocation"
  title="Map by mapzy.io" loading="lazy" referrerpolicy="no-referrer"
  class="mapzy-map">
</iframe> 
```

It can then be referenced in the CSS code like this:

```css
// separate CSS file or inline CSS in your HTML with <style> tags

.mapzy-map {
  // add any styling you want
}
```

What follows are some styling ideas, but you can do much more.

## Rounded corners
Rounded corners are cool. That's just a fact. To round the corners of your map, use this CSS:

```css
.mapzy-map {
  border-radius: 15px;
}
```

## Shadow
What if your map had a smooth shadow? Try this:

```css
.mapzy-map {
  filter: drop-shadow(0 2px 2px rgba(0, 0, 0, 0.1));
}
```

## Border
Why not give your map a nice border? Maybe a nice green one:
```css
.mapzy-map {
  border-style: solid;
  border-width: 3px;
  border-color: rgb(52, 211, 153);
}
```
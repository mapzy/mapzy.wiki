# Adding a location

We're trying to implement the WYSIWYG ("What You See Is What You Get") approach as often as possible. Therefore, when you sign in to your dashboard, you see your map just like your visitors will see it. To add a location, just click on the "Add Location" button at the bottom of the screen and fill out the information. Here's a video showing the process:


<video width="100%" controls>
  <source src="/videos/mapzy_add_location.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>

## Adjusting the marker

After entering an address, the marker should show up on the correct location on the map. Sometimes it might be a couple of meters off. To remedy that, just click on "Need to adjust the marker?" and drag it to the correct location. Note that this doesn't change the street address that's displayed for this location.

# Editing or deleting a location

## Editing a location

To edit a location, log in to your dashboard and click on one of the existing locations markers. This will open up the location panel on the left. Just click on the "Edit" button on the botttom right. This brings you right back to the form you already know from adding locations. Make your changes, and click on "Save". Voilà!

## Deleting a location

To delete a location, log in to your dashboard and click on one of the existing location markers. This will open up the location panel on the left. Click on "Delete", and confirm the pop-up with "OK" to delete the location from your map.

# Installing your map

Once you have added some locations to your map and are ready to add it to your website, click on "Install map" in the top menu. This will display a so-called iframe embed code. It will look something like this, only with a different URL that references your map:

```html
<iframe src="https://app.mapzy.io/maps/m5PHzy" allow="geolocation"
  title="Map by mapzy.io" loading="lazy" referrerpolicy="no-referrer"
  height="600px" width="100%">
</iframe> 
```

This is just a simple piece of HTML code. You can copy and paste into any website that allows displaying HTML code and your map will show up.

There are few ways to customize this HTML snippet that will change how your map will be displayed or behave. You can learn more about them in our [dedicated section](https://github.com/mapzy/mapzy/wiki/Embedding-options#height-and-width).

You can learn more about how iframes work from the excellent [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe).
_Last updated: 3/17/2016_

This page will guide you through the process of how to enable an existing blueprint to be compatible with Autotune's live preview feature.

>Prerequisite: Working knowledge of how to create blueprints.

### How it works
This is essentially a duplicate of the blueprint, but leverages additional pym listeners and callback functions to push data back and forth between the project instance and the project input data coming from Autotune.

### 1. Javascript refactor
The content of the preview needs to be updatable via javascript. It's better if most of the blueprint is written in front-end javascript, but not entirely necessary. It's good to keep the live preview aspect in mind when creating new blueprints in order to minimize repetition between code for the preview and code for the final version.

### 2. Add `preview.html.erb`
You'll need to add `preview.html.erb` (e.g. [`/source/preview.html.erb`](https://github.com/voxmedia/autotune-wtfengine/blob/master/source/preview.html.erb))

I'd add that you just need to add the pymChild.onmessage stuff to your preview.html either in a script tag or in a separate js file that is loaded only by preview.html

This file should be a near duplicate of `index.html.erb`, but should include the additional javascript needed for live preview or reference a javascript file that contains this additional code.

The additional aforementioned javascript needs to include a way for the updated data to be passed to the preview. For example:

```
pymChild.onMessage('updateData', function(data) {
  data = JSON.parse(data);
  window.functionName.reload(data);
})
```

### 3. Update `autotune-config.json`
Two key value pairs need to be added to the blueprint's [`autotune-config.json`](https://github.com/voxmedia/autotune-wtfengine/blob/master/autotune-config.json#L5-L6) file in order for Autotune to recognize it as a live previewable blueprint.

```
"preview_type": "live",
"sample_data": "data/autotune.json"
```

The data included in your dummy `autotune.json` file will provide the initial sample data Autotune sends to the project preview when a new project of this blueprint type is created.
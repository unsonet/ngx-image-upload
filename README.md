# Image Upload Module

Original package: @aberezkin/@angular2-image-upload@1.0.0-rc.1

This angular library provides a light-weight component that handles file-drop, image previewing and image uploading.

### [Demo & Readme](https://aberezkin.github.io/ng2-image-upload/)

### Install

````
npm install @unsonet/ngx-image-upload --save
````

or

````
yarn add @unsonet/ngx-image-upload
````

### Usage

In your `app.module.ts` import it using `@NgModule` decorator.
  
````typescript
import { ImageUploadModule } from "@unsonet/ngx-image-upload";

@NgModule({
    imports: [
        ...,
        ImageUploadModule.forRoot(),
        ...
    ]
})
````

Now you have `image-upload` declaration and you can use it in your html code.

`<image-upload></image-upload>`

You can use bindings to configure this element for your needs.

See the demo for more detailed instructions.

Here's a descriptor file for sample template.

```
<?xml version="1.0"?>
<template>
  <name>Sample Template</name>
  <width>1920</width>
  <height>1080</height>
  <author>Testing Author</author>
  <field>
    <name>Graphics</name>
    <type>Graphics</type>
    <style>border:solid 2px #ccc;</style>
    <left>0.025</left>
    <top>0.026</top>
    <width>0.567</width>
    <height>0.77</height>
  </field>
  <field>
    <name>Ticker</name>
    <type>Ticker</type>
    <style>border:solid 2px #ccc;</style>
    <left>0.025</left>
    <top>0.796</top>
    <width>0.567</width>
    <height>0.204</height>
  </field>
</template>
```

## Format

### name
Name of the template. Text.
### width
Width of the template in pixels. Integer.
### height
Height of the template in pixels. Integer.
### author
Author of the template.  Text.
### hidden
If `true` hides the template from appearing in lists.  Boolean.  Defaults to false.
### field
Information about a field in the template.  Multiple fields can exists, but they are not contained within a `<fields>` node.
#### name
Name of the field.  The canned field names are Graphics, Ticker, Text and Time.  By using these names, templates can easily be swapped on any given screen.  [[[ PENDING: You may use your own names to create additional fields (for example, if you wanted two independent Graphics areas in your template).]]] Text.
#### type
Type or kind of content to display for this field.  Possible values at this time are Graphics, Ticker, Text, and Dynamic.  [[[ PENDING: If you are adding a new field and you want it to include both Graphics and RSS or Weather, then you would specify `Graphics, Text` for the type.]]] Text.
#### style
Style to be applied to the field's content when rendered within the template.  All `!important` specifiers are stripped out. Text (CSS).
#### left, top, width, height
Positioning for the field with the top left being 0, 0 and the bottom, right being 1, 1.  Decimal/Float.

A template may be imported by specifying a package (a zip file containing one image for the background, and an xml descriptor file) or by specifying an image file and a descriptor file.
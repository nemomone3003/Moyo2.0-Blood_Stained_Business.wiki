We're sharing the same mod extension for all our purposes. So I'll be listing all of our fields here and explaining what they do. Also I'll be dropping an example XML to help you understand.

<details>

<summary># Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section. 

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

</details>

# FishDefs
* This field is meant to be used on buildings with the **ThingClass_FishTank** thingClass.
* This field is a list of **Moyo2.FishDef** items.

```xml
<modExtensions>
  <li Class="Moyo2.Moyo2_modExtension">
    <FishDefs>
      <li>Fish1_defName</li>
      <li>Fish2_defName</li>
    </FishDefs>
  </li>
</modExtensions>
```
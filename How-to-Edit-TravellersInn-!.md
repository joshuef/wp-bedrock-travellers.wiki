#Editing content:

##Small text areas / widgets.


*Each of these widgets you can create for all languages, or a specific language, via a dropdown at the bottom of the widget. For many languages, you can just click on the widget you want to add and select which area to add it to. realistically, only add widgets of the same type as that already exist otherwise the layout will break.*


goto: `Appearance > Widgets`. (in the left admin area bar).

### Primary Widget Area (aka: under book now)

Here there's Primary > Text. Which needs to be in a similar HTML format as what's there now:

```
<p>lalala asfijasdsd saiodj oaw pafefsfoi iojgrg</p>

<h4>Other ways to book</h4>
<ul>
    <li><a href="tel:123123113"><span class="booking-bar__link-title"><span class="intro">Tel</span>:</span>12312313</a></li>
    <li><a href="tel:123123113"><span class="booking-bar__link-title"><span class="intro">Tel:</span></span>12312313</a></li>
    <li><a href="tel:123123113"><span class="booking-bar__link-title"><span class="intro">Tel:</span></span>12312313</a></li>
</ul>
```


The list of phone numbers should be constructed like that, with `Tel`, inside of a `<span class="intro">`.


### Site Subtitle
This is the text that appears in the main header, 'Private rooms in Krakow, Poland' in english. We should have this in each language 

### Others

'look at these rooms', 'koreans' and 'vines' are all those small bits of text that go under our images.



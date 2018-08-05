# LinkHelper

## gameShow

Use `LinkHelper.gameShow(game)` to generate a URL to a game detail page. Pass an instance of `App\Game` as shown.

The below example assuming you're looping through a collection of `App\Game` instances. E.g. `{{ for item in games }}`.

```
<a href="{{ LinkHelper.gameShow(item.game) }}">{{ item.game.title }}</a>
```

# DateHelper

## isNew

Use `DateHelper.isNew(date)` to check if a date is within the last 7 days. Returns true/false.

```
{{ if DateHelper.isNew(item.release_date) }}
```

# ImageHelper

## packshotHtml

Use `ImageHelper.packshotHtml(game, page)` to generate HTML for displaying packshot images.

If a standard packshot exists, that will take precedence over the square packshot.

The `page` parameter is a string that can be one of the following values:

* **game-show**: Used on game detail pages. Displays the packshot with a height of 125px. If the packshot does not exist, an empty grey cell is shown instead.
* **release-calendar**: Used on release calendar pages. Displays the packshot with a height of 75px. Does not show an empty grey cell if the image is not found.

```
{{ ImageHelper.packshotHtml(game, 'game-show') }}
```

# SerialHelper

## unserialize

Currently this has a very specific use case. It is used in Admin screens for quickly converting a serialised array 
into an array that Twig can loop through.

```
{% set ModFields = SerialHelper.unserialize(item.modified_fields) %}
{% if ModFields %}
<ul>
{% for field in ModFields %}
<li>{{ field }}</li>
{% endfor %}
</ul>
{% endif %}
```
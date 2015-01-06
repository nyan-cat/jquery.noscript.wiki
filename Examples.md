### Toggle
**jQuery**
```html
<script>
    $(document).ready(function()
    {
        $("#kitty-toggle").on("click", function(e)
        {
            $("#kitty").toggle();
            e.preventDefault();
        });
    });
</script>
<a id="kitty-toggle" href="#">Toggle that div</a>
<div id="kitty">Hello kitty</div>
```

**jQuery.noscript**
```html
<a href="#" data-toggle="#kitty">Toggle that div</a>
<div id="kitty">Hello kitty</div>
```

***

### Slide toggle + duration
**jQuery**
```html
<script>
    $(document).ready(function()
    {
        $("#kitty-toggle").on("click", function(e)
        {
            $("#kitty").slideToggle("fast");
            e.preventDefault();
        });
    });
</script>
<a id="kitty-toggle" href="#">Toggle that div</a>
<div id="kitty">Hello kitty</div>
```

**jQuery.noscript**
```html
<a href="#" data-slideToggle="#kitty" data-duration="fast">Toggle that div</a>
<div id="kitty">Hello kitty</div>
```

***

### AJAX load
**jQuery**
```html
<script>
    $(document).ready(function()
    {
        $("#kitty-load").on("click", function(e)
        {
            $("#kitty").load("/kitty.html");
            e.preventDefault();
        });
    });
</script>
<a id="kitty-load" href="#">Load kitty</a>
<div id="kitty"></div>
```

**jQuery.noscript**
```html
<a href="#" data-load="#kitty" data-url="/kitty.html">Load kitty</a>
<div id="kitty"></div>
```
### jQuery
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

### jQuery.noscript
    <a href="#" data-toggle="#kitty">Toggle that div</a>
    <div id="kitty">Hello kitty</div>
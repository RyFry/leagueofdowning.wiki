##Adding a new page

In order to add a new webpage to the website, you first have to specify a view type. Navigate to the `app` directory and open up the `urls.py` file, and under patterns add a new pattern for the type of webpage you are trying to add. For example `url(r'^about', views.about, name='about')`, would make an about page with the url `leagueofdowning.me/about`, where you can replace the word `about` with whatever page you want to create.

Then you open up the `views.py` file (in the same directory), and this is where you add your HTML file to be displayed upon a certain request. For example:
```
def about(request):
    template = loader.get_template('app/about.html')
    context = RequestContext(request, {})
    return HttpResponse(template.render(context))
```
is how you would add a page for `about.html`. The name of the function *must* match what comes after the `.` in the second parameter to `url()` in the `urls.py` file, otherwise the python script will raise an exception.

###Django HTML Formatting
In order to make adding information about a champion, player, or item easier, we created three HTML documents that can be used for any champion, player, or item (called `champion.html`, `player.html`, and `item.html`, respectively). These three HTML files can be found in the `app/templates/app` directory (not to be confused with `players.html`, `champions.html`, and `items.html`). Using Django with these three files, we can specify in Python what we want the content of the webpage to be. For example, in `champion.html`, there is a section that looks like
```
<h1>
   {{ champion_name }}
</h1>
```
We can replace the content in the `h1` tag by doing something like 

`context = RequestContext(request, {"champion_name" : "Dr. Mundo"})`

in the associated function in `views.py`. This will replace the content in the `h1` tag with `Dr. Mundo` dynamically, allowing us to make a webpage for each champion without making separate HTML files. You can edit the `urls.py` file as above to create a specific webpage for the given champion, player, or item.

##Bootstrap and AngularJS
We used Bootstrap on the static webpages to make them look nice and clean on desktop and mobile. At the moment we are using the `bootstrap.min.css` template which is available online to format our pages. We will customize it further as the project goes on. The table pages listing all the static pages (such as [leagueofdownining.me/champions](leagueofdowning.me/champions))were made using [AngularJS](https://github.com/RyFry/leagueofdowning/wiki/Interactive-Tables-Using-AngularJS).

## Setting paths
If for any reason you get a pathing error about not being able to find your files, you want to edit the settings.py file which is located in the main github folder under the leagueofdowning folder. 
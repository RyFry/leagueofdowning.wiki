##Adding a new page

In order to add a new html page to the website, you first have to specify a view type. Navigate to the app folder and open up the urls.py file, and under patterns add a new pattern for the type of webpage you are trying to add. For example `url(r'^about', views.about, name='about'),` would make an about page, where you can replace the word "about" with whatever type of page you want to create.

Then you open up the views.py file, and this is where you add your html file to be displayed upon a certain request. For example:
```
def about(request):
    template = loader.get_template('app/about.html')
    context = RequestContext(request, {})
    return HttpResponse(template.render(context))
```
is how you would add a block for about.html. You change it to whatever you named your request in the urls file before and now your new webpage would appear at whatever you specified as the name, in this case leagueofdowning.me/about/

##Bootstrap and AngularJS
We used bootstrap on the static webpages to make them look uniform and make adding the information into the template for champions, items, and players easier. At the moment we are using the bootstrap-min-css template which is available online to format our pages. We will customize it further as the project goes on. The splash and about pages at the moment are just normal static webpages. The table pages listing all the static pages were made using [AngularJS](https://github.com/RyFry/leagueofdowning/wiki/Interactive-Tables-Using-AngularJS).

## Setting paths
If for any reason you get a pathing error about not being able to find your files, you want to edit the settings.py file which is located in the main github folder under the leagueofdowning folder. 
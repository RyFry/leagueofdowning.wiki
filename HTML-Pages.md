##Adding a new page

In order to add a new html page to the website, you first have to specify a view type. Navigate to the app folder and open up the urls.py file, and under patterns add a new pattern for the type of webpage you are trying to add. For example `url(r'^about', views.about, name='about'),` would make an about page, where you can replace the word about with whatever type of page you wanna create.

Then you open up the views.py file, and this is where you add your html file to be displayed upon a certain request. For example:
`def about(request):
    template = loader.get_template('app/about.html')
    context = RequestContext(request, {})
    return HttpResponse(template.render(context))`
is how you would add a block for about.html. You change it to whatever you named your request in the urls file before and now your new webpage would appear at whatever you specified as the name, in this case leagueofdowning.me/about/


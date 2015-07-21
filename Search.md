##Backend

In order to implement search on our website, we went with django-haystack. Django Haystack is available by downloading the `django-haystack` package with pip3. Once you have the package, you can then decide which backend to download. We decided to download `elasticsearch` and are using that. We used the simple backend version in order to test certain features before we could get `elasticsearch` to work. 

##Configurations

The first thing we needed to do to get this going after downloading the right packages was to go into the `app/settings.py` file (where `app` is replaced with the name of the app) and add a `HAYSTACK_CONNECTIONS` field that looks like this, but with the correct search backend substituted:
```
HAYSTACK_CONNECTIONS = {
    'default': {
        'ENGINE': 'haystack.backends.elasticsearch_backend.ElasticsearchSearchEngine',
        'URL': 'http://127.0.0.1:9200/',
        'INDEX_NAME': 'haystack'        
    },
}
```
You can see the other search backends [here](http://django-haystack.readthedocs.org/en/latest/tutorial.html#configuration).

It is important to use `http://127.0.0.1:9200` as the `URL` rather than your web address, otherwise outsiders will be able to hook up to your search engine.

We also needed to add `'haystack'` to the `INSTALLED_APPS` as well. We also had to make sure our database was properly setup in your settings file also, as this is important later for indexing the searches.

##Search indexes file

The next step is to actually get all the information from the site ready to be indexed. In the `app` folder made a new file called `search_indexes.py` which is where we have all our models that we want to be searchable. We will base the information here exactly off of the `models.py` file in our project. In here we made a class called ChampionIndex for our Champion model. It looks like this:
```
class ChampionIndex (indexes.SearchIndex, indexes.Indexable) :
    text = indexes.CharField(document=True, use_template=True)
    champion_id = indexes.IntegerField(model_attr='champion_id')
    #etc...
```
The index classes for the models must to have a field with `document=True` and `use_template=True` (and **only** one), as this is required by haystack. The name can be anything, but the convention is to name it `text`. Also, it must be called the same thing in all of the indexes. Then underneath of that field we put all the fields from our model that we wanted to index. The `model_attr` part is referencing the name of the corresponding attribute in the model. This is how haystack references those information fields. Then we just make sure each class index has these methods at the bottom:
```
    def get_model (self) :
        return Champion

    def index_queryset (self, using=None) :
        """
        Used when the entire index for model is updated
        """
        return self.get_model().objects
```
The `index_queryset` method is not necessary, but it may be useful in some cases (the one above does nothing different than the default).

We then repeated this for all our models in this file.

##Template files
Next we wanted to make template files for haystack. In the templates folder in our app, we made a folder called `search`. Then in that folder, we made another folder named `indexes`, and in that folder we made another folder the same name as our app. In here we made text files for each of our models, in our case an example would be `champion_note.txt` for our `Champion` model. In this file we listed all of the attributes to be used for searching on each model. They need to be listed like this: `{{ champion.champion_id }}` of course being different depending on the model. Once we had all three of these templates we were be almost good to go.

##Building the index
Before we could build our search index, we had to add extra information for our database into our `models.py` file. This could have been avoided if we had used the Django ORM rather than SQLAlchemy, because every source we could find had no knowledge of how to integrate SQLAlchemy with Haystack. The change we made was to add a subclass to each model in `models.py` as well as defining the actually column name for each attribute in the model. If we had not defined the name of the column in the database, Django would have tried to access a column as `app_champion.champion_id` on the actual table `Champion.id` column. Once we did this we were able to run`sudo python3 manage.py rebuild_index`, which takes information from the database and puts it into an "index" that haystack can use to search for information in the database.

##Configuring views.py
To set up a view for actually going to a search page, we first had to modify `leagueofdowning/urls.py` (where `leagueofdowning` is the name of the website, **not** the app) by adding `url(r'^search/', include('haystack.urls'))` to the `urlpatterns` field. After that we went into `app/url.py` and added `url(r'^search/$', views.search_results, name='search')` which allows us to going to a webpage called `http://leagueofdowning.link/search/` and have that view call a `search_result` function which is quite complex.

##search_results and the Search Webpage
Our search webpage uses `GET` to retrieve search queries from the user. When the page is loaded, `search_results` uses `request.GET.get('q', default='')` to retrieve the search query from the webpage. After that, we send it into a quite long `search` function located in `app/search.py`. The entirety of the search functionality is in `app/search.py`. For searching, we used the haystack `SearchQuerySet` class, documented [here](http://django-haystack.readthedocs.org/en/latest/searchqueryset_api.html).

`search` searches for the raw query in each row in each of the 3 main tables, `Item`, `Player`, `Champion`. For example, if the user typed "I want an apple", search will look for the words "I", "want", "an", "apple" in each row of each table. After that it searches for each part of the query, split on spaces, in each row. For the previous example, it would search of the word "I" in each row, then "want", then "an", then "apple" in each row. This allows our search to find exact matches, as well as partial matches.

`search` returns two dictionaries, `and_data` and `or_data`, where the former contains the results from searching for the exact query, and the latter is the result from searching for the individual words in the original query.

`and_data` is formatted as a dictionary with 3 keys, `'Player'`, `'Champion'`, and `'Item'`. This is because each of the three types of data are displayed differently in the search results, so giving the Django template a way to differentiate between them allows us to render different HTML code based on what type of result we are dealing with. Each of these contains an array of results from the table matching the key. So, `and_data` looks something like:
```
{
   'Player' : [{}, {}, {}, ...],
   'Champion' : [{}, {}, {}, ...],
   'Item' : [{}, {}, {}, ...],
}
```
where each dictionary in each array share the same keys that are relevant to the type of data we want to show.

`or_data` has a slightly different format. Since we did multiple queries, the keys in `or_data` are the substrings that we split our query into:
```
{
   'I' : {
      'Player' : [{}, {}, {}, ...],
      'Champion' : [{}, {}, {}, ...],
      'Item' : [{}, {}, {}, ...],
   },
   'want' : {
      'Player' : [{}, {}, {}, ...],
      'Champion' : [{}, {}, {}, ...],
      'Item' : [{}, {}, {}, ...],
   }, 
   ...
}
```
This lets us display which word we searched for in each query and then display the relevent information.

##Displaying the data using Django tags
In our `searchpage.html`, we use Django tags to access the data we were sent in `and_data` and `or_data`. We used `{% for type, data in and_data.items %}` to access each of the type of data we are viewing and the list of values of that type, for example. To change how we show the data, we wrap whatever formatting html we want in an `{% if type == "Champion" %} <HTML for "Champion" goes here> {% elif type == "Player" %} ... {% endif %}` to show the data in different formats.

To highlight the keywords in the search terms, we have to wrap what we want highlighted in `{% highlight <thing to highlight> with <terms in the thing to highlight> html_tag "b" %}` as opposed to the standard `{{ <thing to show> }}`. We use `html_tag "b"` because the default highlighter in haystack will simply insert a `<span class="highlighted"></span>` tag around the terms that match the query, but we just wanted the terms bolded.

For really long fields, we used `{% highlight <thing to highlight> with <terms in the thing to highlight> html_tag "b" max_length 500 %}` so that no more than 500 characters would appear in the results. We only used this on `Champion.lore` and `Player.bio`, because those were the only terribly long fields.

One **very** important thing that is not covered all that well in the haystack API (it's not even mentioned in the [template tags](http://django-haystack.readthedocs.org/en/latest/templatetags.html) page, the [page on highlighting](http://django-haystack.readthedocs.org/en/latest/highlighting.html?highlight=highlight), or in the [Getting Started](http://django-haystack.readthedocs.org/en/latest/tutorial.html) page), is that if you want to use the `{% highlight %}` tag, you must put `{% load highlight %}` somewhere near the top of the file, before you make any reference to the `{% highlight %}` tag, otherwise Django will not know what to do and throw an error.

##Why the `{% highlight %}` tag?
There is (supposedly) another way to do highlighting with haystack. After completing a search query with the `SearchQuerySet`, it is supposed to be possible to get highlighted text by calling `.highlight()` on the search result; however, after doing some searching we concluded that this functionality is not possible with the simple search backend or the Whoosh backend, and (in our experience) does not work as intended with the ElasticSearch either. 

Also, it is supposed to be possible to do something like:
```
from haystack.utils import Highlighter

highlighter = Highlighter(my_query)
highlighter.highlight(my_text)
```
We tried this as well, to no avail. After some more searching, this feature apparently does not work with the simple backend or Whoosh, either. 

As such, we personally recommend using the `{% highlight %}` tag whenever possible, since that worked nearly flawlessly.
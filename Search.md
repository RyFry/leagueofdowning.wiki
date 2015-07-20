##Backend

In order to implement search on our website, we went with django-haystack. Django Haystack is available by downloading the `django-haystack` package with pip3. Once you have the package, you can then decide which backend to download. We decided to download `elasticsearch` and are using that. We used the simple backend version in order to test certain features before we could get `elasticsearch` to work. 

##Configurations

The first thing you need to do to get this going after downloading the right packages is to go into the `settings.py` file and add a HAYSTACK_CONNECTIONS field that looks like this in our case for `elasticsearch`:
```
HAYSTACK_CONNECTIONS = {
    'default': {
        'ENGINE': 'haystack.backends.elasticsearch_backend.ElasticsearchSearchEngine',
        'URL': 'http://127.0.0.1:9200/',
        'INDEX_NAME': 'haystack'        
    },
}
```
Then under the INSTALLED_APPS you need to add haystack there as well. Now you have the settings configured to work with haystack. Also make sure your database is properly setup in your settings file also, as this will be important later for indexing your searches.

##Search indexes file

The next step is to actually get all your information from your site ready to be indexed. In your app folder you will want to make a new file called `search_indexes.py` which is where you will have all your models that you want to be searchable. You will base the information here exactly off of the models.py file you have. In here you will make a class called ChampionIndex in our case for our Champion model. It will look like this:
```
class ChampionIndex (indexes.SearchIndex, indexes.Indexable) :
    text = indexes.CharField(document=True, use_template=True)
    champion_id = indexes.IntegerField(model_attr='champion_id')
    #etc...
```
The index classes for your model need to have a text field, as this is required by haystack. It can be called whatever you want, but it needs to have those two attributes be true, and be called the same thing in all your indexes. Then underneath you put all the fields of your model to index. The `model_attr` part is referencing the name you called it in your models file. This is how it references those information fields. Then just make sure each class index has these functions at the bottom:
```
    def get_model (self) :
        return Champion

    def index_queryset (self, using=None) :
        """
        Used when the entire index for model is updated
        """
        return self.get_model().objects
```

And then repeat this for all your models in this file.

##Template files
Next you want to make template files for haystack. In your templates folder in your app, make a folder called search. Then in that folder, make another folder named indexes, and in that folder make another folder the same name as your app. In here you want to make text files for each of your models, in our case an example would be `champion_note.txt` for our champion model. In this file you want to list all of the attributes to be used for searching for each model. They need to be listed like this: `{{ champion.champion_id }}` of course being different depending on your model. Once you have all three of these templates you should be almost good to go.

##Building the index
Before we could build our search index, we had to add extra information for our database into our models.py file. This might vary depending on the type of database you use. We used SQLAlchemy, so this is why we had to do this. We don't know if this is different for other types. But as of now you can run the command `sudo python3 manage.py rebuild_index` and this will you use all of the files you just made to build your index for searching from your models information using your database. Now you just have to setup a search bar and configure your views.py

##Configuring views.py
Ryan you gotta do this part
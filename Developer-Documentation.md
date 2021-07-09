# Introduction and Overview
The VapeRater application stores information about different vape juice flavours. Each juice is created as an object and a local SQL database is used for data persistence. The user is shown a list of all juices contained in the application and is allowed to add a new juice and input new data, or to select an existing juice, see further description of the juice and edit or delete that juice. 

The application also contains settings preferences to alter the display of the application as well as a screen which connects to a web server and displays a random joke to the user.

# Classes and Code Blocks

### DataBaseDataWorker
This class is used when the application cannot find a database and needs some data to create one. Typically this is when the application is run for the first time. This class contains data to populate three juice objects.
### JuiceActivity
This class handles the display of all details of a particular juice. It utilizes the activity_juice layout resource. In addition to containing methods for displaying content, it also contains various types of view objects as well as methods for loading data, saving data, altering display modes, enabling and disabling edits and deleting juices.
### JuiceInfo
JuiceInfo is a simple class used for the creation of juice objects. It contains fields, methods to return data from those fields and is a parcel able class.
### JuiceListActivity
This class is responsible for the main list screen. It utilizes the activity_juice_list layout resource. It contains code for populating a recycler view with juice data as well as altering display options based on settings. 
### JuiceRaterDatabaseContract
This class is used to create and define the database for the application.
### JuiceRaterOpenHelper
This class determines if a database exists or not, and if not it calls for the creation of a new database which will be defined by the ### JuiceRaterDatabaseContract and populated using the DataBaseDataWorker.
JuicesRecyclerAdapter
This adapter class is used in JuiceListActivity. It contains the code to create ViewHolder instances which will go on to populate the RecyclerView in JuiceListActivity. It also has methods to alter the text size of the ViewHolders depending on the settings of application.
### RandomJoke
This is a simple class for the creation and definition of a RandomJoke object.
### RandomJokeActivity
This class is responsible for creating the Joke screen. It utilizes the activity_random_joke layout resource. It is responsible for building an http request and then displaying the results on screen.
### SettingsActivity
This class utilizes the settings_activity layout resource as well as the root_preferences resource. It allows the user to toggle different preference settings to an on or off position.

# Libraries
The application implements the Okhttp3 library as well as the Gson library.

Okhttp3 is used within the application to build a request object and establish a connection to a remote web server. 

Gson is used to facilitate parsing the data from the response object and convert the data into a Java object (RandomJoke).

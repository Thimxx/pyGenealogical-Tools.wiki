###  Set up the access to Geni database

In order to access Geni data the first action is to determine the single access token to Geni. This code gets obsolete every day and requires regular update. 

For obtaining the Geni Key, just go to [this page](https://www.geni.com/platform/developer/api_explorer). If there is no project declared, create your own project and finally get the token. Copy paste in your code

```
from pyGeni import set_token

My_token = "Include your Geni key here"

set_token(GENI_KEY)

```
### Obtain a single profile

Once the token is set-up all Geni operations will be reading that token. In order to access to a single profile, the next step is to firstly copy the web address of the profile and later on declare a new instance of a Geni profile.

Below an example is done with a public profile that shall be accessible to all users of Geni.

```
from pyGeni import set_token
from pyGeni.profile import profile

My_token = "Include your Geni key here"

Profile_web_address = "https://www.geni.com/people/Felipe-IV-el-Grande-rey-de-Espa%C3%B1a-y-Portugal/6000000000837888160"

set_token(GENI_KEY)
#Now the profile will be philip
philip = profile(profile_web_address)
```
### Access to the profile data and modifying it

Several functions are available at profile level to provide access to the different profile data:

```
philip = profile(profile_web_address)

philip
philip
philip
philip
philip
```


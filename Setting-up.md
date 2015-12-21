Setting up Nfcpyr
------------

**Set up a reader**

  * Download or copy the contents of the /python/nfcpyr folder to the raspberry
  * Copy nfcpyr.config.json and nfcpyr.users.json from 'data_examples' to 'data'
  * Edit the json files (see examples below)
  * Start nfcpyr by running 'python2 nfcpyr.py'
  * Repeat the steps for every raspberry/reader you want to set up

```text:nfcpyr.config.json
{

    # Id, user and pass are used to generate an apikey which identifies your 'group' of readers
    # These should be identical for every raspberry/reader you set up
    "nfcpyr_id":"YOUR_CUSTOM_ID", 
    "nfcpyr_user":"CUSTOM_USERNAME",
    "nfcpyr_pass":"CUSTOM_PASSWORD",
    
    # The url of the nfcpyr api. You can run it on your own server or use mine
    "url_nfcpyrapi":"http://www.rejh.nl/nfcpyr/api/?",
    
    # The configuration of this reader
    "reader":{
        "id":"nfcpi001", # a unique(!) id of this reader
        "name":"Livingroom", # a human-readable name for this reader
        "on_checkin":{
            "checkout":[
                "nfcpi002"
            ],
            "url_requests":[
                "http://www.google.com"
            ]
        },
        "on_checkout":{
            "checkout":[],
            "url_requests":[]
        }
    },
    
    "sounds":{
        "enabled":true,
        "checkin":"sound/snd.beeps01.ogg",
        "checkout":"sound/snd.fail01.ogg"
    }
    
}
```

<br data-effect="turn"/>

..More coming soon...
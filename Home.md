Welcome to the generic-SDK wiki!

<br>

#Generic SDK

JSONP SDK to query avalaible API from a full HTML-JS application.<br>
@Copyright Thomas Dupont.<br>

Usage for data analysis.<br>

##prototype GeneriqueSDK()

###public void init(_string_ apikey)

initialise the connection with the API, optionnal method.<br>

###public bool disconnect(_object_ disconnectParam)

If the API use connection, call this method to disconnect.<br>

###public void get(_object_ params, _function_ callback(_object_ response))

Send a JSONP request to the api and get the full response in the callback function.<br>

###public void setApiKey(_string_ apikey, _string_ apikeyPar = "apikey")

Set the key of the api you are using.<br>

###public void setTimeOut(_int_ timeout)

Set the timeout of the query.<br>

###public void setUrl(_string_ url)

Set the full url (including REST prefix to the SDK).<br>

##Example of use

###Declaration

```javascript
//declare sdk
    (function(d, s, id){
        var js, fjs = d.getElementsByTagName(s)[0];
        if (d.getElementById(id)) {return;}
        js = d.createElement(s); js.id = id;
        js.src = "sdk.js";
        fjs.parentNode.insertBefore(js, fjs);

        // listerner
        if (js.readyState){  //Internet Explorer
            js.onreadystatechange = function()
            {
                if (js.readyState == "loaded" ||
                    js.readyState == "complete"){
                        js.onreadystatechange = null;
                        //call a personnal function after loading
                        test.opendata();
                }
            }
        } else { //Others
            js.onload = function ()
            {
                 //call a personnal function after loading
                test.opendata();
            };
        }
    }(document, 'script', 'generiquesdk'));

```

###Simple use and query

```javascript
var test = {
        opendata: function () {
            GeneriqueSDK = new GeneriqueSDK();
            GeneriqueSDK.setApikey(API_KEY);
            GeneriqueSDK.setUrl("https://psa.opendatasoft.com/api/records/1.0/search/");


        },

        request: function () {
            var e = document.getElementById("dataset");
            var dataset = e.options[e.selectedIndex].text;
            var query = document.getElementById("query").value || "FAURECIA SIEGE";
            var data = {
                dataset: dataset,
                lang: "fr",
                q: query,
                rows: 100
            };

            GeneriqueSDK.get(data, function (r) {
                document.getElementById("nhits").innerHTML = JSON.stringify("nb result: "+r.nhits);
                document.getElementById("main").innerHTML = JSON.stringify(r.records);
                console.log(r);
            });
        }
    };
```

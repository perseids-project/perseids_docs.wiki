We currently use a CSRF session token to manage the session.

## Session Ping

To check for a session, get user info and refresh the session cookie

SoSOL API call: ping

(e.g. the production URL for the ping (which should be made a configuration option for any client side code) is http://sosol.perseids.org/sosol/dmm_api/ping)

FAIL RESPONSE: If there is no session it returns HTTP 403 and the body of the response is "<error>Unable to establish session</error>"

SUCCESS RESPONSE: If there is a session it returns HTTP 200 and the body of the response is a json object with the user data (sorry for the discrepancy with format of these responses)
e.g.

```
{"user":{"admin":true,"affiliation":null,"created_at":"2013-08-20T19:35:30Z","developer":null,"email":"balmas@gmail.com","emailer_id":null,"full_name":"Bridget Almas","has_repository":false,"id":3,"is_community_master_admin":false,"is_master_admin":false,"language_prefs":null,"name":"Bridget Almas","updated_at":"2013-08-20T19:35:30Z","uri":"http://data.perseus.org/sosol/users/Bridget%20Almas"}}
```

Example code:

```

    $.ajax({
      "method": "GET",
      "url": ping_url,
      "cache": false,
      "xhrFields": {"withCredentials": true}, // necessary for cross-domain calls
      "success": function() {
         $("body").trigger("perseids:ping-succeeded",[a_data]);
      },
      "error": function() {
         $("body").trigger("perseids:ping-failed");
      }
    });

    //Trigger queue
    $("body").on("perseids:ping-succeeded",function(event,data) {
        // now you can do something like save data
    });

    $("body").on("perseids:ping-failed",function(event,data) {
        // you can redirect users back to Perseids to login or give them
        // instructions on how to do this
    });
````

## Saving Data to Perseids

Saving data requires a POST with the CSRF session cookie in the header

Configure the cookie info:

```
var session = {
    "sessionTokenName" : "csrftoken",
    "sessionHeaderName" : "X-CSRF-Token",
    "pingUrl" : "http://sosol.perseids.org/sosol/dmm_api/ping"

}
```

Get the Cookie

```
getCookie(session.sessionTokenName);
getCookie: function(name) {
    var cookieValue = null;
    if (document.cookie && document.cookie != '') {
        var cookies = document.cookie.split(';');
        for (var i = 0; i < cookies.length; i++) {
            var cookie = $.trim(cookies[i]);
            // Does this cookie string begin with the name we want?
            if (cookie.substring(0, name.length + 1) == (name + '=')) {
                cookieValue = decodeURIComponent(cookie.substring(name.length + 1));
                break;
            }
        }
    }
    return cookieValue;
}
```
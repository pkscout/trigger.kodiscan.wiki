In order for the script to trigger a library update (which adds your DVR recordings to the library, there are a couple settings you need to enable in Kodi.

1. Launch Kodi
1. Go to Settings (in the default skin that's the gear icon almost right under the Kodi logo)
1. go to Services
1. In the Services area, select the **Control** heading
1. Enable "Allow remote control from applications on this system." If you the script is running on different system than Kodi is, you also need to enable "Allow remote control from applications on other systems."

If for some reason you did not or cannot install the websockets client, instead you need to:
* enable "Allow remote control via HTTP"
* set a user name and password (script default assumes kodi for both).
* if needed, change the port (i.e. if something else is running on 8080).

# Broadband internet

Broadband internet is the minimum of 25Mbps download and 3Mbps upload speed.
Broadband provides high speed internet access via multiple technologies including fiber optics, wireless, cable, dsl and sattelite

* DSL: Digital Subscriber Line (DSL) transmits data over traditional copper phone lines.
* Fiber Optic: Fiber optics carry lots of data using pulses of light through strands of fiber at the fastest speeds.
* Wi-Fi: Wireless broadband (Wi-Fi) connects a home or business to the internet using radio signals instead of cables.
* Cable & Satellite: Cable delivers high speed internet over the same coaxial cables that deliver pictures and sound to your TV set.

## Possible problems with broadband internet

* Higher security risk than dialup connection.  A personal firewall is needed to protect your computer.
* May not be available in rural or remote areas.

# Testing with a slow 3G connection

To test websites with a internet connection that doesn't qualify as broadband internet, I set the internet speed in the chrome browser to a slow 3g connection:

<img width="2560" alt="Schermafbeelding 2021-03-12 om 11 10 24" src="https://user-images.githubusercontent.com/43675725/110925514-96153b80-8323-11eb-8f05-1826e7511d5d.png">

## Youtube

With a slow 3G connection it took 17 seconds to fully load the homepage of Youtube. Compared to a broadband connection it took 4 seconds to fully load the page, thats a significant difference. 

<img width="2560" alt="Schermafbeelding 2021-03-12 om 11 19 00" src="https://user-images.githubusercontent.com/43675725/110926515-c7dad200-8324-11eb-9535-9214589d90b8.png">

# ZCFC

For the second test I tested the website of my football club to see if there was also a significant difference in performance.
With a slow 3G connection even on a simple website as this it took 13 seconds to fully load the page. Compared to a broadband connection it took 2 seconds.

<img width="2560" alt="Schermafbeelding 2021-03-12 om 11 18 54" src="https://user-images.githubusercontent.com/43675725/110926583-df19bf80-8324-11eb-8990-5ca29d4121ac.png">

## Possible solutions

From MDN Docs:

`Service workers essentially act as proxy servers that sit between web applications, the browser, and the network (when available). They are intended, among other things, to enable the creation of effective offline experiences, intercept network requests and take appropriate action based on whether the network is available, and update assets residing on the server. They will also allow access to push notifications and background sync APIs.`

On how to implement a service worker and what it actually does I would have to do more research on the subject. But it seems that with a proxy server you can serve certain modified pages for users with a slower internet connection. It also seems to be possible to still render a webpage when a user has no internet connection at all.

# Sources

* [Pros and Cons Broadband internet](http://www.isp-reviews.org/advantages_disadvantages_broadband.htm)
* [Service Worker API - MDN Docs](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
* [What is Broadband Internet?](https://whatismyipaddress.com/broadband)
* [Broadband Internet - Wikipedia](https://en.wikipedia.org/wiki/Broadband)
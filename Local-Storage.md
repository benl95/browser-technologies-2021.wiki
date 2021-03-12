# Local storage

Local storage is a property that allows JavaScript sites and apps to save key/value pairs in a web browser with no expiration date. This means the data stored in the browser will persist even after the browser window is closed.

In Google Chrome, web storage data is saved in an SQLite file in a subfolder in the user’s profile. The subfolder is located at \AppData\Local\Google\Chrome\User Data\Default\Local Storage on Windows machines and ~/Library/Application Support/Google/Chrome/Default/Local Storage on macOS

## Cons

* Have to constantly keep back up of data to prevent loss
* The user is completely responsible for the safety of the data
* Takes up more storage space if you store locally
* When the user disables local storage manually some websites, applications and extensions may not work.

## Testing

To do the testing I disabled local storage on a windows (it was easier to do this way). During the testing I discovered that some websites won't work at all and some Google Chrome extensions also didn't work anymore.

To disable local storage I added `--disable-local-storage` to the command settings of Google Chrome

![WhatsApp Image 2021-03-12 at 15 14 03](https://user-images.githubusercontent.com/43675725/110951701-a6d6a900-8345-11eb-85b0-d03e9f54af3b.jpeg)

The first website I tested was Amazon. When I try to add a product to my shopping basket I get the following error:

![WhatsApp Image 2021-03-12 at 14 55 27](https://user-images.githubusercontent.com/43675725/110951920-e7362700-8345-11eb-9c8a-0d11379c2748.jpeg)

The second website I tested it on was the Whatsapp web application for desktop. With local storage disabled the application doesn't work at all:

![WhatsApp Image 2021-03-12 at 15 08 15](https://user-images.githubusercontent.com/43675725/110952081-164c9880-8346-11eb-9d1b-9ac730260e94.jpeg)

I also tested if the extension Webpage screenshot would still work with local storage disabled. It didn't, it returned an empty screenshot:

Local storage disabled:

![WhatsApp Image 2021-03-12 at 15 22 40](https://user-images.githubusercontent.com/43675725/110952883-fff30c80-8346-11eb-9904-926d8ed5c98e.jpeg)

Local storage enabled:

![WhatsApp Image 2021-03-12 at 15 23 26](https://user-images.githubusercontent.com/43675725/110952937-16996380-8347-11eb-88c2-9990aaa73a72.jpeg)

## Possible solutions/alternatives

* Use cookies instead of local storage
* IndexedDB 

From MDN Docs:

`IndexedDB is a low-level API for client-side storage of significant amounts of structured data, including files/blobs. This API uses indexes to enable high-performance searches of this data`

* Server side session

## Sources

* [How to disable local storage](https://stackoverflow.com/questions/26550770/html5-can-session-storage-local-storage-be-disabled-and-cookies-enabled/31164410)
* [Please stop using local storage](https://dev.to/rdegges/please-stop-using-local-storage-1i04)
* [Local storage - Javascript guide](https://blog.logrocket.com/localstorage-javascript-complete-guide/)
* [IndexedDB - MDN Docs](https://developer.mozilla.org/nl/docs/Web/API/IndexedDB_API)
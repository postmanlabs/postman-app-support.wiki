Postman has 2 main sections in it's default state. The sidebar and the request area. The sidebar gives you quick access to your request history and saved collections. The request area is where you would be working most of the time. A lot of tools are hidden by default inside Postman and you can turn them on only when you need them.

![Start](http://www.rickreation.com/postman/start.jpg)

The top bar shows the type of request that you are sending. Postman has 2 request helpers as of now to form basic auth and Oauth requests. To use them, select the appropriate helper, fill in your details and then click refresh. The helper form is minimized after you click refresh but you can turn it back on by clicking the helper name again.

![OAuth 1](http://www.rickreation.com/postman/oauth.jpg)

The URL bar let's you enter the URL you want to query. As soon as you start typing, a list of URLs from your history or collections will come up to help you fill this in quickly. If your request has a lot of parameters you can click the URL params button to bring up the key-value editor which will let you add/edit these params.

![URL Params](http://www.rickreation.com/postman/urlparams.jpg)

If your request type is POST/PUT/PATCH or DELETE then selecting it from the dropdown menu would bring up the request body creator. You can send requests of type multipart/form-data, x-www-form-urlencoded or just plain raw text requests. Multipart/form-data requests can have multiple files attached to them. For urlencoded requests, Postman automatically adds the appropriate Content-Type header and converts the parameters.

![Body](http://www.rickreation.com/postman/body.jpg)

To edit your request headers click the Headers button. The button also shows the number of headers attached to the active request. Please note that Postman uses the XMLHttpRequest functionality built inside Chrome and hence there are some restrictions on the headers you can send using Postman. However, it should work for all cases if you are working with a web/mobile API. The headers key-value editor also has autocomplete functionality which should make filling in headers extremely quick.

![Headers](http://www.rickreation.com/postman/headers.jpg)
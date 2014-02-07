Postman has 2 main sections in its default state - the sidebar and the request area. The sidebar gives you quick access to your request history and saved collections. The request area is where you would be working most of the time. A lot of tools are hidden by default inside Postman and you can turn them on only when you need them.



The top bar shows the type of request that you are sending. Postman has 2 request helpers as of now to form basic auth and Oauth requests. To use them, select the appropriate helper, fill in your details, and then click refresh. The helper form is minimized after you click refresh but you can turn it back on by clicking the helper name again.



The URL bar lets you enter the URL you want to query. As soon as you start typing, a list of URLs from your history or collections will come up to help you fill this in quickly. If your request has a lot of parameters you can click the URL params button to bring up the key-value editor which will let you add/edit these params.



If your request type is POST/PUT/PATCH or DELETE then selecting it from the dropdown menu would bring up the request body creator. You can send requests of type multipart/form-data, x-www-form-urlencoded, or just plain raw text requests. Multipart/form-data requests can have multiple files attached to them. For urlencoded requests, Postman automatically adds the appropriate Content-Type header and converts the parameters.
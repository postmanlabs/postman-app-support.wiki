Often while working with APIs you will need to have different setups. These might be your local machine, the development server, or the production API. Environments give you the ability to customize requests using variables. This way you can easily switch between different values. You won't even have to worry about remembering all those values once they are in Postman. Environments can be downloaded and saved as a JSON file and uploaded later.

![Add environments](http://www.rickreation.com/postman/environments-add.jpg)

![List environments](http://www.rickreation.com/postman/environments-list.jpg)

Variables can be used in the following form - {{variable}}. The string {{variable}} will be replaced with its corresponding value. For example, for an environment variable 'url' with the value 'http://localhost' , you will have to use {{url}} in the request URL field. {{url}} will be replaced by http://localhost when the request is sent. 
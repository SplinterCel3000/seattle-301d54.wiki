Where does data go?

It goes back and forth from client and server. 

HTTP requests help this process 

<form> element defines how the data will be sent. 

Most important attributes are action and method 

Action 
this defines where the data will be sent. 
<form action="https://example.com">

<form action="/somewhere_else">


Method
this defines how data will be sent. 

most common methods are POST and GET. 

GET is the method used by the browser to ask the server to send back a given resource. 

GET /?say=Hi&to=Mom HTTP/2.0

POST method is different. Its the method the browser uses to talk to the server. 

POST / HTTP/2.- 
Host: foo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

Say+Hi&to=Mom

Welcome to the TigerHall-Kittens App!

TigerHall-Kittens Backend Application exposes a list of endpoints mentioned below to track the population of tigers in the wild.

First user needs to register and login using the below API's:

<b style="font-weight:normal;" id="docs-internal-guid-06e9f5bd-7fff-ef82-9da6-f60dfbae3aa4"><div dir="ltr" style="margin-left:0pt;" align="left">
API Name | Sample input (graphQL) | Sample response
-- | -- | --
register | 
mutation register
{  
register(    
input:{      username: "vaibhav",      password: "test",      email: "vaibhavgvk08@gmail.com"    }  
)  
{    status,    error  }} | {  "data": {    "register": {      "status": "Success",      "error": ""    }  }}
login | mutation login{  login(    input:{      username: "vaibhav",      password: "test"    }  )  {    status    AccessToken    error  }} | {      "data": {    "login": {      "status": "Success",      "AccessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MTE1NjcxMDAsImlzcyI6IlRpZ2VySGFsbCJ9.XoLi9tqDV68kXzMubRJgs_siUXdqelpTHk6ypGquQ_E",      "error": ""    }  }}

</div></b>



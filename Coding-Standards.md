# Coding Standards

## General
1. The naming convention must be in camel case.    
2. Naming conventions must be meaningful and not generic.   
3. When making a function the open bracket must be inline with the function name.   
4. Every functions when created must have a comment that has:    
> * A to do comment, in the following format, TODO: What needs to be done, #Issue Number, Who it is assigned to for example: 
> > TODO: upload an image to firebase, #23, Sechaba Mache   
> * A description of what the function does   


## Frontend 
1. Whenever a JSON object needs to be created, a interface must be created for the object, to be used as a type for general use
2. Ion-tags in html must be a priority when creating the user interface


## Backend
1. The comments for functions must have the function name, function parameters, return type and description of the function. 
2. The return response in JSON format must be: {“response” ,  “data” (optional) }  and response header(Code)
3. Response should be short and clear e.g if reset password fails, response : Password reset failed.
4. Data will be what you want to send the front-end like for example image.
5. The response header(code):
> * 200 - OK
> * 401 - Request Failed
> * 409 - Conflict
> * 404 - Forbidden

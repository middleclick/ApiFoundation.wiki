### Examples

````
PS C:\> invoke-restmethod http://localhost:60450/v1/hello/GET?customer=1 -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3"}
````

````
response                                                    _links
--------                                                    ------
Hello GET from 1, I first saw you at 13:51                  {}
````

````
PS C:\> invoke-restmethod http://localhost:60450/v1/hello/GET?customer=1 -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3";"x-api-version"="2017-08-22"}
````

````
Hello
````
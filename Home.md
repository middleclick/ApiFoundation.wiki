### Examples

````
PS C:\> invoke-restmethod http://localhost:60450/v1/hello/bob?customer=1 -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3"}

response                                                    _links
--------                                                    ------
Hello bob from 1, I first saw you at 13:51                  {}
````

````
PS C:\> invoke-restmethod http://localhost:60450/v1/hello/bob?customer=1 -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3";"x-api-version"="2017-08-22"}

Hello
````


````
PS C:\> $result = invoke-restmethod http://localhost:60450/v1/hello?customer=1 -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3"}
PS C:\> $result

response                                items                                   _links
--------                                -----                                   ------
Hello fake identity                     {@{id=bob; _links=System.Object[]}, ... {@{name=Hello_Create; href=v1/Hello;...


PS C:\> $result.items

id                                                          _links
--                                                          ------
bob                                                         {}
foo                                                         {@{name=Hello_Get_id; href=v1/Hello/foo}}


PS C:\> $result._links

name                                    href                                    method
----                                    ----                                    ------
Hello_Create                            v1/Hello                                POST
````

````
PS C:\> $result = invoke-restmethod "http://localhost:60450/v1/hello?customer=1" -method POST -Headers @{"Authorization"="CWSAuth bearer=1,2,3"}
PS C:\> $result

response                                items                                   _links
--------                                -----                                   ------
Hello fake identity                     {@{id=bob; _links=System.Object[]}, ... {@{name=Hello_Get; href=v1/Hello}}


PS C:\> $result.items

id                                                          _links
--                                                          ------
bob                                                         {}
foo                                                         {@{name=Hello_Get_id; href=v1/Hello/foo}}


PS C:\> $result._links

name                                                        href
----                                                        ----
Hello_Get                                                   v1/Hello
````

````
PS C:\> $result = invoke-restmethod "http://localhost:60450/v1?customer=1" -method GET -Headers @{"Authoriz
ation"="CWSAuth bearer=1,2,3"}
PS C:\> $result

_links
------
{@{name=Hello_Get; href=v1/Hello}}
````

````
PS C:\> (invoke-restmethod "http://localhost:60450/v1/hello?customer=1" -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3";"x-api-version"="2017-08-30"}).items

id                                                          _links
--                                                          ------
bob                                                         {@{name=Hello_Get_id; href=v1/Hello/bob}}
foo                                                         {@{name=Hello_Get_id; href=v1/Hello/foo}}


PS C:\> (invoke-restmethod "http://localhost:60450/v1/hello?customer=1" -method GET -Headers @{"Authorization"="CWSAuth bearer=1,2,3";"x-api-version"="2017-08-31"}).items

id                                                          _links
--                                                          ------
bob                                                         {}
foo                                                         {@{name=Hello_Get_id; href=v1/Hello/foo}}
````
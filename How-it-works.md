Simply said Havelock is based on WebSecurityConfigurerAdapter, annotation lookup and ordering of bean initialization.

Security filters are layered as onion which means it is processed one by one and when the first filter deny the request, none of other filters is executed.
It is reason why Havelock tries to order it self as first security filter in the row. It would not be necessary if we accept the fact that we would need to do more precise and extensive configuration of global security and we would be forced to thing about URLs more to be able create matcher that would separate public from non-public. And it is exactly what we do not want. We want thing easy. So Havelock is as first, permits exact paths and the rest of request are processed based on common rules or rules from project security config.

In case of SpringDoc all endpoins are ignored directlu on WebSecurity layer which means no CORS nor CSRF is handled for it.
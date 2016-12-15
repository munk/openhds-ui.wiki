My initial impression of this project was that it would be a
fairly straightforward CRUD (Create, Read, Update, Delete) style
application with a few simple workflows. But the complexity of
the problem quickly became apparent. In particular, there are
many interesting edge cases around head-of-household migration,
social groups with multiple residencies and pregnancy result
events.

In order to solve these problems, we introduced additional
functionality to both the front and backends. While working on
the frontend code was relatively straightforward, the backend
architecture was not designed with the use cases we had in
mind. As a result, I believe we negatively impacted the purity of
the RESTful-ness of the server, which now has several use case
specific endpoints that are closer to the RPC (remote procedure
call) style. 
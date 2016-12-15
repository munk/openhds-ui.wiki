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
call) style. It would be a good project for someone to revisit the 
architecture of the backend and put it back into a pure RESTful state.

Overall, I was pleased with the architecture of the front end
implementation. We did come up with something very clean that
allowed clean, decoupled code. I do think the controllers grew a
little large, so it might have been helpful to use smaller
controllers for modals. This would have required some nice way to
manage state required for multiple nested controllers though. It
was also sometimes difficult to have multiple repeated service
calls because of the async nature of javascript. We did a good
job of handling the callbacks and keeping readability, but I
think an event driven system would have lead to simplifying this
part of the application.

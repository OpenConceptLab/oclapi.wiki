#### Overview
The API exposes a representation of OCL `orgs`. `users` are members of `orgs`. `orgs` may "own" `collections` and `sources` in the same way that `users` may. However, `orgs` do not actually perform any edits since they cannot authenticate; instead, `users` which are members of an organization may create new `sources` and `collections` on behalf of an organization.



#### Endpoint
* `api.openconceptlab.org/v1/orgs`




When a project is created, it has only one maintainer by default (=the person submitting it). 

As of March 2018, there is no UI yet to add more maintainers who would have access to a the list of applications for their projects. Until we have such a UI, manual intervention on the rails console is required:

```ruby
project = Project.find 42
user = User.find_by email: 'foo@example.org' # nb, user must exist in the Teams App already
project.maintainers << user
```
Each task in a `codon` workflow goes through five phases sequentially. Each task element belongs to one or more of these phases.

## 1. Action Phase
For a simple task the action attached to the task is called.
Action is specified using the yml elements:
```yml
action: clients.jplaceholder.get_posts
input:
  userId: <%jmes main.userId %>
```
Here an argument map is created with the keys specified in `input` and values specified in the respective expressions. The argument map is passed to the action `get_posts` of HTTP client `jplaceholder` (http clients are specified in the `endpoints` section of `config.yml`). After the action is completed the response of the action is stored in a response map. For HTTP actions generated using swagger status code is also stored. If the status code was non-2XX (a failure) then the action is deemed as a failed. In case of custom action, if the action returns an non-nil error then the action is deemed as a failure.

## 2. Publish Phase
Once the response and status of the action is available, the task has to decide which variables to publish using the data collected. If the action was successful the variables declared in `publish` element are published to main variable bucket:
```yml
publish:
  - latest_post: <%jmes action.max_by([], &id) %>
  - latest_post_id: <%jmes main.latest_post.id %>
```
Variables are published sequentially. So a variable published to main bucket (like `latest_post`) is available for use in publishing subsequent variables (like `latest_post_id`).

Similarly we have `publish-on-error` which provides a list of variables published in case of a failure response from the action (or the HTTP client).

## 3. Next Phase
Once the desired variables are published, the task processor has to decide which subsequent tasks to call. In case the action was a success, the tasks specified in `on-success` are considered:
```yml
on-success:
  - get_comments: true
  - get_likes: <%jmes main.latest_post.has_likes %>
```
In the above example the tasks `get_comments` and `get_likes` are called concurrently. The task `get_likes` is called only when the expression `<%jmes main.latest_post.has_likes %>` evaluates to true. These expressions can only be boolean conditional expressions which decide whether the subsequent task is to be called.

The task executor then waits until all the tasks called concurrently are finished.

Similar to `on-success` we have `on-error`
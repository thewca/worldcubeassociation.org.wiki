
Note: this is currently a WIP linked to the frontpage redesign PR.

This documentation is also very new, so you should feel free to suggest changes.

## Preamble

The website is historically purely Rails, with a lot of jquery to handle user interaction.
With the integration of Webpack to Rails, we started migrated our javascript and css codebase to Webpack,
but it's still very much in progress.
This means we serve our assets from two sources: sprockets (assets located in '/assets'), and webpack (assets located in '/packs').

New javascript developments should occur with webpack.

Packs can import javascript, stylesheets, or even images (Webpack will figure
out the dependencies and what to include when).

## Creating a new component

Let's assume you want to write a new component to display the website posts,
and you want to name it `PostsWidget`.

The entry point for a new component must be in `app/webpacker/packs`, and I'd
recommend putting the source code of this new component in its own folder, for
instance in `app/webpacker/javascript/posts_widget`.
The entry point should basically contains a single line importing the main file
for the component:
```javascript
import '../javascript/posts_widget';
```

And the `index.js[x]` file should contain the main component you want to export,
and declare itself to the WCA website:
```javascript
import React from 'react';
import { registerComponent } from '../wca/react-utils';
const PostsWidget = ({
  msg,
}) => (
  <div>My message: {msg}</div>
);

registerComponent(PostsWidget, 'PostsWidget');
```

## Integrating the component to the website

Now that we have a very basic component registered, we most likely want to include
it in some page of the website.
Once you've found a view where to include your component, you will have to:
  - tell the website you'll need the component
  - render the component somewhere

There are application helpers for that:
  - `add_to_packs("posts_widgets")` will tell the website to include the pack
into the current page (we declare them individually because we don't want to
include all our javascript by default!)
  - `render_react_component` will let you emit a registered component.

In our case, assuming we want to use the widget on the posts index page,
the `app/views/posts/index.html.erb` file would look like this:
```erb
<% add_to_packs("posts_widget") %>
<div class="container">
  <%= render_react_component("PostsWidget", id: "posts_widget", options: {
    msg: "Hello world!",
  }) %>
</div>
```

The only mandatory argument to `render_react_component` is the name of the component,
the same name used in `registerComponent`.
The other arguments are keyword arguments: `id` may be used to set a specific
id on the `div` holding the component, and `options` may be used to provide
a set of initial options to the component.

In our example we use it to set the `msg` property.


## Writing UI

Writing a message may be fun, but it doesn't go very far.
We recently switched to [Fomantic UI (FUI)](https://fomantic-ui.com/) (which you may also know as Semantic UI)
as our main framework, it has React bindings through the `semantic-ui-react` package.
Documentation for all usable components is [here](https://react.semantic-ui.com/).

We absolutely don't want to import the whole `semantic-ui-react` package when
importing individual component, nor do we want to include the whole 1.6 MB
(minified!) css file from FUI.
Unfortunately, if you do something like
`import { Button, Icon } from 'semantic-ui-react';`, this is what happens...
The proper way to import the individual `Button` component as an ES module would be
`import Button from 'semantic-ui-react/dist/es/elements/Button';`.
Since this is a bit cumbersome we have aliases you can use for convenience,
therefore the appropriate way to import both `Button` and `Icon` (and their style)
would be:
```javascript
import Button from 'semantic/elements/Button';
import 'semantic-css/button';
import Icon from 'semantic/elements/Icon';
import 'semantic-css/icon';
```

If you want to write custom (S)CSS that would be active only when that component is used, you can create a custom (s)css file in the same folder of your component and import it. Webpack will automatically include the style when loading the pack containing your component (again, see the real `posts_widget` example :)).

I won't go much more in details as the rest is just putting together React
components, which is not the scope of that documentation.


TODO: replicate the `semantic-ui-react` tree so that doing
`import Button from 'semantic/Button'` would both import the component and the
appropriate stylesheet(s).


## Loading data from the website

Chances are that your new component will want to load some data from the website.
In the case of our `PostsWidget`, we would like to get the list of posts, to display them.
While we're using React to create the *View* for them, the *Model* and *Controller*
part are handled by Rails.

Therefore we'll need:
  - to make rails give us the list of posts
  - somehow load them asynchronously in our component.

### Making the server send json data

The first part is achieved by making the `index` method of the `posts_controller`
reply to us with a json containing the posts data.
Here is roughly what it could look like:
```ruby
def index
  respond_to do |format|
    format.json do
      render json: {
        posts: Post.visible.order(created_at: :desc),
      }
    end
    format.html do
      render :index
    end
  end
end
```

It basically tells rails to:
  - if the client request json, render the visible posts as json, sorted with the most recent first
  - if the client request html (as it would by visiting the index page), we just
render the html page without loading any data (because it will render the component
which itself will request the data as json).

You can see the actual implementation of that endpoint (with extra options as which
page to load, how many posts to load, ...) in `app/controller/posts_controller.rb`.

### Using these data in our component

Now that we have an endpoint to fetch data from, we need to use it from our component.
We have a Higher Order Component (HOC) that can be used to fetch data from a particular
endpoint.
The `loadableComponent` HOC is available in the `requests` folder, and takes two
parameters: the component to render, and an url to fetch from.

To make it clear, let's take this example:
```javascript
import loadableComponent from '../requests/loadable';
import { postsUrl } from '../requests/routes.js.erb';
import Loading from '../requests/Loading';
import Errored from '../requests/Errored';
const PostsWidget = loadableComponent(({
  id,
  loadedState,
  error,
}) => (
  <>
    {error && (
      <Errored componentName="PostsWidget" />
    )}
    {!error && !loadedState && (
      <Loading />
    )}
    {loadedState && (
      <PostsList posts={loadedState.posts} />
    )}
  </>
), postsUrl);
```

It would be then used like this: `<PostsWidget id={} />`.

In the code above, a lot of thing happen under the hood:
  - `postsUrl` contains the route to the posts url.
  - `id` is a prop you can pass to `loadableComponent`, that will be passes as
a parameter to `postsUrl`. It will be useful if you want to parametrize the route
with additional data (such as a page number, tag, or anything else).
  - `loadedState` will be provided by `loadableComponent`, and will be `undefined`
until the data are loaded. When they are, it will contain the server response.
In this case, it will contain a `posts` field with an array of posts.
  - `error` will also be provided by `loadableComponent`, and will be set only
if something wrong occurred when fetching the data.
  - `PostsList` is an hypothetical component rendering a list of posts.

As you can see in the example, I used the generic `Loading` and `Errored` component
to handle the cases where the data are loading or could not be fetched.

Note that you may provide the component with some initial data, that will be replaced
when the loading is done.
For instance: `<PostsWidget id={} loadedState={{posts: [/* some data */]}}/>`
would display the given data until properly loaded.

Again you can see a detailed usage in the actual code of `PostsWidget` :)


## Writing data to the website

TODO: a similar `savable` HOC is under development.

The NotifyOn gem revolves around calls to `notify_on` with your app's models, as:

```ruby
notify_on(action, options = {})
```

## Action

The action is a symbol as either `:create`, `:save`, or a custom conditional method that returns a boolean.

Using `:create` will fire the notification during the `after_create` [callback](http://guides.rubyonrails.org/active_record_callbacks.html), while `:save` and any custom conditional method run during the `after_save` callback.

### Custom Conditionals

While there exists an `:if` and `:unless` option (see below), a custom conditional is a way to elevate a _if_ conditional.

In other words, say you want a notification to be triggered after save, but only when a certain condition is true. Instead of using `:save`, you can use a method that returns whether or not that condition is true.

You may want to take advantage of [Active Record Dirty's](http://api.rubyonrails.org/classes/ActiveModel/Dirty.html) dynamic methods, where you can check if an attribute changed. For example, say we have a `state` attribute that tracks the current state of an object, we can use `state_changed?`, like so:

```ruby
notify_on :state_changed? # other options ...
```

You can also write your own custom methods, for example:

```ruby
notify_on :public_and_active? # other options ...

def public_and_active?
  # assuming we have "public?" and "active?" methods ...
  public? && active?
end
```

## Options

## Examples
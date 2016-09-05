NotifyOn's comes with a dynamic link generator to help make your configuration a little simpler, since we can't call the the URL helper directly from the `notify_on` options.

You can specify the relevant URL using a `_path` or `_url` helper, just as you would in your controllers and views. There are really only three differences.

First, the argument must be a string (_does not apply to [Bulk Configuration](Bulk-Configuration)_). So, instead of this:

```ruby
:link => messages_path
```

You need to do this:

```ruby
:link => 'messages_path'
```

Second, arguments in the path must be called using symbols. This way you can use a string as an argument. So, not this:

```ruby
:link => 'author_path(author)'
```

But this:

```ruby
:link => 'author_path(:author)'
```

And last, a reference to the trigger itself is written as `:self`. For example:

```ruby
:link => 'author_message_path(:author, :self)'
```

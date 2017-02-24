You can preview the emails that go out using Rails built in previews.

Create a file: test/mailers/previews/notifications_mailer_preview.rb with contents:

```ruby
class NotificationsMailerPreview < ActionMailer::Preview
    def new_thing_happened
        NotifyOn::NotificationMailer.notify(
			NotifyOn::Notification.where(trigger_type: 'Classname').last.id,
			'email_template_name')
    end
end
```

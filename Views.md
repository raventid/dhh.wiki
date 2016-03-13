To create a view you should follow next rules:

1. In app/views folder create folder with controller name, e.g. HelloController's view folder should have a name app/views/hello/.
2. To bind view to an an action use render method.

Controller:

```ruby
# app/controllers/hello_controller.rb
class QuotesController < Dhh::Controller
  def index
    render :index, noun: :unicorn
  end
end
```

View:

```ruby
# app/views/hello/index.html.erb
<h1>This is my <%= unicorn %></h1>
```



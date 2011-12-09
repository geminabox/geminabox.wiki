People often ask about adding basic auth, so here's an example config.ru that has a single hardcoded password. 

```ruby
require "rubygems"
require "geminabox"

Geminabox.data = "/var/geminabox-data" # …or wherever

use Rack::Auth::Basic, "GemInAbox" do |username, password|
  'your massively secure password' == password
end

run Geminabox
```

If you only want to protect uploads you can use this solution.

``` ruby
require "rubygems"
require "geminabox"

Geminabox.data = "/var/geminabox-data" # ... or wherever

Geminabox.helpers do
  def protected!
    unless authorized?
      response['WWW-Authenticate'] = %(Basic realm="Geminabox")
      throw(:halt, [401, "Not authorized\n"])
    end
  end

  def authorized?
    @auth ||=  Rack::Auth::Basic::Request.new(request.env)
    @auth.provided? && @auth.basic? && @auth.credentials && @auth.credentials == ['username', 'password']
  end
end

Geminabox.before '/upload' do
  protected!
end

run Geminabox
```
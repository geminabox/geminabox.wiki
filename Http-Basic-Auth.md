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

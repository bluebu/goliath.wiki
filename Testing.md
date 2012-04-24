see the spec/integration directory which contains tests for the example applications

You probably want to bump these gems to the github versions:
```ruby
gem 'em-http-request', :git => 'https://github.com/igrigorik/em-http-request.git'
gem 'goliath',         :git => 'https://github.com/postrank-labs/goliath.git'
```
Use the goliath testing helpers:

``` ruby
require 'goliath/test_helper'
RSpec.configure do |c| 
  c.include Goliath::TestHelper, :example_group => {
    :file_path => /spec\/integration/
  }
end
```

Mocking a database adpater:

``` ruby
describe MyAPI do
  def mock_mysql api
    api.config['mysql'] = mock('mysql').as_null_object
  end

  it "my" do
    with_api(MyAPI) do |a|
      mock_mysql a
      EM.stop 
    end
  end
end
```

Testing a sub-route. A sub-route inherits its parent's middleware, so you can't test it in isolation if you need the parent middleware behavior. Instead you can test the parent route and use the :path option.

``` ruby
with_api(Parent) do
  post_request(:path => '/sub') do ...
end
```

You can specify a path for storage of log output by passing the path to the desired logfile, relative to the application root, as follows:

``` ruby
with_api(Parent, {:log_file => 'path/to_log.log'}) do
  post_request(:path => '/sub') do ...
end
```
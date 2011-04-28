see the spec/integration directory which contains tests for the example applications

You may need to bump this gem to the latest version:

    gem 'em-http-request', :git => 'https://github.com/igrigorik/em-http-request.git'

Use the goliath testing helpers:

```` ruby
require 'goliath/test_helper'
RSpec.configure do |c| 
  c.include Goliath::TestHelper, :example_group => {
    :file_path => /spec\/integration/
  }
end
````

Mocking a database adpater:

```` ruby
describe MyAPI do
  def mock_mysql
    @api_server.config['mysql'] = mock('mysql').as_null_object
  end

  it "my" do
    with_api(MyAPI) do
      mock_mysql
    end
  end
end
````
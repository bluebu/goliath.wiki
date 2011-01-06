# Configuration

At some point you're probably going to have configuration data for your API. Goliath allows you to create configuration data that is common between your development and production environments and then specific environment data.

All configuration is stored in a `config` directory that is stored in the same location as your API _.rb_ file. Each of the files is optional so you can just create what's needed. Supposing we have an API server in the file `archive.rb` we'd have the following structure:

      |- archive.rb
      |- config/
        |- archive.rb
        |- environments/
          |- development/
            |- archive.rb
          |- production/
            |- archive.rb

The `config/archive.rb` file will be loaded first and then the `archive.rb` for the current executing environment.

The config files themselves are Ruby code that will be evaluated into the server. When the files are evaluated the `config`, `status` and `options` hashes are available. Anything stored in `config` will be available to the API server through the `env` object. The `options` hash is the command line options provided to the API. The `status` hash is used to store status information that can be accessed by plugins to send to external services such as Ganglia.

As an example, in our `archive.rb` configuration file we could add a line such as:
```ruby
      require 'mysql2/em_fiber'

      config['db'] = EM::Synchrony::ConnectionPool.new(:size => 20) do
                             ::Mysql2::EM::Fiber::Client.new(:hostname => 'localhost', :username => 'test',
                                                             :password => 'password', :socket => nil,
                                                             :database => "test_db",
                                                             :reconnect => true)
      end
```

Then, in the API server itself we can do:
```ruby
      ret = env.db.query("SELECT COUNT(1) FROM test")
```

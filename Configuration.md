# Configuration

At some point you're probably going to have configuration data for your API. Goliath allows you to create configuration data that is common between your development and production environments and then specific environment data.

All configuration is stored in a `config` directory that is in the same location as your API _.rb_ file. The config file is optional so you can just create what's needed. Supposing we have an API server in the file `archive.rb` we'd have the following structure:

      |- archive.rb
      |- config/
        |- archive.rb

The config files themselves are Ruby code that will be evaluated into the server. When the files are evaluated the `config` and `options` hashes are available. Anything stored in `config` will be available to the API server through the `env` object. The `options` hash is the command line options provided to the API.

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

## Environments
If you need to have data specific to an environment (specified with `-e <env name` on the command line) you can add it inside an environment block.

For example, in our `archive.rb` example above, we might have:

```ruby
      require 'mysql2/em_fiber'

      hostname = nil
      environment :production do
        hostname = 'production.example.org'
       end
      environment :development do
        hostname = 'dev.example.org'
      end
      environment :test do
        hostname = 'test.example.org'
      end

      config['db'] = EM::Synchrony::ConnectionPool.new(:size => 20) do
                   ::Mysql2::EM::Fiber::Client.new(:hostname => hostname, :username => 'test',
                                                   :password => 'password', :socket => nil,
                                                   :database => "test_db",
                                                   :reconnect => true)
      end
```

## Shared config data
When you've created a few APIs you may get to the point where the APIs need some common configuration. Be this a common endpoint, DB server or some other resource. Having to configure the common element in each API can be a pain. To that end, Goliath allows you to `import` configuration files into each other.

For example, if we have some shared configuration in a `shared.rb` file. (Which works just like a regular Goliath config with `options` and `config`.) We would add:
```ruby
      import('shared')
```

To our configuration file to import the shared data. The import is executed immediately so it's also possible to over-ride configuration set in the shared file in the API.
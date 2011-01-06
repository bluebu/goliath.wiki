# Plugins

Goliath plugins are code which execute in the server process. They'll get run once, inside the `EM.run` loop and will need to setup their own timers for periodic work. Note, this will block the reactor so they should be fast and simple.

You'll need to create two methods for you plugin:
```ruby
      class MyPlugin
        def initialize(port, config, status, logger)
        end

        def run
        end
      end
```

The `initialize` method will receive the port the API is executed with, the `config` hash that was passed to the config scripts, the `status` hash and the `logger`.  The server will then execute the `run` method of the plugin. The run method should setup any periodic timers that do the actual work of the plugin.  If you need to pass per-API server variables to run that is also possible. When you setup the plugin in the API you can provide extra parameters. Those parameters will be passed to the run method.

## Latency Example

Built into Goliath is a _latency_ plugin. _Latency_ logs out some information on how much latency is in the reactor each second. Each second it will output the time since it last executed. The output number should be as close to 1 as possible.
```ruby
      module Goliath
        module Plugin
          class Latency
            def initialize(port, config, status, logger)
              @status = status
              @config = config
              @logger = logger

              @last = Time.now.to_f
            end

            def run
              EM.add_periodic_timer(1) do
                @logger.info "LATENCY: #{Time.now.to_f - @last}"
                @last = Time.now.to_f
              end
            end
          end
        end
      end
```

Then, inside your API server you would have:
```ruby
      class MyServer < Goliath::API
        def plugin
          load Goliath::Plugin::Latency
        end
      end
```
## Ganglia Example

Slightly more complicated is a ganglia plugin. The purpose of this plugin is to send status information to a Ganglia collector every 60 seconds.
```ruby
      module Goliath
        module Plugin
          class Ganglia
            def initialize(port, config, status, logger)
              @port = port
              @status = status
              @config = config
              @logger = logger

              @status[:ganglia] = Hash.new(0)
            end 

            def run(port, units)
              EM.add_periodic_timer(60) do
                @status[:ganglia].each_pair do |key, value|
                  gdata = { 
                    :name => "#{key}-#{@port}",
                    :units => units,
                    :type => 'uint32',
                    :value => value,
                    :tmax => 60, 
                    :dmax => 60
                  }   

                  if Goliath.prod?
                    ::Ganglia::GMetric.send("ganglia.example.org", port, gdata)
                  else
                    @logger.info "Ganglia send #{gdata.inspect}"
                  end 

                  @status[:ganglia][key] = 0 
                end 
              end 
            end 
          end 
        end 
      end
```

You can see in this example that `run` takes two parameters, `port` and `units`. We'll provide those when we load the plugin. We setup the `status` hash so that inside our API server we can store data into the `ganglia` hash which will be sent to your ganglia collector.

We'd use the plugin as follows:
```ruby
      class MyAPI < Goliath::API
        def plugin
          load Goliath::Plugin::Ganglia, 8000, 'events'
        end

        def response(env)
          env.status[:ganglia][:responses] += 1
          [200, {}, {}]
        end
      end
```

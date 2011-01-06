# Middleware

Due to the way Goliath works, Rack middleware may not work correctly out of the box. There are two things that can potentially cause issues when dealing with middleware:

 1. instance/global variables
 1. the asynchronous nature of Goliath

Goliath will only ever create one instance of the middleware chain. That chain will be used for every request that comes into Goliath. Since everything is asynchronous, you can have multiple requests using the middleware chain at the same time. If your middleware tries to store any instance or class level variables they'll end up getting stomped all over by the next request. Everything that you need to store needs to be stored in local variables.

The second issue, the asynchronous nature, is a bit more difficult to deal with. At the point when the `response(env)` method is executed in your API server Goliath has already return up the middleware chain. It does this using a special response that it identifies as the API is returning an async response. When you return from `response(env)` the API wrapper will take care of executing the asynchronous callback correctly.

What this means for your middleware is that, if you need to process the response as it's returned back up to the server process you're going to have to setup an asynchronous callback and do the work in there. If you only do work on the way down from the server to the API you don't have to worry as you're not modifying the response.

A good example of this is the formatters. If we take a look at the JSON formatter we'll see:
```ruby
      require 'yajl'
 
      module Goliath
        module Rack
          module Formatters
            class JSON
              def initialize(app)
                @app = app
              end
 
              def call(env)
                async_cb = env['async.callback']
                env['async.callback'] = Proc.new do |status, headers, body|
                  async_cb.call(post_process(status, headers, body))
                end
 
                status, headers, body = @app.call(env)
                post_process(status, headers, body)
              end
 
              def post_process(status, headers, body)
                if json_response?(headers)
                  body = Yajl::Encoder.encode(body, :pretty => true, :indent => "\t")
                end
                [status, headers, body]
              end
 
              def json_response?(headers)
                headers['Content-Type'] =~ %r{^application/(json|javascript)}
              end
            end
          end
        end
      end
```

Taking a look at the `call(env)` method we can see the modifications to the callback. First, we store away the current callback into `async_cb`. The callback is always stored in `env['async.callback']`. We then create a new proc, which because of the binding will have access to the local `async_cb` and `env`. This proc will be called with the three parameters returned by the API. Our proc the `call`s the `async_cb` with the results of processing the results. The `async.callback` will always receive the same three parameters returned by the API but, we can do any modification we need to them before calling the callback.

You'll notice that we also execute the post_process method in the default return case. If the validations fail later in the middleware chain before your classes `response(env)` method is executed the response will come back up through the chain normally and be returned. In this case, we need to format those errors correctly so we also post process in the default return path.
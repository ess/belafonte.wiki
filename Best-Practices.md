Getting started with Belafonte is pretty easy, but as is the case with anything easy, it is also pretty easy to get yourself into a sticky situation. The goal of this document is to provide some guidelines to help you stay out of some of the common pitfalls that you may run across.

## Quick Tips ##

* Arguments are never optional. That is the job of options.
* Whitespace is cheap. For your own sanity, include as much of it as you like.


## Do One Thing ##

There is a long tradition (well, going back to the 1970s, at least) that dictates that a command-line application should do one thing, and it should do that one thing well. This applies well to the idea of a Belafonte::App instance.

Keep your app small. A single app class shouldn’t do more than one thing, if you can help it. If you find yourself using options and switches to control the flow of your application&apos;s `handle` method, chances are very good that you&apos;d be better served by breaking that App into several smaller apps, then mounting them under a common command name.

### Example ###

```ruby

class BadApp < Belafonte::App
  title "ssh"
  summary "connect to a remote server"

  option :command, short: 'c', long: 'command', argument: 'command',
    description: 'command to run'

  arg :server

  def handle
    if option(:command)
      SSH.run(arg(:server).first, option(:command))
    else
      SSH.connect(server)
    end
  end
end

module BetterApp
  class Connect < Belafonte::App
    title 'connect'
    summary 'connect to a remote server via SSH'

    arg :server

    def handle
      SSH.connect(arg(:server).first)
    end
  end

  class Run < Belafonte::App
    title 'run'
    summary 'run a command on a remote server'

    arg :server
    arg :remote_command, times: :unlimited

    def handle
      SSH.run(arg(:server).first, remote_command)
    end

    private
    def remote_command
      arg(:remote_command).join(' ')
    end
  end

  class Main < Belafonte::App
    title 'ssh'
    summary 'operations for remote servers'

    mount Connect
    mount Run
  end
end

```

## Keep `handle` Tiny ##

## Use Thoughtful Layouts ##

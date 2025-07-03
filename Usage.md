
## Command-line Options

```console
Options:
  -l, --lines NUMBER       number of log lines to generate (default: 1000)
                           use "INFINITY" for endless logs
  -s, --sleep SECONDS      delay between log entries (default: 0.05)
                           examples: 0.001, 0.5, 1
  -d, --data-source NAME   data source to use (default: rails)
                           available sources: rails, node, django, apache
```

## Basic Examples

```console
# Generate 1000 lines of Rails logs to stdout (default behavior)
$ ./imbusyyall.rb

# Generate 500 lines of logs with a 1 second delay between each line
$ ./imbusyyall.rb -l 500 -s 1

# Generate logs infinitely with minimal delay (1ms)
$ ./imbusyyall.rb -l INFINITY -s 0.001

# Generate Node.js logs
$ ./imbusyyall.rb -d node -l 2000

# Generate Django logs with slow output for demos
$ ./imbusyyall.rb -d django -s 1

# Generate Apache logs infinitely
$ ./imbusyyall.rb -d apache -l INFINITY
```


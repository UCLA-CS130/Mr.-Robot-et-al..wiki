The following is the format of the config file for LightningServer as specified by the common [CS130 Winter 2017 API](https://github.com/UCLA-CS130/webserver-api).
```
# This is a comment.

port 2020;  # This is also a comment.

path / StaticHandler {
  root /foo/bar;
}

path /echo EchoHandler {}

# Default response handler if no handlers match.
default NotFoundHandler {}
```
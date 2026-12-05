# SVNmentions-hook

This compliments [SVNmentions](https://github.com/carrvo/SVNmentions) ([webmentions](https://www.w3.org/TR/webmention/) receiver) by providing an SVN hook that will act as a [webmentions](https://www.w3.org/TR/webmention/) sender.

## Security

Note that SVNmentions obtains direct access to the SVN repository and bypasses any Apache-level Authorization that has been set up. This, and its ability to send outgoing requests makes it an attack vector. Consider extending with or applying some amount of commit content filtering to reduce the risk.

## Setup

You need to configure your SVN repository with the hook and enough configuration for it to understand
what external URI it is serving. The external URI is important for determining the source URI (during the Webmention) **as well as target URI for same site Webmentions that use relative paths**.

Note the following requirements:
- `/path/to/svn-repo/` *MUST* end in a slash (`/`) to ensure that it is a directory
- `https://example.com/apache2/webspace/path` *MUST NOT* end in a slash (`/`) due to it being added by the hook later
- `https://example.com/apache2/webspace/path` *MUST* either start with `https://` OR `http://`

1. Clone
1. Run `make debian-package-dependencies` to install dependent *build* Debian packages
1. Run `make debian-package` to build package locally
1. Run `dpkg -i package/SVNmentions-hook_X.X.X_all.deb` to install package locally
- [PHP](https://www.php.net/)
- [SVN](https://subversion.apache.org/)
1. add the hook to the repository
    ```
    add-SVNmentions-hook /path/to/svn-repo/ https://example.com/apache2/webspace/path
    ```

*Optionally*, you can specify:
- a client ID that will be provided whenever a service is asking for authentication.
- customize the user agent for outgoing requests.
- an author that gets skipped (*SHOULD* match SVNmentions author).

```
add-SVNmentions-hook /path/to/svn-repo/ https://example.com/apache2/webspace/path https://example.com/apache2/id
add-SVNmentions-hook /path/to/svn-repo/ https://example.com/apache2/webspace/path 'client ID'
add-SVNmentions-hook /path/to/svn-repo/ https://example.com/apache2/webspace/path https://example.com/apache2/id "SVNmentions (https://github.com/carrvo/SVNmentions-hook) curl/8.5.0" SVNmention
```

Note: if a hook is already present, it will instead install it under a `post-commit.d` directory.

## Usage

Just commit files with a supported `svn:mime-type` SVN property!
- `text/html`

Note that the outgoing requests will be invisible and **all errors will be reported to, and only to, the client at this time**.

### Skip

You can set `webmention:skip` SVN property (detects existence) for any documents you do not want links to incur an outgoing Webmention.
This is valuable for feed and sitemap documents who have references to other documents but is not appropriate to send a Webmention to them.

### Non-Standard Webmentions

Alternatively you can send **non-standard** Webmentions by populating a `webmention:send` SVN property with a destination per line. This is useful for mime-types that *cannot* have the destination embedded into their file content (such as image files).

These non-standard Webmentions will send it with the **additional post fields**:
- `type=webdav`
- `property=webmention:send`

Note: skipping takes priority.

## Plugins

WARNING: YOU ARE RESPONSIBLE FOR ANY PLUGINS THAT YOU INSTALL, CONFIGURE, CREATE, OR ARE OTHERWISE RUN AS A PLUGIN.

### Mime Type

Plugins to parse the Webmentions destinations are found underneath their corresponding mime type folder-file pair under `/usr/share/SVNmentions-hook/mime/`. For example, a plugin for `text/html` is provided by default and found at `/usr/share/SVNmentions-hook/mime/text/html.php`.

These plugins *MUST* conform as though they are the function `function getDestinations(string $source_content, string $source_uri): array|bool` and `return` an array of URLs. They *MUST* be enclosed with PHP start and end tags. See the [official documentation for include](https://www.php.net/manual/en/function.include.php) (especially example #5) for further details. Please refer to the `text/html` plugin provided by default as a reference.

### Authentication

Plugins to extend this Webmentions sender with authentication are found at their corresponding `auth-scheme`, see [CURLAUTH_*](https://www.php.net/manual/en/curl.constants.php#constant.curlauth-any), file under `/usr/share/SVNmentions-hook/auth/` (such as `basic.php`; or, if none are found, `default.php`). These are called in response to a [WWW-Authenticate](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/WWW-Authenticate) response header; with the **exception** of `/usr/share/SVNmentions-hook/auth.php` that is **always** called (the provided plugin does nothing). For example, you may want to implement [Private Webmentions](https://indieweb.org/Private-Webmention).

These plugins will have access to the following variables to gather information and manipulate:
- `$curl` - the [cURL handle](https://www.php.net/manual/en/function.curl-setopt.php) to manipulate to inject the authentication
- ~`$auth_header` - the [WWW-Authenticate](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/WWW-Authenticate) header information~ NOT INCLUDED AT THIS TIME
- `$body` - the body of the unauthenticated request
- `$url` - the destination that is being requested
- `$client_id` - the user to be authenticated
- `$agent` - the user agent sending the request

See the [official documentation for include](https://www.php.net/manual/en/function.include.php) (especially example #2) for further details.

Any `echo` statements will be passed through for logging purposes.

## License

Copyright 2024 by carrvo

I have not decided on which license to declare as of yet.


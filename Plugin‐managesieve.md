### Mail filter rules (server-side) with Roundcube Plugin "managesieve"

Mail filter rules are typically used to allow users defining actions which are automatically applied on incoming emails, based on certain criteria ("`Move all emails from jane@doe.com into folder 'Jane'`"). "Sieve" is a standardized formal language to define mail filter rules ([RFC 5228](https://tools.ietf.org/html/rfc5228)).

This plugin provides a user interface for editing Sieve rules within Roundcube settings. As a precondition, the mailserver used with the Roundcube installation needs to support Sieve and the "ManageSieve" protocol ([RFC 5804](https://tools.ietf.org/html/rfc5804)), which sort of an API to read and write Sieve filters.

## Configuration
You can find the configuration example [here](https://github.com/roundcube/roundcubemail/blob/master/plugins/managesieve/config.inc.php.dist)

By default, the configuration will assume `localhost` as the ManageSieve hostname.

### Vacation response
Vacation responses (out-of-office) can be realized using Sieve filter rules. This plugin includes simplified user interfaces for both cases, which can be enabled using the configuration option `$config['managesieve_vacation'] = 2;` (see also screenshots below).

### Forwards
Similar to vacation responses, a simplified user interface for creating email forwards can be enabled using the configuration option `$config['managesieve_forward'] = 2;`

## Screenshots

### Filter settings
![Empty setup](https://user-images.githubusercontent.com/7784660/107066755-a6933d00-67de-11eb-8927-321579da6c6c.jpg)

### Out of Office settings
![oof_plain](https://github.com/audriga/roundcubemail/assets/6831033/cb0996d8-97ca-46f5-b94e-83f6b7efcfbb)
Composing a plain text vacation response

![oof_html](https://github.com/audriga/roundcubemail/assets/6831033/eece6908-61f7-476e-85f4-8f661c64c8f4)
Composing a HTML vacation response

## Hooks
For developers of other plugin, the ManageSieve plugin offers the following hooks:

* `vacation_form_advanced` (Modify and extend the "Advanced Section" of the "out of office" settings form)
* `vacation_reason_modify_on_mangesieve_store` (Modify a vacation notice's reason before the vacation notice is saved to ManageSieve)
* `vacation_reason_html_modify_before_formedit` (Modify a vacation notice's HTML-formatted reason retrieved from ManageSieve before it is shown in the "out of office" settings form)

These hooks were initially introduced for the [Structured Vacation Notice plugin](https://github.com/audriga/roundcube-structured-vacation-notice).
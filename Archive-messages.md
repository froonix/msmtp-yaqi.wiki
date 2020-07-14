Starting with `v0.1.0` it's possible to archive successfully sent messages.

This is a nice feature for debugging or to resent messages if required.

## Enable message archive
```bash
mkdir ~/.msmtp-archive
chmod 0700 ~/.msmtp-archive
editor ~/.msmtpq.conf
```

```ini
# Sent mails archive directory.
# Relative to $HOME path!
ARCHIVE=.msmtp-archive
```

## Resend a message
```bash
# Get message ID from logs or wherever and enqueue message again.
# Don't forget that original msmtp options are not available here!
msmtp-yaqi -t -i < ~/.msmtp-archive/MESSAGE-ID.eml

# Run queue as usual
msmtp-queue -r
```

## Delete old messages
```bash
# Delete old messages in archive after 28 days...
find -P ~/.msmtp-archive -type f -name '*.eml' -mtime +28 -print -delete
```

```bash
# Show help message
msmtp-queue -h

# Create example config file
./msmtp-queue -e > ~/.msmtpq.conf
```

```bash
# Create queue directory
mkdir ~/.msmtpq && chmod 0700 ~/.msmtpq

# Enqueue test mail
echo -e 'To: user@example.net\nFrom: user@example.org\nSubject: Test\n\nHello world!' | msmtp-yaqi -t -i

# View mail queue
msmtp-queue

# Run mail queue
msmtp-queue -f
```

## Run queue by cronjob
```bash
# crontab -e
* * * * * /usr/bin/msmtp-yaqi --q-mgmt -r
```

## PHP configuration
```ini
; php.ini
sendmail_path = /usr/bin/msmtp-yaqi -t -i
```
```ini
; php-fpm/pool.conf
php_value[sendmail_path] = /usr/bin/msmtp-yaqi -t -i
```
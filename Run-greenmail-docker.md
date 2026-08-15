# Run greenmail docker

```
sudo docker run --rm -d --name greenmail \
  -p 3025:3025 \                                                      
  -p 3143:3143 \
  greenmail/standalone:2.1.9
```

```
docker ps --filter name=greenmail         
curl -s -o /dev/null -w "%{http_code}\n" smtp://127.0.0.1:3025 
```

## Send email

```
printf 'From: Test <test@example.com> <script>alert(document.domain)</script><\r\nTo: test@local.test\r\nSubject: Test SMTP\r\n\r\nTest message.\r\n' \         
  | curl --url smtp://127.0.0.1:3025 \
      --mail-from sender@local.test \
      --mail-rcpt test@local.test \
      --upload-file -
```

## Config in Cypht

Add server (sender only: imap)

name: test@local.test
email: test@local.test
password: test@local.test

imap server : 127.0.0.1
port: 3143



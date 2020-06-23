```
$ date
Tue Jun 23 23:52:31 CEST 2020
$ msmtp-queue

 Message #1 in queue (try 5/15)
   ID: 1592948927-840705166-03818
   Date: 2020-06-23 23:48:47 +0200
   Deferred: 2020-06-23 23:52:47 +0200
   From: "ACME Corporation" <user@example.com>
   Subject: Test e-mail from ACME
   To: user@example.net
   -- 485B (4kB)

$ date
Tue Jun 23 23:54:17 CEST 2020
$ msmtp-queue

 Message #1 in queue (try 5/15)
   ID: 1592948927-840705166-03818
   Date: 2020-06-23 23:48:47 +0200
   Deferred: 2020-06-23 23:56:47 +0200
   From: "ACME Corporation" <user@example.com>
   Subject: Test e-mail from ACME
   To: user@example.net
   -- 485B (4kB)

$ date
Tue Jun 23 23:56:32 CEST 2020
$ msmtp-queue

 Message #1 in queue (try 6/15)
   ID: 1592948927-840705166-03818
   Date: 2020-06-23 23:48:47 +0200
   Deferred: 2020-06-23 23:56:47 +0200
   From: "ACME Corporation" <user@example.com>
   Subject: Test e-mail from ACME
   To: user@example.net
   -- 485B (4kB)

 Message #2 in queue (try 2/15)
   ID: 1592949340-899297597-04510
   Date: 2020-06-23 23:55:40 +0200
   From: "ACME Corporation" <user@example.com>
   Subject: Test e-mail from ACME
   To: user@example.net
   -- 485B (4kB)

```
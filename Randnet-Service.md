# Randnet Initial Connection
- Phone Number: 0335685050
- CHAP User: K6R4A0N0D6N4E0T0
- CHAP Password: K1QU0K@N
- DNS Server: 172.16.10.30

# Randnet Servlet
## GetCommunicationConfig
URL: `http://www.randnet.ne.jp/servlet/GetCommunicationConfig?MEMBERID=<ID>&MEMBERPW=<Password>`
### Returns
```
!RC=0                        # Must be set
NETWORKID=<ASCII>            # CHAP User
NETWORKPW=<ASCII>            # CHAP Password
MYAPCODE=???                 # Something about Phone Number
VERSION=0                    # Version?
PROXY=???                    # Proxy?
NOPROXY=???                  # No Proxy?
MULTCASTADDR=???             # MultCast Address?
MULTCASTPORT=???             # MultCast Port?
AP=<name1>,<name2>,...       # Names attributed to Randnet Phone Numbers (see APTEL)
APTEL=<phone1>,<phone2>,...  # Phone Numbers for Randnet Access
```

## CheckMember
URL: `http://www.randnet.ne.jp/servlet/CheckMember?DISKID=<DISK>&SERVICEID=<???>&MEMBERID=<ID>&MEMBERPW=<Password>`

## GetNewVersion
URL: `http://www.randnet.ne.jp/servlet/GetNewVersion?VERSION=<???>&FILEID=<???>`

## BuyContent
URL: `http://www.randnet.ne.jp/servlet/BuyContent?AMOUNT=<???>&TICKETID=<???>&CREDITPW=<???>&MEMBERPW=<Password>&IDSUF=<???>&MEMBERID=<ID>&METHOD=<???>&PRODUCTID=<???>&DISKID=<DISK>`

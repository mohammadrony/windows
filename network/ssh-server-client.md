# OpenSSH Server and Client

## Install feature

1. Open Settings, select System, then select Optional Features.
1. Select Add a feature if not installed:
   - Find OpenSSH Client, then select Install
   - Find OpenSSH Server, then select Install

## Start Service

1. Open the Services desktop app. (type `services.msc` in the search box)
1. Find OpenSSH SSH Server in the service list and double-click.
1. In General tab, change Startup type to Automatic.
1. Select to start the service and select Ok.

## Create Connection

Username

```shell
$env:USERNAME
```

Server name

```shell
ipconfig | select-string  ('(\s)+IPv4.+\s(?<IP>(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}))(\s)*') -AllMatches | %{ $_.Matches } | % { $_.Groups["IP"]} | %{ $_.Value }
```

Connect VM

```bash
ssh user@host
```

SCP from windows

```bash
scp -T 'user@host:"C:\path to file\file.txt"' ./
```

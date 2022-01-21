# ImportError on NetfilterQueue

```shell
ImportError: No module named netfilterqueue
```

Neither `pip install NetfilterQueue` or `pip3 install NetfilterQueue` work. Not for version 1.0. not for 0.9 (the last version also supporting python2.7). Getting it from `kti` does at the moment (at least for python3).

```shell
kali:~$ sudo apt-get install python3-pip git apache2 tcpdump libnfnetlink-dev libnetfilter-queue-dev
kali:~$ sudo pip3 install --upgrade -U git+https://github.com/kti/python-netfilterqueue
```
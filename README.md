# Linux Fundamentals Lab

A hands-on Kali Linux lab for checking system resources, testing network reachability and documenting the results.

## Results at a glance

Both destinations replied to every ping. In this small sample, the average round-trip time to `google.com` was about **39.1 ms lower** than to `8.8.8.8`.

| Test | Target IP during the lab | Replies | Packet loss | Average round-trip time |
| --- | --- | ---: | ---: | ---: |
| Direct IP ping: `8.8.8.8` | `8.8.8.8` | 2/2 | 0% | 101.735 ms |
| Hostname ping: `google.com` | `142.250.117.138` | 4/4 | 0% | 62.644 ms |

The hostname test showed that the VM could resolve the name and reach the returned IP over ICMP. The tests used different destinations and only a few packets, so they don’t establish why the timings differed or whether an application service was available.

## Terminal evidence

**Direct IP test:**

![Terminal showing 2 replies, 0% packet loss and 101.735 ms average RTT for 8.8.8.8](ping-google-dns.png)

**Hostname test:**

![Terminal showing hostname resolution, 4 replies, 0% packet loss and 62.644 ms average RTT](ping-google-domain.png)

## Lab environment

- Kali Linux VM, x86-64, kernel `7.1.5+kali-amd64`.
- 1.9 GiB total RAM.
- 59 GiB available on `/dev/sda1`, mounted at `/`.

## Run the checks

In a Kali Linux VM with internet access, open a terminal and run:

```bash
whoami
hostname
pwd
uname -a
free -h
df -h
ping -c 2 8.8.8.8
ping -c 4 google.com
```

The first four commands identify the Linux environment. Use `free -h` and `df -h` to inspect memory and storage. Compare the ping results for name resolution, packet loss and latency. The resolved address and timing can differ when you repeat the tests.

## Next step

Repeat the tests with more samples and compare the paths with traceroute before drawing conclusions about the timing difference.

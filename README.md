# Grafr RPM Repository

Signed RPM repository for [Grafr](https://github.com/giripriyadarshan/grafr) (`x86_64` and `aarch64`).

**GPG Signing Key Fingerprint:** `CED6C117CF32AC79EDBDF3193A34B258F6DA2BBB`

## Installation

### Fedora / RHEL / Rocky / AlmaLinux (`dnf`)

```sh
sudo curl -fsSL https://giripriyadarshan.github.io/rpm-repo/grafr.repo -o /etc/yum.repos.d/grafr.repo
sudo dnf install -y grafr
```

### RHEL / CentOS (`yum`)

```sh
sudo curl -fsSL https://giripriyadarshan.github.io/rpm-repo/grafr.repo -o /etc/yum.repos.d/grafr.repo
sudo yum install -y grafr
```

### openSUSE (`zypper`)

```sh
sudo rpm --import https://giripriyadarshan.github.io/rpm-repo/public.gpg
sudo zypper addrepo -f https://giripriyadarshan.github.io/rpm-repo/$basearch grafr
sudo zypper install -y grafr
```

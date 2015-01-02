# Fedora

Get it from [rafael1193/SpiceGUI fedora copr repository](http://copr.fedoraproject.org/coprs/rafael1193/SpiceGUI/)

Run
```
$ sudo dnf install dnf-plugins-core
$ sudo dnf copr enable rafael1193/SpiceGUI
$ sudo dnf install spicegui
```
Or
```
$ cd /etc/yum.repos.d/
$ sudo wget http://copr.fedoraproject.org/coprs/rafael1193/SpiceGUI/repo/fedora-21/rafael1193-SpiceGUI-fedora-21.repo
$ sudo yum install spicegui
```
# Others

Download release tarball and run
```
$ python setup.py build
$ sudo python setup.py install
```